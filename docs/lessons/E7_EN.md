# E7 — Read a traceable report

Read the actual implementation: host/PhotoBench.Core/Reporting/ScenarioRunner.cs and reports/example/report.json.
Walk from input through validation/state/calculation to output; predict a value
before running the corresponding test. Use scripts/tools.ps1 to select the pinned
NET10 executable; the word dotnet below means that executable.

Run: scripts/demo.ps1 -Output reports/my-learning-run.
Record the command, output and changes for comparison.

Exercise: Run a partial scenario and explain why overall verdict isINCOMPLETE. Then change a copied alarm setting and predict the flags.
Review question: Give a two-minute explanation of raw versus filtered noise and why saturation is excluded from fitting.
