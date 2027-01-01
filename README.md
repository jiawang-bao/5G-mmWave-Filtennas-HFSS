# 5G Millimeter-Wave Filtennas

Three papers explore how stacked patches and feed structures shape the radiation of 5G filtering antennas. This collection includes **two Ansys HFSS projects** and a [geometry guide for the aerospace filtenna](aerospace-filtenna.md). The final aerospace model is not included.

[Download both HFSS projects, all three guides and drawings](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/archive/refs/heads/main.zip)

| Design guide | HFSS project | Ansys Electronics Desktop | Published −10 dB impedance band |
| --- | --- | --- | --- |
| [Compact SIW filtenna](compact-siw.md) | [SIW_DUAL.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL.aedt) | 2023 R1 | 23.49–28.89 GHz · simulated |
| [Wide-stopband filtenna](wide-stopband.md) | [Filtenna_5G.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/Filtenna_5G.aedt) | 2020 R1 | 23.07–30.99 GHz · measured |
| [Aerospace filtenna](aerospace-filtenna.md) | [Related design only](aerospace-filtenna.md#which-hfss-file-is-closest) | — | 24.25–29.06 GHz · measured |

Both files contain a design named `HFSSDesign1`. Select the project by filename before opening the design. The bands above come from the papers. To generate solution data, run each project locally.

## [Compact SIW filtenna](compact-siw.md)

An SMPM connector feeds a cavity beneath the patches. Four apertures in the cavity roof couple energy to the radiating layers. The [cavity drawing](siw-cavity.svg) shows the via fence, feed pin and coupling apertures.

**Before solving `SIW_DUAL.aedt`**, save a working copy and change `hh` from `0.6mm` to `0mm`. This closes the gaps in the exploded view. Check the connector alignment with port 1, then validate the model.

[![Exploded view of the 5 mm square filtenna showing the stacked patches, SIW cavity and SMPM connector.](filtenna-stack.svg)](compact-siw.md)

## [Wide-stopband filtenna](wide-stopband.md)

A probe feeds the lower patch. Two shorting pins, an X-shaped loop and four parasitic strips control the radiation nulls. The [project guide](wide-stopband.md) identifies the saved sweeps, gain plots and parameter studies.

[![Exploded view of the 6 mm square filtenna with an X-shaped filtering loop between the radiating and driven patches.](filtenna-overview.svg)](wide-stopband.md)

## [Aerospace filtenna · Upper stopband to 50 GHz](aerospace-filtenna.md)

Four vertical dumbbells connect pairs of circular pads on the radiating and driven layers. They help suppress unwanted radiation near 47 GHz. The [paper](https://doi.org/10.1109/JMASS.2024.3445257) reports more than **19.1 dB** of measured upper-stopband suppression from **30 to 50 GHz**.

The [geometry guide](aerospace-filtenna.md#which-hfss-file-is-closest) compares the published 6 × 6 mm element with the 5 × 5 mm design in `SIW_DUAL.aedt`. The two designs share a cavity feed and nested rings. Only the published element has the four dumbbells and the outer via fence.

[![Exploded view and four copper layouts of the 6 mm aerospace filtenna. Four vertical dumbbells join pairs of circular pads on M1 and M2. A perimeter via fence surrounds the patches.](aerospace-filtenna.svg)](aerospace-filtenna.md)

## Publications

- [Millimeter Wave Filtenna with Compact Size for 5G Applications](https://doi.org/10.1109/iWEM53379.2021.9790547) · IEEE iWEM, 2021
- [Millimeter-wave filtenna for 5G application with multiple controllable radiation nulls and wide stopband](https://doi.org/10.1002/mop.33951) · *Microwave and Optical Technology Letters*, 2024
- [Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications](https://doi.org/10.1109/JMASS.2024.3445257) · IEEE JMASS, 2024
