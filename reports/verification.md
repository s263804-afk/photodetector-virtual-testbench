# Firmware and host verification

The Windows verification run on 14 November 2026 exercised the C firmware, the .NET host and their interaction through Renode.

| Layer | Result |
| --- | --- |
| Host C tests | 3/3 executables passed. Filter 245, protocol 89 and device 221 assertions |
| Host undefined-behaviour check | 221 device assertions passed under Zig/Clang UBSan on the host |
| ARM build | Cortex-M4 Thumb with GCC 14.3.1 and warnings treated as errors |
| .NET 10 | 49 passed, 0 failed, 0 skipped. The release build had no warnings or errors |
| End-to-end run | 6 scenario groups passed, 3,968 sample tuples returned through emulated UART |

[Full run](evidence/review-full-verification.log) · [Test results](evidence/test-results/verification.trx) · [Repeat run](evidence/e8-fresh-verification.log) · [GitHub Actions run](https://github.com/s263804-afk/photodetector-virtual-testbench/actions/runs/52028319761)

A second run used a separate source copy, Python environment, C and ARM builds and .NET outputs. It reused the same Windows installation, base Python, verified tool archives and NuGet cache. All 49 tests and the CLI run passed again.

## Regression coverage

- The [reset case](../docs/bug-report.md) checks that the emulated device can respond over an existing TCP connection after a reset.
- Three regression tests cover two reporting issues. The runner now preserves results on connection refusal and retains earlier checks, session IDs and traces when communication stops.
- Concurrent launches use separate Renode configuration and history files after a shared history file caused a failure.

## Limits

The HELLO compatibility check uses substring matching. An external device advertising `protocol=10` or `mode=VIRTUAL_FEED_OTHER` could pass it. The project firmware sends the exact expected values. The host UBSan run covers the host device executable only. No physical ADC, DMA or optical measurements were made.

## Evidence

[Setup](evidence/e8-setup.log) · [UBSan](evidence/e8-ubsan.log) · [Repeat-run metadata](evidence/e8-fresh.json) · [Archived CI log](evidence/github-ci-verified.log)

Failed runs are retained for diagnosis. Some archived logs contain translated labels or excerpts. Published copies use `WORKSPACE` and `USER_HOME` in place of local paths. Measurements and verdicts are unchanged. The [evidence index](english-publication.json) lists original hashes for translated files.
