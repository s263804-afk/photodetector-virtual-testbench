# E8 — Demonstrate reproducibility and limits

Read the actual implementation: scripts/setup.ps1, scripts/verify.ps1, docs/hardware-gap.md.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: scripts/verify.ps1.
Record the command, output and changes for comparison.

Exercise: Reproduce one scenario from a clean checkout and write your own English bug report for a damaged frame.
Review question: What did you actually simulate? What would you still need to validate on a physical board?
