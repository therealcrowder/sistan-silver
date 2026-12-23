# Where did Sistan's silver go?

A small, reproducible study of coins struck at Zaranj and Sijistan, on today's Afghan and Iranian border, between about 698 and 944 CE. It asks when that silver traveled west and which hoards it ended up in.

![Same hoards, two periods](reports/figures/04_paired_hoards.png)

## What it found
- **Three pulses.** Sistan's silver reaches western hoards around 698 to 729, 780 to 825 and 905 to 937. The pattern holds without the largest contributor (Marw) and with stricter dates.
- **A real gap.** Eleven hoards hold many coins from both 730 to 779 and 780 to 825. None of their 4,710 coins from the earlier period came from Sistan. Coin catalogues already point to this gap, so it is not a new discovery.
- **One claim withdrawn.** Destinations seemed to change over time. The surviving hoards cannot test that.

New to the region? Start with [the background page](docs/background.md). It covers the geography, history and culture, and why the question matters.

## Notebooks
1. [Problem definition, data preparation and exploration](notebooks/01_problem_prep_eda.ipynb)
2. [The 730 to 779 gap and robustness checks](notebooks/02_gap_and_robustness.ipynb). Run notebook 1 first.

Next: an interactive map of mint and find places.

## Run it
    pip install -r requirements.txt
    jupyter notebook notebooks/

## Folders
- `data/raw`: source files, unchanged except for file names
- `data/reference`: mint dates and find citations, transcribed by hand with sources
- `data/processed`: written by the notebooks
- `docs`: background
- `reports`: figures and phone-friendly HTML versions

## Limits
- The third pulse rests on 3 hoards with Sistan coins.
- The hoards lie mostly west of Sistan and say little about Afghanistan, Pakistan or Sistan itself.
- Coins show where silver ended up, not the route it took.
- Klat (Umayyad) and Lowick (Abbasid), the full coin catalogues, have not been consulted.

## Sources and licenses
- Boehm and Chaney, https://doi.org/10.5281/zenodo.22698510, CC BY 4.0. Processed files here are filtered and recoded from it.
- wariq, https://doi.org/10.5281/zenodo.21756407, CC BY 4.0
- Lloyd, S., JONS 222 and 224 (2015). Facts only. The articles are not redistributed.
- Basemap: Natural Earth, public domain
