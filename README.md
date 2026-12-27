# Photodetector firmware test bench

**Embedded C · ARM Cortex-M4 · Renode · C# / .NET 10**

How do you verify a light sensor's firmware before a board is available? This bench runs the ARM firmware in Renode, sends synthetic 12-bit samples over an emulated UART and compares each response with a separate C# reference calculation.

[Sample data](reports/example/samples.csv) · [Test results](reports/verification.md) · [Reset bug and fix](docs/bug-report.md) · [GitHub Actions](https://github.com/s263804-afk/photodetector-virtual-testbench/actions)

## What the tests found

The simulator kept its TCP connection open after a reset, but the firmware stopped answering. The reset had cleared the vector table address. Restoring it at boot let the test runner verify a new session over the same connection.

| Check | Recorded result |
| --- | --- |
| Signal processing and recovery | 6 of 6 scenario groups passed across 3,968 sample results |
| C firmware logic | 3 CTest executables passed, covering 555 assertions |
| Host and emulator integration | 49 .NET tests passed with no skips |

The scenarios cover a dark baseline, a light step, linearity, noise, saturation and communication recovery. Only a complete run can pass. See the [machine-readable report](reports/example/report.json) or download the [HTML report](reports/example/report.html) to view it locally.

## How it works

The host sends samples through a local TCP bridge to the emulated USART2 peripheral. The C firmware checks message length, CRC and sequence, then calculates a 16-sample integer moving average and flags values at the limits. The host checks returned values and writes CSV, JSON and HTML reports.

The fault tests drop replies, split messages across reads, corrupt checksums and reset the device. Exact retries replay a cached reply. When the result of a command is uncertain, the host invalidates the session.

**Scope** — The ARM instructions run in an emulator. The input bypasses a physical ADC. The results describe firmware and protocol behaviour. Optical accuracy, analogue circuitry and real-time hardware performance still require [bench measurements](docs/hardware-gap.md).

## Run on Windows x64

Install Python 3.12.7 and open PowerShell at the repository root. The [setup script](scripts/setup.ps1) installs pinned tools under `%LOCALAPPDATA%\PortfolioTools` and restores locked packages. Allow about 1 GB for downloads.

```powershell
.\scripts\setup.ps1 -Python 'C:\Path\To\Python312\python.exe'
.\scripts\verify.ps1
.\scripts\demo.ps1 -Output reports/my-run
```

The demo starts Renode, runs all six groups, writes the reports and stops the simulator.

<details>
<summary>Run individual scenarios or use an existing simulator</summary>

```powershell
. .\scripts\tools.ps1
& $taskDotnet run --project host/PhotoBench.Cli -- run --scenario all --transport tcp --host 127.0.0.1 --port 12345 --output reports/my-run --manage-simulator
```

Use a group name or a comma-separated list with `--scenario`. Subsets are marked `INCOMPLETE`. Without `--manage-simulator`, the endpoint must already be running. The host cannot perform the retained-connection reset on an external instance, so that check stays `UNVERIFIED`. Ctrl+C preserves partial results once execution has started.

</details>

## Engineering notes

[Architecture](docs/architecture.md) · [Wire protocol](docs/protocol.md) · [Signal model](docs/model.md) · [Test plan](docs/test-plan.md) · [Platform support](docs/platform-support.md) · [Tool versions](docs/environment.md)

Renode 1.17.0 bundles a separate .NET 8.0.10 runtime. The host uses .NET 10.0.15. Both simulator control and the UART bridge stay on the local machine.
