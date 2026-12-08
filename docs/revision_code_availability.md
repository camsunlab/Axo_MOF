# Code availability and reproducibility

| Task | Guide | What it covers |
| --- | --- | --- |
| Reproduce the main figures | [Figure reproduction](../Code/README_paper_reproduction.md) | Data-driven panels using deposited spectra, operation logs and input tables |
| Run examples without hardware | [Offline setup and examples](../Code/README_offline.md) | Pinned Python 3.12 environment, a recorded-data ZIF-67 example and a synthetic multi-round simulation |
| Run the integrated workflow | [Hardware workflow](../Code/README_autonomous_run.md) | Instrument configuration, calibration and execution |
| Inspect the recorded ZIF-8 campaign | [ZIF-8 campaign archive](../Dataset/ZIF8_20261104/README.md) | Executed notebook, decisions and raw data from four rounds |
| Review automated checks | [GitHub Actions workflow](../.github/workflows/offline-checks.yml) | Offline examples, the integrated notebook with simulated devices, and ZIF-8 archive completeness and checksums |

## ZIF-67 campaign replay

The [replay check](../Code/tests/run_reaction_aware_check.py) compares formulations, batch sizes and measurement intervals against the nine recorded batches. It refits BO-7 from the [deposited rerun](../Dataset/BO_7_Zuyang_20251124_131926/). The sole override is BO-2 B1, which uses the reported fit result (0.026131 min⁻¹) obtained after excluding the 45 min reading.
