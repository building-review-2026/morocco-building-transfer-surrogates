# Reproducibility Package — Manuscript on the Transferability of Building-Energy Surrogate Models

## Contents

- `data/DOE_36k.csv`: frozen benchmark containing 36,000 rows and 41 columns, with `;` as the field delimiter.
- `energyplus/EPW_METEO/`: six hourly EPW weather files.
- `energyplus/IDF_Templates/`: 18 EnergyPlus 23.2 IDF input templates.
- `code/`: scripts for benchmark auditing, source-model prediction generation, repeated few-shot analysis, and table generation.
- `results/`: archived metrics and outputs used in the candidate manuscript.

## Benchmark Integrity

Expected SHA-256 checksum:

`2dfff1242dc821f364cc25828e0146901af77e286a9e80c3249359575a833f2f`

Archived checks: 36,000 rows, 36,000 unique `run_id` values, 2,000 rows per climate × archetype stratum, 4,219 zero-valued TDH observations, and 2,540 observations exactly equal to 2,500 h (7.06%).

The supplied IDF files do not specify a 2,500-h upper limit. The origin of this accumulation remains to be confirmed from the authors' post-processing procedure. Accordingly, the manuscript adopts a cautious interpretation and reports a sensitivity analysis excluding these observations.

## Reproduction of the Few-Shot Analysis

From the root directory of the package, run:

```bash
python -m pip install -r code/requirements.txt
python code/audit_tdh_boundary.py
python code/build_indep2_predictions.py
python code/indep2.py
python code/build_final_tables.py
```

The repeated few-shot pipeline is computationally demanding because it trains multiple models for each group, target, calibration budget, and partition. Allow the execution to finish before using the generated tables.

The script `indep2.py` is designed to prevent existing result files from being overwritten. Before starting a new full run, move or archive `results/repeated_protocol_reported_methods.csv`.

## Scope and Limitations

- The files in `results/` contain the archived outputs used in the manuscript. This revision verified the benchmark and regenerated the mean (standard deviation) tables from the partition-level results; however, it did not retrain all reference models.
- The scripts document the statistical analyses performed using the frozen benchmark table. The complete procedure for generating the 36,000 cases, the EnergyPlus execution environment, and the TDH post-processing procedure must be documented and confirmed by the authors before claiming an independent reconstruction of the EnergyPlus simulation campaign.
- The repeated few-shot experiments quantify sensitivity to the candidate-pool/test split within the simulated groups; they do not represent validation on additional independent climates or building archetypes.
- Calibration uses simulations from the target group and therefore does not constitute zero-shot validation.
- Redistribution rights for the EPW and IDF files should be verified before public release.
