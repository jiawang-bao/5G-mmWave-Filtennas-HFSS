# Millimeter-wave filtenna for 5G application with multiple controllable radiation nulls and wide stopband

[All designs](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/Filtenna_5G.aedt) · [View Filtenna_5G.aedt](Filtenna_5G.aedt) · [Read the paper](https://doi.org/10.1002/mop.33951)

![Exploded view of the 6 mm square HFSS filtenna with its radiating patch, X-shaped filtering loop, driven patch and probe feed](filtenna-overview.svg)

This Ansys HFSS project models a probe-fed stacked-patch filtering antenna for 5G. The design combines two shorting pins, an X-shaped radiation loop and four parasitic strips with the stacked patches to produce five radiation nulls. The paper reports a measured −10 dB impedance bandwidth of **23.07–30.99 GHz**.

## Run the model

1. Download the project and open `Filtenna_5G.aedt` in Ansys Electronics Desktop. The file was saved in version 2020 R1.
2. Select `HFSSDesign1` (Driven Modal). Run the validation check, then analyze `Setup1` and its discrete frequency sweep.
3. Under **Results**, open `S Parameter Plot 1` to inspect input matching. Use `Realized Gain Plot 1` and `Realized Gain Plot 2` to inspect the radiation response.

| Setup | Adaptive frequency | Frequency sweep |
| --- | ---: | --- |
| `Setup1` | 26 GHz | `Sweep` · 8–42 GHz, 100 discrete points |
| `Setup2` | 18 GHz | Single frequency |
| `Setup3` | 31 GHz | Single frequency |

The project includes nine Optimetrics studies. Run them separately to explore sensitivity to the design parameters. The repository excludes solver output, so generate the results locally before viewing the plots.

## Related paper

The [2024 aerospace filtenna](aerospace-filtenna.md#which-hfss-file-is-closest) cites this work as reference [30]. It uses a cavity feed on a board of the same size.

## Citation

Jiawang Li, Yuanwei Zhu, Yun Hu, and Wei Hong, “Millimeter-wave filtenna for 5G application with multiple controllable radiation nulls and wide stopband,” *Microwave and Optical Technology Letters*, vol. 66, no. 1, e33951, 2024. [doi:10.1002/mop.33951](https://doi.org/10.1002/mop.33951)
