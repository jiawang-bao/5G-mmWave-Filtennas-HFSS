# Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications

[All designs](README.md) · [Read the paper](https://doi.org/10.1109/JMASS.2024.3445257) · [Open the drawing](aerospace-filtenna.svg)

The **6 × 6 mm** element uses a full-mode substrate-integrated waveguide (FMSIW) cavity beneath two stacked patches. The measured −10 dB impedance band spans **24.25–29.06 GHz**. The design targets unwanted radiation well above that band, with more than **19.1 dB** of measured suppression from **30 to 50 GHz**.

**Model availability.** The collection contains a [related 5 mm SIW design](compact-siw.md). Neither of the two HFSS files reproduces the final element in Fig. 4(d) or the 1 × 4 array in Fig. 18.

![Exploded view and four copper layouts of the 6 mm aerospace filtenna. Four vertical dumbbells join pairs of circular pads on M1 and M2. A perimeter via fence surrounds the patches.](aerospace-filtenna.svg)

This schematic follows Figs. 1–2 and Table II. The exploded view separates the layers and omits the perimeter via barrels. The plan views show their positions. The via diameters and the lengths of the short slots on the right of M3 are approximate. The printed values of *l*₈ and *l*₉ in Table II conflict with the proportions in Fig. 2(c), so the drawing follows the figure for these slots.

## How the antenna filters the signal

1. **Cavity feed.** An SMPM connector below M4 excites the cavity between M4 and M3. Slots in M3 couple energy to the driven patch. The cavity produces a radiation null near 37 GHz.
2. **Lower stopband.** The two opposing U-shaped slots in the driven patch on M2 and the nested square rings around the center pad on M1 introduce two lower-band radiation nulls.
3. **Upper stopband.** Each vertical dumbbell consists of two circular pads joined by a blind via through the upper substrate. In Fig. 12, the simulated broadside realized gain at 47 GHz falls from 6.01 dBi without the blind vias to −12.5 dBi with them.
4. **Perimeter fence.** A separate row of through vias connects the M1 frame to ground on M4. This fence helps suppress surface waves and improve pattern symmetry. The inner via fence forms the cavity wall between M3 and M4.

## Which HFSS file is closest?

Open [SIW_DUAL.aedt](SIW_DUAL.aedt) → `HFSSDesign1` for the closest available geometry. Its nested rings, slotted driven patch and cavity feed resemble **Ant. III in Fig. 4(c)**. The dimensions and materials differ, so this is a qualitative comparison. See the [compact SIW guide](compact-siw.md) before solving that project.

| Feature | Published aerospace element, Fig. 4(d) | `SIW_DUAL.aedt` |
| --- | --- | --- |
| Board | 6 × 6 mm | 5 × 5 mm |
| Upper substrate | F4B220, 1.20 mm | RT/duroid 5880, 1.524 mm |
| Bonding film | Rogers 4450F, 0.248 mm | FR-27, 0.465 mm |
| Cavity substrate thickness | 0.203 mm | 0.203 mm |
| M1–M2 parasitic dumbbells | Four | None |
| M1 frame and through vias to M4 | Present | Absent |

[Filtenna_5G.aedt](wide-stopband.md) also has a 6 × 6 mm footprint. Its probe-fed patch and X-shaped loop distinguish it from the cavity-fed design. The two existing projects correspond to references [29] and [30] in the aerospace paper, respectively.

## Published results

| Quantity | Simulated element | Measured element |
| --- | --- | --- |
| −10 dB impedance band | 24.18–28.48 GHz | 24.25–29.06 GHz |
| Fractional bandwidth | 16.3% | 18.0% |

The authors also simulated a **1 × 4 array** with a 5.28 mm element pitch. At 26 GHz they report 10.7 dBi broadside gain and less than 2 dB scan loss at ±45°. These results come from Section III and Figs. 16 and 18 of the paper. No new HFSS simulation was run for this guide.

## Citation

Jiawang Li, Yitong Shi, and Lei Xiang, “Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications,” *IEEE Journal on Miniaturization for Air and Space Systems*, vol. 5, no. 4, pp. 211–220, Dec. 2024. [doi:10.1109/JMASS.2024.3445257](https://doi.org/10.1109/JMASS.2024.3445257)
