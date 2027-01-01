# Millimeter Wave Filtenna with Compact Size for 5G Applications

[All designs](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL.aedt) · [View SIW_DUAL.aedt](SIW_DUAL.aedt) · [Read the paper](https://doi.org/10.1109/iWEM53379.2021.9790547)

Open **`HFSSDesign1`** in [SIW_DUAL.aedt](SIW_DUAL.aedt) to explore the **5 × 5 mm filtering antenna**. An SMPM connector feeds a substrate integrated waveguide (SIW) cavity from below. Apertures in the cavity roof couple energy to two stacked patches. The upper patch consists of two square rings and a central pad.

![Exploded four-layer filtenna with the SMPM feed, SIW cavity and dimensioned top views of the upper and lower patches.](filtenna-stack.svg)

**Before solving**, save a working copy and set the design variable **`hh` to `0mm`**. The original project uses `hh = 0.6mm` to separate the layers and connector. The wave port stays in place. Check that the layers meet and that the connector aligns with port 1 before validating the model.

## Inside the SIW cavity

![The four apertures on M3, the offset feed pin on M4 and the 36 via positions that form the SIW cavity walls.](siw-cavity.svg)

The via fence connects M3 and M4 through 0.203 mm of RO4003. The feed pin is 0.40 mm from the board center. A second copper post sits below the main coupling slot, 0.90 mm from the center along the same axis. The drawings use the HFSS coordinate system and show both layers from above.

## Run the single element

The project contains one HFSS Modal Network design saved in Ansys Electronics Desktop 2023 R1. The paper also describes a 1 × 4 multibeam array in Figs. 5–6. This project contains the single element only.

1. With the stack reassembled, check the 50 Ω wave port on `Circle1` and the radiation boundary `Rad1`. Run **Validate**.
2. Solve **`Setup1`** at **27 GHz** and run its discrete **`Sweep`**. The saved sweep covers 10–40 GHz at 100 frequencies and stores the fields.
3. Open **S Parameter Plot 1** for `dB(S(1,1))` and **Realized Gain Plot 1** for broadside realized gain versus frequency. The gain report uses `Infinite Sphere2` at θ = 0° and φ = 0°.
4. To compare with Fig. 4, add **26 and 28 GHz** explicitly to a discrete sweep and save the fields. The original grid skips both frequencies. Use `Infinite Sphere1` for the φ = 0° and 90° cuts, with θ from −180° to 180° in 2° steps. Select the polarization components for co- and cross-polarized patterns.

## Compare the model with the paper

| Feature | Saved HFSS model | Paper |
| --- | --- | --- |
| M1 central pad | `pw3` = 1.30 mm | Fig. 1(c) lists *w*₃ = 1.10 mm |
| Upper dielectric | RT/duroid 5880, 1.524 mm | TLY-5, 1.524 mm |
| FR-27 bonding layer | 18.3 mil (0.46482 mm), εᵣ = 2.77, loss tangent unspecified | 0.465 mm, εᵣ = 2.77, tan δ = 0.0014 |

Both upper dielectric descriptions specify εᵣ = 2.2 and tan δ = 0.0009. The drawings follow the project dimensions.

The paper reports a simulated **−10 dB impedance band of 23.49–28.89 GHz**, three in-band resonances and two transmission zeros on each side of the passband. The repository includes the original project and report definitions. No new HFSS solve was performed.

## Related paper

The [2024 aerospace filtenna](aerospace-filtenna.md#which-hfss-file-is-closest) cites this work as reference [29]. Its final design adds four vertical dumbbells and an outer via fence.

## Citation

Jiawang Li, Yun Hu, Lei Xiang, Guangwen Jin, Zhenyu Pan, and Wei Hong, “Millimeter Wave Filtenna with Compact Size for 5G Applications,” *2021 IEEE International Workshop on Electromagnetics: Applications and Student Innovation Competition (iWEM)*, 2021. [doi:10.1109/iWEM53379.2021.9790547](https://doi.org/10.1109/iWEM53379.2021.9790547)
