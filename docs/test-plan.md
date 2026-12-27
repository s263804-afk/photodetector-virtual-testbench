# Test plan

The runner compares each raw sample, filtered value and flag received from the emulated ARM target with a direct calculation on the host. Limits apply to the [synthetic model](model.md).

| Scenario | Input | Pass criteria |
| --- | --- | --- |
| Dark baseline | 1,024 samples at 0 µW | Code 124, no rail flag, baseline within 1 LSB |
| Light step | 64 samples at code 124, then 64 at 869 | First changed output 170, sixteenth output 869 |
| Linearity | 256 samples per level at 0, 5, 10, 20, 30 and 40 µW | Slope 0.060 ± 0.0005 V/µW and intercept 0.100 ± 0.002 V |
| Noise | 1,024 saved samples at 20 µW | Mean and sample standard deviation within 0.000001 V of the Python reference |
| Saturation | 256 samples at 60 µW | Code 4095 and high flag on every sample. Exclude this level from the fit |
| Communication recovery | TCP faults and reset during an open connection | All recovery checks pass. An uncertain command invalidates the session |

For linearity, each settled mean omits the first 15 samples. Noise statistics use all 1,024 raw samples and 1,009 settled outputs. The standard deviation uses the sample denominator *n* − 1. The fixture hash identifies the exact input.

C tests cover invalid batches, filter rollover, frame boundaries, state errors and sequence wrap from 65535 to 1. .NET tests cover statistics, report completeness, retries and cancellation. Integration tests start the ARM executable and use the C# network transport. The fault proxy changes byte delivery only.

A missing, failed or interrupted group prevents an overall pass. [View the test results](../reports/verification.md).
