# 5G Millimeter-Wave Filtennas

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-E97826)](LICENSE.md) [![Citation guide](https://img.shields.io/badge/Citation-Papers-1674B8)](#publications)

For noncommercial use only. Please cite the [paper for each design you use](#publications).

This collection includes **five Ansys HFSS projects for four papers** on stacked-patch filtering antennas. The aerospace project contains an element and a 1 × 4 array. The dual-polarized design has separate files for the element and the 2 × 2 array.

[Download all five HFSS projects, guides and drawings](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/archive/refs/heads/main.zip)

| Design guide | HFSS project | Ansys Electronics Desktop | Published −10 dB impedance band |
| --- | --- | --- | --- |
| [Compact SIW filtenna](compact-siw.md) | [SIW_DUAL.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL.aedt) | 2023 R1 | 23.49–28.89 GHz · simulated |
| [Wide-stopband filtenna](wide-stopband.md) | [Filtenna_5G.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/Filtenna_5G.aedt) | 2020 R1 | 23.07–30.99 GHz · measured |
| [Aerospace filtenna](aerospace-filtenna.md) | [SIW_DUAL222.aedt (ZIP)](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL222.zip) | 2023 R1 | 24.25–29.06 GHz · measured |
| [Dual-polarized element and 2 × 2 array](dual-polarized.md) | [SIW_DUAL - unit.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL%20-%20unit.aedt) · [SIW_DUAL - array.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL%20-%20array.aedt) | 2018.0 | 25.81–29.85 GHz · element |

The compact SIW, wide-stopband and both dual-polarized files use the design name `HFSSDesign1`. Choose the file first. For the aerospace antenna, **extract `SIW_DUAL222.zip`** and open `SIW_DUAL222.aedt`. Select **`ok1`** for the element or **`ok10`** for the 1 × 4 array. The bands in the table come from the papers. Run the models locally to generate solution data.

## [Compact SIW filtenna](compact-siw.md)

An SMPM connector feeds a cavity beneath the patches. Four apertures in the cavity roof couple energy to the radiating layers. The [cavity drawing](siw-cavity.svg) shows the via fence, feed pin and coupling apertures.

**Before solving `SIW_DUAL.aedt`**, save a working copy and change `hh` from `0.6mm` to `0mm`. This closes the gaps in the exploded view. Check the connector alignment with port 1, then validate the model.

[![Exploded view of the 5 mm square filtenna showing the stacked patches, SIW cavity and SMPM connector.](filtenna-stack.svg)](compact-siw.md)

## [Wide-stopband filtenna](wide-stopband.md)

A probe feeds the lower patch. Two shorting pins, an X-shaped loop and four parasitic strips control the radiation nulls. The [project guide](wide-stopband.md) identifies the saved sweeps, gain plots and parameter studies.

[![Exploded view of the 6 mm square filtenna with an X-shaped filtering loop between the radiating and driven patches.](filtenna-overview.svg)](wide-stopband.md)

## [Aerospace filtenna · Upper stopband to 50 GHz](aerospace-filtenna.md)

Four vertical dumbbells connect pairs of circular pads on the radiating and driven layers. They help suppress unwanted radiation near 47 GHz. The [paper](https://doi.org/10.1109/JMASS.2024.3445257) reports more than **19.1 dB** of measured upper-stopband suppression from **30 to 50 GHz**.

The [project guide](aerospace-filtenna.md) shows the [element stack](aerospace-filtenna.svg), compares the saved materials with the paper and explains how to set up broadside excitation. In the array below, port 1 is on the right and adjacent elements are 5.28 mm apart.

[![Top view of the four-element aerospace filtenna array. The ports run from 4 on the left to 1 on the right.](aerospace-array.svg)](aerospace-filtenna.md#run-the-array)

## [Dual-polarized element and 2 × 2 array](dual-polarized.md)

Two perpendicular feeds excite a common SIW cavity. Slots in the cavity roof couple energy to the stacked patches. The 2 × 2 array uses differential excitation to reduce cross-polarization. The [project guide](dual-polarized.md#array-port-map) maps all eight ports and shows how to select each polarization.

**Before solving the unit**, set `h` from `2mm` to `0mm` in a working copy of `SIW_DUAL - unit.aedt`. This closes the display gaps. The array is already assembled.

[![Exploded view of a dual-polarized filtering element and top view of the 2 × 2 array with 6 mm pitch and eight labeled feed ports.](dual-polarized-array.svg)](dual-polarized.md)

## Publications

Please cite the paper associated with each model, guide or drawing you use, including when you report simulation results. The [citation file](CITATION.cff) includes full author lists and publication details.

| Project or design | Corresponding paper |
| --- | --- |
| `SIW_DUAL.aedt` | [Millimeter Wave Filtenna with Compact Size for 5G Applications](https://doi.org/10.1109/iWEM53379.2021.9790547) · IEEE iWEM, 2021 |
| `Filtenna_5G.aedt` | [Millimeter-wave filtenna for 5G application with multiple controllable radiation nulls and wide stopband](https://doi.org/10.1002/mop.33951) · *Microwave and Optical Technology Letters*, 2024 |
| `SIW_DUAL222.zip` · element and array | [Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications](https://doi.org/10.1109/JMASS.2024.3445257) · IEEE JMASS, 2024 |
| `SIW_DUAL - unit.aedt` and `SIW_DUAL - array.aedt` | [Dual polarized Antenna and Array with Filtering Response and Low Cross Polarization for 5G Millimeter Wave Applications](https://doi.org/10.1109/GSMM53250.2021.9511913) · IEEE GSMM, 2021 |
