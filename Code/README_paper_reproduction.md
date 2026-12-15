# Reproducing the main figures

Use Python 3.12. From the [repository root](../), run

```sh
python -m pip install -r Code/requirements-offline.txt
python -m jupyter lab Code/reproduce_paper.ipynb
```

Run all cells in [reproduce_paper.ipynb](reproduce_paper.ipynb) in order. Figures and source tables are written to `paper_outputs_v5/`.

| Panels | Inputs |
| --- | --- |
| 2e, 3a | [Initial batch](../Dataset/initial%20sampling_Zuyang_20251106_124700/) operation log and UV–Vis spectra |
| 3c–g, 5c | Recorded spectra and acquisition times, analysed with the [Gualtieri model](src/science_jubilee/analysis/gualtieri.py) |
| 4b–c, 5g–i | [Five-vial](../Dataset/BO_1_Zuyang_20251108_130920/operations_log.txt) and [two-vial](../Dataset/BO-5_Zuyang_20251121_140707/operations_log.txt) schedules and campaign logs |
| 5a–b, 5d–e | [ZIF-67 campaign scores](../Dataset/figure_inputs/zif67_campaign_scores.csv) and corresponding formulation files |
| 5e–f | [Run index](../Dataset/figure_inputs/fig5e.csv) identifying the University of Washington (UW) experiments and University of Cambridge (UCAM) repeats |

In Fig. 5f and `fig5f_source_data.csv`, the notebook uses `UCAM` for runs recorded as `Cambridge` in the run index. The three UCAM repeats are numbered by acquisition date and vial.

For Fig. 4b, the manual handling time (2 min per vial) is an estimate. The robotic preparation times are calculated from the logs.
