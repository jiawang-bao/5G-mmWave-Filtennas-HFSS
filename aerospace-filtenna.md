# Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications

[All designs](README.md) · [Download the HFSS project (ZIP)](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL222.zip) · [Read the paper](https://doi.org/10.1109/JMASS.2024.3445257) · [View the element](aerospace-filtenna.svg)

The **6 × 6 mm** element uses a full-mode substrate-integrated waveguide (FMSIW) cavity beneath two stacked patches. The measured −10 dB impedance band spans **24.25–29.06 GHz**. The design targets unwanted radiation well above that band, with more than **19.1 dB** of measured suppression from **30 to 50 GHz**.

## Open the project

Extract [SIW_DUAL222.zip](SIW_DUAL222.zip) and open **`SIW_DUAL222.aedt`** in Ansys Electronics Desktop. The original project was saved in **2023 R1** and contains **42 HFSS designs**. Start with the two designs below. They share the same dielectric stack.

| Design | Geometry | What to inspect |
| --- | --- | --- |
| [`ok1`](#run-the-element) | 6 × 6 mm element, one wave port | Four vertical dumbbells, nested rings and two via fences |
| [`ok10`](#run-the-array) | 21.84 × 6 mm array, four wave ports | 1 × 4 layout, 5.28 mm pitch along the x-axis and progressive phase |

The drawing below shows the **published element**. Check the [material differences](#materials-in-the-project-and-paper) before comparing a new simulation with the published results.

![Exploded view and four copper layouts of the 6 mm aerospace filtenna. Four vertical dumbbells join pairs of circular pads on M1 and M2. A perimeter via fence surrounds the patches.](aerospace-filtenna.svg)

This schematic follows Figs. 1–2 and Table II. The exploded view separates the layers and omits the perimeter via barrels. The plan views show their positions. The via diameters and the lengths of the short slots on the right of M3 are approximate. The printed values of *l*₈ and *l*₉ in Table II conflict with the proportions in Fig. 2(c), so the drawing follows the figure for these slots.

## How the antenna filters the signal

1. **Cavity feed.** An SMPM connector below M4 excites the cavity between M4 and M3. Slots in M3 couple energy to the driven patch. The cavity produces a radiation null near 37 GHz.
2. **Lower stopband.** The two opposing U-shaped slots in the driven patch on M2 and the nested square rings around the center pad on M1 introduce two lower-band radiation nulls.
3. **Upper stopband.** Each vertical dumbbell consists of two circular pads joined by a blind via through the upper substrate. In Fig. 12, the simulated broadside realized gain at 47 GHz falls from 6.01 dBi without the blind vias to −12.5 dBi with them.
4. **Perimeter fence.** A separate row of through vias connects the M1 frame to ground on M4. This fence helps suppress surface waves and improve pattern symmetry. The inner via fence forms the cavity wall between M3 and M4.

## Run the element

1. Select **`ok1`**. The stacked layers are already in place (`h = hh = 0mm`). Check the wave port and radiation boundary, then validate the design.
2. Analyze **`Setup1`** at 27 GHz and its **`Sweep`**. The discrete sweep saves fields at 150 linearly spaced frequencies from 20 to 50 GHz. Add **26 GHz** and **47 GHz** explicitly in a working copy for exact comparisons at those frequencies.
3. Plot `dB(S(1,1))` for input matching. Use `Infinite Sphere2` for broadside realized gain and `Infinite Sphere1` for the φ = 0° and 90° cuts.

## Run the array

![M1 layout of ok10 with a 5.28 mm pitch. Port 4 is at x = −7.92 mm and port 1 is at x = 7.92 mm.](aerospace-array.svg)

1. Select **`ok10`**. The top view shows the port order. Ports 1 through 4 run from right to left, in the negative x-direction.
2. Check the four wave ports, validate the model and run `Setup1` and `Sweep`. The frequency grid matches `ok1`. Include **26 GHz** explicitly to inspect the pattern in Fig. 18.
3. In **Edit Sources**, each port has 1 W. The phases for ports 1–4 are `0`, `th`, `2 × th` and `3 × th`. The saved postprocessing variable `th = −135deg` controls the phase increment between adjacent ports. **Set `th = 0deg` for broadside** in a working copy. Use `Infinite Sphere1` for the φ = 0° pattern cut.

## Materials in the project and paper

| Layer | `ok1` and `ok10` | Paper, Section II-A |
| --- | --- | --- |
| Upper substrate | RT/duroid 5880, 1.20 mm, εᵣ = 2.2, tan δ = 0.0009 | F4B220, 1.20 mm, εᵣ = 2.2, tan δ = 0.0009 |
| Bonding film | FR-27, 0.249 mm, εᵣ = 2.74, loss tangent unspecified | Rogers 4450F, 0.248 mm, εᵣ = 3.52, tan δ = 0.004 |
| Cavity substrate | RO4003, 0.203 mm, εᵣ = 3.55, tan δ = 0.0027 | RO4003C, 0.203 mm, εᵣ = 3.55, tan δ = 0.001 |

The [5 mm SIW element](compact-siw.md) and [probe-fed wide-stopband element](wide-stopband.md) correspond to references [29] and [30] in the paper. Each has a separate HFSS project.

## Published results

| Quantity | Simulated element | Measured element |
| --- | --- | --- |
| −10 dB impedance band | 24.18–28.48 GHz | 24.25–29.06 GHz |
| Fractional bandwidth | 16.3% | 18.0% |

The authors also simulated a **1 × 4 array** with a 5.28 mm element pitch. At 26 GHz they report 10.7 dBi broadside gain and less than 2 dB scan loss at ±45°. These results come from Section III and Figs. 16 and 18 of the paper. No new HFSS simulation was run for this guide.

## Citation

Jiawang Li, Yitong Shi, and Lei Xiang, “Compact Wide Upper Stopband Suppression Filtering Antenna for Aerospace Applications,” *IEEE Journal on Miniaturization for Air and Space Systems*, vol. 5, no. 4, pp. 211–220, Dec. 2024. [doi:10.1109/JMASS.2024.3445257](https://doi.org/10.1109/JMASS.2024.3445257)
