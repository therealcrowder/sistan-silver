# Eastern silver in western hoards

**What one frontier mint can and cannot tell you, about 698 to 937 CE**

This project began with one question: where did the silver coins of Sistan go? Sistan is a desert province on today's border between Afghanistan and Iran. Its coins seemed to tell a clear local story. Then I compared Sistan with ten other eastern cities. Most of the story turned out to be regional.

![Eastern silver in western hoards, by year struck](reports/figures/06_eastern_mints.png)

*Sarakhs, the tenth comparison city, has only 6 coins and is not shown.*

## What it found
- **The gaps are shared.** Western hoards hold almost no silver struck in any of these eastern cities from 730 to 779. From 861 to 904, Balkh, Bukhara, Herat and Nishapur are as quiet as Sistan, or nearly so.
- **The rise is shared.** Sistan's share of the hoards grows after 797. So does the share of Balkh, Samarqand and others.
- **One pattern is Sistan's own.** From 780 to 796, it is the only one of these cities in the hoards, with 55 coins.
- **One question stays open.** Zaranj, Sistan's capital, began striking regular silver in 905 or 906. Money from the province of Fars had stopped by then. The two may be linked. This data cannot show it.

## What I got wrong along the way
These claims were tested and dropped or cut back. The notebooks show each step.

| First idea | What the check showed |
|---|---|
| The 730 to 779 gap is a discovery | Coin catalogues already point to it |
| Sistan's coins went to new places over time | The surviving hoards cannot test this |
| A local revolt explains the rise around 800 | The whole region rose |
| Sistan's silence under the Saffarids is unusual | Most of its neighbors were silent too |
| Several eastern mints restarted for one shared reason | Balkh and Panjshir have their own known explanation (Treadwell 2012) |

## Read more
1. [Background](docs/background.md): the geography, history and culture of Sistan
2. [Notebook 1](notebooks/01_problem_prep_eda.ipynb): the problem, the data and a first look
3. [Notebook 2](notebooks/02_gap_and_robustness.ipynb): the checks, the comparison with other mints and what is left. Run notebook 1 first.

## Run it
    pip install -r requirements.txt
    jupyter notebook notebooks/

## Folders
- `data/raw`: source files, unchanged except for file names
- `data/reference`: mint dates and published findings, entered by hand with sources
- `data/processed`: written by the notebooks
- `docs`: background
- `reports`: figures and phone-friendly HTML versions

## Limits
- Coins show where silver ended up. They do not show the route, the carrier or the reason.
- A hoard total is not a full record of what a mint struck.
- The hoards lie mostly west of these cities. They say little about Afghanistan, Pakistan or Sistan itself.
- Sistan's coins from 905 to 937 come from only 3 hoards.
- The comparisons were chosen after seeing the data. They are a guide, not proof.
- Klat (Umayyad) and Lowick (Abbasid), the full coin catalogues, have not been consulted.

## Sources and licenses
- Boehm and Chaney, https://doi.org/10.5281/zenodo.22698510, CC BY 4.0. Processed files here are filtered and recoded from it.
- wariq, https://doi.org/10.5281/zenodo.21756407, CC BY 4.0
- Lloyd, S., JONS 222 and 224 (2015). Facts only. The articles are not redistributed.
- Treadwell, L., "The Die-engraver of Balkh" (2012) and Tor, D., "A Numismatic History of the First Saffarid Dynasty" (2002). Consulted on specific points.
- Basemap: Natural Earth, public domain
