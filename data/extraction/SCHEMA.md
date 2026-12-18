# Extraction schema

One row per Covidence-included record. Fill from the full text; when only an abstract exists, set source=abstract.
Use "NR" for not reported. Quote page/section in `evidence` for every non-NR numeric value.

| field | values |
|---|---|
| covidence_id | as in Covidence export |
| source | fulltext / abstract |
| doc_type | journal / conference / preprint / thesis / patent / abstract-only / news |
| eligible | Y / N |
| exclusion_reason | if N: not-AI-decoder / not-topological / no-baseline-comparison / no-quantitative-outcome / duplicate / not-primary-study |
| arch_family | FFNN-MLP / CNN / RNN-LSTM / GNN / Transformer / RL / Hybrid-NN+classical / Generative / Other-ML |
| code_family | surface / toric / color / XZZX / XYZ2 / semion / heavy-hex / 3D-toric / other (list all) |
| max_distance | integer |
| noise_class | code-capacity / phenomenological / circuit-level / experimental (list all used) |
| noise_features | biased / correlated / leakage / soft-readout / drift / none |
| hardware_data | Y if the decoder is evaluated on syndromes from a real device |
| baselines | names as written |
| baseline_strength | strong (corr-MWPM, belief-matching, TN, MLD, BP-OSD, ensembled) / standard (MWPM, UF, LUT) / none |
| main_metric | threshold / LER / LER-ratio / accuracy / other |
| headline_value | the paper's main number, with units and conditions |
| vs_baseline | better / comparable / worse / mixed / not-compared |
| latency_type | measured-hardware / synthesis-estimate / software-timing / complexity-only / NR |
| latency_value | number + unit + what it covers |
| platform | CPU / GPU / TPU / FPGA / ASIC / SFQ / cryo-CMOS / memristive / NR |
| drift_tested | Y / N |
| generalization_tested | distance / noise / code / none |
| uncertainty_reported | Y / N (error bars, CIs or stated sample sizes) |
| code_available | Y (link) / N |
| training_data_reported | Y / N |
| evidence | page or section refs for the numbers above |
