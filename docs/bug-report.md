# Reset left the emulated device silent

The TCP connection stayed open, but the firmware stopped replying after a machine reset. The host retried until it exhausted the retry limit.

## Reproduce the failure

1. Start the original platform configuration without the reset macro.
2. Establish a session with `HELLO` and `START`.
3. Issue `machine Reset` through the Renode console. Keep the TCP connection open.
4. Send `PING` before opening a new session.

**Expected** — The firmware boots in `NEEDS_HELLO` and returns `ERR_SESSION`.

**Observed** — The program counter and stack pointer were both zero. The UART receiver was disabled and the host received no reply.

## Cause and fix

Renode cleared `VectorTableOffset` on reset. Flash was mapped at `0x08000000`, while the default vector address at zero was unmapped. The reset macro now reloads the same ELF and restores the vector address to `0x08000000`.

## Regression check

`ActualArmFirmwarePassesTcpFaultAndRetainedConnectionResetChecks` failed with the original configuration and passed after the fix.

[Vector failure](../reports/evidence/e6-reset-vector-failure.log) · [Integration failure](../reports/evidence/e6-reset-integration-failure.log) · [Passing suite](../reports/evidence/review-full-verification.log)
