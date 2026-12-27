# ![ModeWeave · Real-time quantum light measurements. Illustrative cluster squeezing trace near −3 dB over 5 ms, relative to shot noise at 0 dB.](docs/modeweave-cluster-squeezing.svg)

<p align="center">
  <a href="#quick-start"><strong>Quick start</strong></a> &nbsp;·&nbsp;
  <a href="#simulator-demo">Simulator demo</a> &nbsp;·&nbsp;
  <a href="docs/nullifiers.md">Measurement guide</a> &nbsp;·&nbsp;
  <a href="docs/api.md">API reference</a> &nbsp;·&nbsp;
  <a href="#fpga-images">FPGA images</a>
</p>

**Measure squeezing and cluster-state nullifiers as you tune your optical setup.** ModeWeave reads
two homodyne detector signals from a Red Pitaya and displays their variance relative to a
shot-noise reference in decibels.

## ✨ Highlights

- **Inspect a signal three ways.** View the waveform, frequency spectrum and temporal modes.
- **Define the measurement.** Edit the mode shape, channel delay and X/P formulas from the receiver.
- **Run several boards independently.** Start or stop one device while the others keep streaming.
- **Process data on the board.** The optional ARM worker can send just the variances to your PC.
- **Test the signal path.** Drive OUT1 and OUT2 with built-in waveforms, imported samples or [nullifier cancellation presets](docs/output-signals.md).

## Quick start

You'll need [uv](https://docs.astral.sh/uv/) and **Python 3.11+**. The desktop app also needs
**Tkinter**. Run the commands from the repository root.

**No board handy?** Try the [simulator demo](#simulator-demo).

### Connect a Red Pitaya

1. Install the Red Pitaya streaming client that matches your board OS. If ModeWeave cannot find it,
   set `QL_STREAMING_MODULE_PATH` in `.env` to the client's `python_lib` directory.
   See the [configuration example](.env.example).
2. Launch the receiver. By default, it starts the local engine for you.

   ```sh
   uv sync
   uv run quantum-light-receiver
   ```

3. Choose **Red Pitayas → Add device**, enter the board's hostname or IP address and click
   **Add device**. Select the board and click **Connect**.
4. Enable **View → Show live signal** to see the traces. Open **Spectrum analyzer** to check a tone
   or **Mode analysis** to [calibrate against shot noise](docs/single-mode-squeezing.md).

### Simulator demo

The [simulator](src/redpitaya_acquisition/acquisition/simulator.py) generates 1.0 kHz and 1.7 kHz
test tones. The banner's squeezing plot uses synthetic example data. The desktop device list
only shows physical boards, so this demo uses the engine API.

Start the engine in one terminal. Wait for the [health check](http://127.0.0.1:8080/health/ready)
to return `ready`.

```sh
uv run quantum-light-engine run
```

In a second **PowerShell** terminal, create a temporary device, read one frame's metadata and clean up.

```powershell
$devices = 'http://127.0.0.1:8080/api/v1/devices'
$body = '{"name":"Demo","source":"simulator","decimation":1250,"simulatorSamplesPerPacket":1000}'
$demo = Invoke-RestMethod $devices -Method Post -ContentType 'application/json' -Body $body
$url = "$devices/$($demo.id)"
try {
    Invoke-RestMethod "$url/start" -Method Post | Out-Null
    Invoke-RestMethod "$url/latest" | Select-Object sampleRateHz, samplesPerChannel, channelMask
} finally {
    Invoke-RestMethod "$url/disconnect" -Method Post | Out-Null
    Invoke-RestMethod $url -Method Delete | Out-Null
}
```

Expect **100,000 samples/s**, **1,000 samples per channel** and **`channelMask = 3`** (both channels).
For raw samples, use the [binary WebSocket stream](docs/binary-protocol.md). Stop the engine with
**Ctrl+C** when you're done.

## 🔬 Overview

The [Quantum Light Engine](src/quantum_light_engine/README.md) manages one acquisition session per
board. The [Native Receiver](apps/native_receiver/README.md) displays the signals and controls the
analysis. You can also run the engine headlessly and [send measurement commands](docs/nullifier-commands.md)
from your own software. Keep the engine on localhost unless your network provides access control.
The API has no built-in authentication.

### From samples to a measurement

In the lab preset, each **308 ns** time bin yields one quadrature value per channel. At **125 MS/s**,
a bin spans 38.5 samples, so ModeWeave [alternates between 38 and 39 samples](docs/nullifiers.md#lab-postprocessing-method-receiver-default)
to stay aligned. It weights and sums the samples in each bin, then uses the resulting values in one of two ways.

| Measurement | What the receiver shows |
| --- | --- |
| [Single-mode squeezing](docs/single-mode-squeezing.md) | Each channel's variance in dB relative to its shot-noise reference. |
| [Cluster nullifiers](docs/nullifiers.md) | The variance of an editable X or P combination of quadratures from both channels and neighboring bins. |

### Author and license

[Benas (@benas012)](https://github.com/benas012) created ModeWeave for real-time quantum optics measurements.
This repository has no project-wide license. Contact the author for permission to reuse or redistribute the code.

## FPGA images

Ordinary streaming uses the stock streaming application. For experiments that need the digital gate
aligned with both ADC channels, the custom FPGA records **E1 pin 3** alongside each sample.
Choose the build for your board.

| STEMlab model | Files and setup | Validation |
| --- | --- | --- |
| 125-14 Gen 2 Pro · Zynq 7010 | [Built images](fpga/e1_sync/image/) · [Setup](fpga/e1_sync/README.md) | Tested on hardware, including a reboot |
| Original 125-14 · Zynq 7010 | [Built images](fpga/e1_sync/original_125_14/image/) · [SD card installer guide](fpga/e1_sync/original_125_14/README.md#prepare-an-sd-card-without-the-older-board) | Simulation and offline checks only |

The [ARM processor](native/redpitaya_nullifiers/README.md) is a separate install. It requires SSH access
with a trusted host key. Its automatic installer builds missing workers and leaves the FPGA image unchanged.

## 🛠 Development

Explore the [architecture](docs/architecture.md), [device profiles](docs/device-profiles.md) and
[API tests](tests/integration/test_engine_api.py). Run the checks from the repository root.

```sh
uv sync --extra dev
uv run --extra dev pytest -q
uv run --extra dev ruff check .
uv run --extra dev mypy
```

