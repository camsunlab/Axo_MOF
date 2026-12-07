# Main figure reproduction

Open [the executed notebook](reproduce_paper.ipynb) to read the code and preview the figures. The notebook covers the data-driven panels 2e, 3a, 3c–g, 4b–c and 5a–h. It shows the three spectra plots for Fig. 3a separately. The code generates the underlying plots used for manuscript assembly.

## Run the notebook

Use Python 3.12 and run these commands from the repository root.

```sh
python -m pip install -r Code/requirements-offline.txt seaborn==0.13.2
python -m pip install --no-deps --no-build-isolation -e ./Code
python -m jupyter lab Code/reproduce_paper.ipynb
```

Select the Python kernel for that environment and run all cells. The figures are saved to `paper_outputs_v5/`. The layout for Fig. 5g also sets the size and fonts of Fig. 5e and Fig. 5h.

## Data sources

| Panels | Inputs |
| --- | --- |
| 2e and 3a | The [initial sampling batch](../Dataset/initial%20sampling_Zuyang_20251106_124700/) provides the tool log and UV–Vis spectra. |
| 3c–g | The [three source runs](reproduce_paper.ipynb) supply the 400 nm traces and logged times. The [Gualtieri module](src/science_jubilee/analysis/gualtieri.py) fits the complete, truncated and downsampled series. |
| 4b–c and 5f–h | The [five-vial log](../Dataset/BO_1_Zuyang_20251108_130920/operations_log.txt) and the [two-vial log](../Dataset/BO-5_Zuyang_20251121_140707/operations_log.txt) document the batch schedules. The manual handling time (2 min per vial) is an estimate. |
| 5a, 5b and 5d | The [campaign table](../Dataset/figure_inputs/zif67_campaign_scores.csv) records the kinetic objective and spectrum path for each unique experiment. Fig. 5a reads the compositions from the corresponding `mof_recipes.json` files. |
| 5c | The [BO-5 A1 spectrum](../Dataset/BO-5_Zuyang_20251121_140707/spectra/A1.csv) and [acquisition log](../Dataset/BO-5_Zuyang_20251121_140707/operations_log.txt) are used to fit both series at their recorded elapsed times. |
| 5e | The [repeat-measurement table](../Dataset/figure_inputs/fig5e.csv) records the reported rate, comparison refit, and the spectrum and log paths for each repeat. The additional [Cambridge measurements](../Dataset/ZIF67_repeats/raw/) are included in the repository. |

Paths in the two input tables are relative to `Dataset/`. The recorded objective values are retained where the paper plots them, including unresolved fixed-execution estimates in Fig. 5d. For the medium reaction in Fig. 3f, the original point at the 75 min monitoring duration evaluates that fit at the 60 min visit. The notebook documents this evaluation and the value at the last visit.
