# TATB Tension–Compression

Supporting files for the manuscript *Pore-Induced Tension–Compression Asymmetry in Single-Crystal 1,3,5-triamino-2,4,6-trinitrobenzene (TATB): Roles of Crystal Orientation and Porosity*.

The study examines how crystal orientation and nominal porosity affect the mechanical response of TATB single crystals under uniaxial tension and compression. The repository contains the trained interatomic potential, the atomic configurations used for mechanical loading, and the analysis notebook.

## Repository contents

| File | Description |
| --- | --- |
| `nep.txt` | Trained neuroevolution potential (NEP) used in the molecular dynamics simulations reported in the manuscript. |
| `<angle>deg_pore_nominal_<porosity>pct.xyz` | Fifteen TATB single-crystal configurations covering three loading orientations (0°, 45°, and 90°) and five nominal porosities (0%, 2%, 5%, 10%, and 15%). The 0% configurations are the pore-free references. |
| `Code.ipynb` | Python notebook for post-processing and plotting, including potential-fit parity plots, stress–strain curves, peak-stress comparisons, and pore-volume evolution, _etc_. |

## Structure filenames

The angle in each filename is the angle between the loading direction and the crystallographic (001) plane. For example, `45deg_pore_nominal_5pct.xyz` denotes the configuration for a 45° loading orientation and 5% nominal porosity.

## Analysis notebook

Individual cells read different inputs, including NEP prediction output files, stress–strain tables, and trajectory data. Check the file paths and input requirements in each cell before running the corresponding analysis.
