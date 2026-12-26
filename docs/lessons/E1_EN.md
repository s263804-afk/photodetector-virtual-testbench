# E1 — Compile and execute firmware

Read the actual implementation: firmware/platform/stm32/startup.S → uart.c → smoke.c.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: scripts/build-firmware.ps1; .venv/Scripts/python.exe scripts/e1-smoke.py.
Record the command, output and changes for comparison.

Exercise: Change the smoke reply text, rebuild, and find the changed bytes in the UART log.
Review question: Explain compile, link, load and emulate. Which evidence proves ARM instructions ran?
