# Dual polarized Antenna and Array with Filtering Response and Low Cross Polarization for 5G Millimeter Wave Applications

[All projects](README.md) · [Download the unit](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL%20-%20unit.aedt) · [Download the array](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL%20-%20array.aedt) · [Read the paper](https://doi.org/10.1109/GSMM53250.2021.9511913)

Both files contain one Driven Modal design named **`HFSSDesign1`**. The project headers specify Ansys Electronics Desktop `2018.0`.

| Project | Model | Before solving |
| --- | --- | --- |
| [SIW_DUAL - unit.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL%20-%20unit.aedt) | 10 × 10 mm element, two wave ports | Set **`h = 0mm`** in a working copy. The original uses `h = 2mm` to separate the layers for display. |
| [SIW_DUAL - array.aedt](https://github.com/jiawang-bao/5G-mmWave-Filtennas-HFSS/raw/refs/heads/main/SIW_DUAL%20-%20array.aedt) | 16 × 16 mm array, eight wave ports | The layers are assembled. Keep `the = 0deg` for the broadside reference. |

![Exploded view of a dual-polarized filtering element and top view of the 2 × 2 array with 6 mm pitch and eight labeled feed ports.](dual-polarized-array.svg)

The drawings use HFSS coordinates with +x to the right and +y upward. The array view projects the feed positions onto the top layer. The four patch centers are at (±3, ±3) mm. Neighboring elements share via walls, giving a **6 mm pitch** in both directions.

## Single element

![Feed and coupling layers in the same orientation. Port 1 enters from the bottom and port 2 from the left. The cavity roof has crossed slots and four L-shaped slots.](dual-polarized-feeds.svg)

The bottom copper has two perpendicular coplanar feeds. Port 1 is at **(0, −5) mm** and port 2 at **(−5, 0) mm**. The SIW cavity couples through the slotted layer to a 3 mm driven patch and a 2.7 mm upper patch. The paper relates the upper-band radiation null to opposing currents on the radiating patch near 33 GHz.

1. After setting `h = 0mm`, check the layer contacts, both wave ports and the radiation boundary. Validate the design.
2. Solve **`Setup1`** at 28 GHz and run **`Sweep`**. Plot `dB(S(1,1))` and `dB(S(2,2))` for matching and `dB(S(2,1))` for coupling.
3. For radiation patterns, open **Edit Sources**. The file excites port 1 at 1 W with port 2 at 0 W. Swap the powers for the second polarization. Use `Infinite Sphere1` for the φ = 0° and 90° cuts and `Infinite Sphere3` for broadside gain.

## Array port map

The table follows the HFSS **top view** above. Figure 6(b) of the paper shows the feed side. The HFSS port numbers identify individual feeds, while the H and V labels in the paper identify polarization and element.

| Board edge | Port centers (x, y) in mm | Polarization | Saved incident powers | Saved phases |
| --- | --- | --- | --- | --- |
| Bottom | P1 (−3, −8), P3 (+3, −8) | Vertical | 1 W, 1 W | 0°, `the` |
| Top | P7 (−3, +8), P6 (+3, +8) | Vertical | 1 W, 1 W | 180°, `180deg + the` |
| Left | P8 (−8, +3), P2 (−8, −3) | Horizontal | 0 W, 0 W | 180°, 180° |
| Right | P5 (+8, +3), P4 (+8, −3) | Horizontal | 0 W, 0 W | 0°, 0° |

- **Vertical polarization.** The saved excitation drives P1, P3, P6 and P7. The upper and lower rows differ by 180° to account for the feed orientation. The variable `the` sets the phase difference between columns. At broadside it is 0°.
- **Horizontal polarization.** In a working copy, set P2, P4, P5 and P8 to 1 W each and the other four ports to 0 W. Keep the saved phases for differential excitation between the left and right sides.
- **Results.** Validate the array and solve `Setup1` and `Sweep`. Open `Realized Gain Plot 9` for the θ and φ components at 28 GHz. In `Active S Parameter Plot 1`, inspect only ports with nonzero incident power. The array also includes the single-frequency setups `24G` and `32G`.

## Frequency and material notes

Both projects have a 40-point discrete sweep from 20 to 34 GHz with field saving. The frequency grid skips exactly 28 and 33 GHz. Use `Setup1 : LastAdaptive` at 28 GHz and add a separate 33 GHz discrete point with field saving to compare the currents in Fig. 4.

| Layer | HFSS projects | Paper, Section II-A |
| --- | --- | --- |
| Upper substrate | RT/duroid 5880, 0.762 mm | TLY-5, 0.762 mm |
| Bonding film | FR-27, 8.6 mil (0.21844 mm) | FR-27, 0.22 mm |
| Cavity substrate | RO4003, 0.406 mm | RO4003, 0.406 mm |

The upper substrate has εᵣ = 2.2 and tan δ = 0.0009 in both descriptions. FR-27 has εᵣ = 2.79. RO4003 has εᵣ = 3.55 and tan δ = 0.0027.

## Published performance

The paper reports a **25.81–29.85 GHz** −10 dB impedance band for both element ports, isolation above **20 dB** and an average passband gain of about **5 dBi**. For the 2 × 2 array, Fig. 9 shows simulated scanning to **±20°** and active reflection below −10 dB over **26.5–29.5 GHz**. These are published results. No new HFSS simulation was run for this guide.

## Citation

Jia Wang Li, Lei Xiang, Yun Hu, and Wei Hong, “Dual polarized Antenna and Array with Filtering Response and Low Cross Polarization for 5G Millimeter Wave Applications,” *2021 13th Global Symposium on Millimeter-Waves & Terahertz (GSMM)*, 2021. [doi:10.1109/GSMM53250.2021.9511913](https://doi.org/10.1109/GSMM53250.2021.9511913)
