<h1 align="center">Electromyography leg-shoulder development</h1>

<p align="center">
  Comparing EMG normalisation methods for situations<br>
  where a maximal voluntary contraction (MVC) is impossible or unreliable.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MATLAB-R2026a-b3124f" alt="MATLAB R2026a">
  <img src="https://img.shields.io/badge/EMG-Delsys_Trigno-b3124f" alt="EMG recorded with Delsys Trigno">
  <img src="https://img.shields.io/badge/Status-active_research-b3124f" alt="Status: active research">
  <img src="https://img.shields.io/badge/Participant_data-not_included-2b1459" alt="Participant data not included">
</p>

<p align="center"><b>English</b> | <a href="README.fr.md">Français</a></p>

![Eight leg muscles recorded over five pedal strokes, then the same muscles averaged over one stroke](docs/overview_en.png)

<p align="center"><sub>Drawn from real recordings, without any identifying information.</sub></p>

## Why

EMG amplitude depends on the electrode, the skin and the muscle. To compare muscles, people or sessions, it is expressed as a percentage of a reference contraction, usually an MVC.

After surgery or injury, pain and muscle inhibition can make the MVC impossible or misleading. This code tests submaximal references in healthy adults, where the MVC is available as a yardstick.

## Scope

| Joint | Status |
|---|---|
| **Leg** | Implemented: eight lower-limb muscles, healthy adults |
| **Shoulder** | Future analyses |

## Methods compared

| Code | Reference contraction | Value kept, per muscle |
|---|---|---|
| **MVC** | Maximal voluntary contractions | Highest peak across all tests |
| **B1** | Submaximal isometric, fixed absolute load (5 kg) | Highest peak of the muscle's own task |
| **B2** | Submaximal isometric, load relative to the opposite leg | Highest peak of the muscle's own task |
| **B3** | Functional task, one-legged cycling | Mean of the trial peaks, or mean amplitude |

Muscles recorded on the leg: tensor fasciae latae, rectus femoris, vastus lateralis, vastus medialis, biceps femoris, semitendinosus, gastrocnemius lateralis and medialis.

## How it works

```mermaid
flowchart LR
    A[Trigno CSV files] --> B[Inventory<br>and cleaning]
    B --> C[Filtering<br>and moving RMS]
    C --> D[Reference value<br>per method]
    D --> E[Comparison<br>C1 to C5]
    E --> F[Excel tables<br>and figures]
```

Every trial goes through the same processing: offset removal, 20 to 450 Hz zero-phase band-pass filter, then 250 ms moving RMS.

| Criterion | Question |
|---|---|
| **C1 Amplitude** | How far is each method from the MVC? |
| **C2 Reliability** | Do repeated trials give the same value? (ICC, SEM, CV) |
| **C3 Convergent validity** | Are participants ranked as they are with the MVC? |
| **C4 Variability** | How much do participants differ once the task is normalised? |
| **C5 Direct comparison** | Which submaximal method does best, muscle by muscle? |

## Getting started

You need MATLAB (tested with R2026a) with the Signal Processing and the Statistics and Machine Learning toolboxes.

1. Clone the repository.
2. Copy `config_local_exemple.m` to `config_local.m` and set `cfg.dataRoot` to your data folder.
3. Run:

   ```matlab
   main_TPN1_normalisation
   ```

Results are written to `results/`: one Excel workbook, one `.mat` file, the figures and a log of every cleaning decision.

<details>
<summary><b>Expected data layout</b></summary>

One folder per participant, one subfolder per block, one CSV file per trial, exported from Trigno Discover with a semicolon separator and decimal comma:

```
SAIN/
└── P01/
    ├── V1_emg_norm_1/      B1    1flex_1.csv, 1flex_RE_1.csv, 1ext_1.csv, ...
    ├── V1_emg_norm_2/      B2    2ext_1.csv, 2ank_1.csv, ...
    ├── V1_emg_norm_3/      B3    velo_1.csv, ...
    └── V1_emg_norm_MVC/    MVC   MVCext_1.csv, MVCank_1.csv, ...
```

Block names, tasks, sensors and muscles are defined in `config_TPN1.m`.

</details>

## Repository layout

```
main_TPN1_normalisation.m     full pipeline, with the protocol in its header
config_TPN1.m                 shared settings: blocks, methods, muscles, processing, statistics
config_local_exemple.m        template for the settings of each computer
functions/
  tpn_inventaire.m            trial inventory, label corrections, duplicates
  tpn_lire_delsys_csv.m       Trigno CSV reader, channels matched by sensor number
  tpn_pretraitement.m         filtering and moving RMS
  tpn_extraire_amplitudes.m   amplitude of each trial, quality checks
  tpn_valeurs_reference.m     reference value of each method
  tpn_tache_muscle.m          task assigned to each muscle
  tpn_analyses.m              criteria C1 to C5
  tpn_icc.m                   intraclass correlations with 95% confidence intervals
  tpn_figures.m               figures and quality-check plots
docs/                         illustrations of this page
```

Comments and console messages are in French.

## Privacy

- This repository contains the code only. Participant data stay outside it.
- `results/` and `config_local.m` are ignored by Git. Results hold values per participant and must not be uploaded.

## References

- Besomi M, et al. Consensus for experimental design in electromyography (CEDE) project: amplitude normalization matrix. *J Electromyogr Kinesiol*, 2020.
- Burden A. How should we normalize electromyograms obtained from healthy participants? What we have learned from over 25 years of research. *J Electromyogr Kinesiol*, 2010;20(6):1023-1035.
- Halaki M, Ginn K. Normalization of EMG signals: to normalize or not to normalize and what to normalize to? *Computational Intelligence in Electromyography Analysis*, InTech, 2012.
