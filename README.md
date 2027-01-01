# 5G Millimeter-Wave Filtennas

This collection includes **three Ansys HFSS projects** for stacked-patch filtering antennas. The first two projects model individual elements. The aerospace project includes a single element and a four-port linear array.

[Download all three HFSS projects, guides and drawings](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/archive/refs/heads/main.zip)

| Design guide | HFSS project | Ansys Electronics Desktop | Published −10 dB impedance band |
| --- | --- | --- | --- |
| [Compact SIW filtenna](compact-siw.md) | [SIW_DUAL.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL.aedt) | 2023 R1 | 23.49–28.89 GHz · simulated |
| [Wide-stopband filtenna](wide-stopband.md) | [Filtenna_5G.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/Filtenna_5G.aedt) | 2020 R1 | 23.07–30.99 GHz · measured |
| [Aerospace filtenna](aerospace-filtenna.md) | [SIW_DUAL222.aedt (ZIP)](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL222.zip) | 2023 R1 | 24.25–29.06 GHz · measured |

Open `HFSSDesign1` in either of the first two projects. For the aerospace antenna, **extract `SIW_DUAL222.zip`** and open `SIW_DUAL222.aedt`. Select **`ok1`** for the element or **`ok10`** for the 1 × 4 array. The bands in the table come from the papers. Run the models locally to generate solution data.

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

## Publications

- [Millimeter Wave Filtenna with Compact Size for 5G Applications](https://doi.org/10.1109/iWEM53379.2021.9790547) · IEEE iWEM, 2021
- [Millimeter-wave filtenna for 5G application with multiple controllable radiation nulls and wide stopband](https://doi.org/10.1002/mop.33951) · *Microwave and Optical Technology Letters*, 2024
- [Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications](https://doi.org/10.1109/JMASS.2024.3445257) · IEEE JMASS, 2024
