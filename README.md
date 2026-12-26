# Sky130_Sec_Ref

A 5V-device security-hardened bandgap voltage reference with an integrated reference-integrity fault monitor (`RBAD`) in SKY130A (`118.0 × 192.5 µm`, 59 merged devices including 3×3 PNP core, ABBA error amplifier, startup, stacked-MIM RC filters, dual-window `RBAD` comparator, and on-macro `VHOLD` decoupling).

![sky130_sec_ref Layout](docs/images/sky130_sec_ref_layout.png)

## Post-Layout Performance

Full RC-extracted post-layout simulation (`VHOLD = 3.3 V`, 5 corners `TT/FF/SS/FS/SF` across `-40 / 27 / 85 °C`, and `N = 100` local-mismatch Monte Carlo on extracted devices).

| Parameter | Typical (`TT, 27 °C`) | Across Corners / PVT | Conditions |
|---|---:|---:|---|
| Output Voltage (`VREF`) | `1244.32 mV` | `1233.49 – 1251.72 mV` | 15 PVT points (`+2.76 mV` RC shift vs schematic) |
| Temperature Coefficient (`TC`) | `66.32 ppm/°C` | `53.85 – 83.02 ppm/°C` | `-40 °C` to `85 °C` (`50.65 ppm/°C` TT over `-40` to `125 °C`) |
| Line Regulation | `0.471 mV/V` | `0.471 – 0.504 mV/V` | `VHOLD = 2.7 V` to `3.6 V`, `27 °C` |
| Minimum Supply Voltage | `1.82 V` | `≤ 1.90 V` | Within `±1%` of nominal `VREF` |
| Quiescent Current / Power | `88.66 µA` / `292.6 µW` | `69.37 – 120.36 µA` | `VHOLD = 3.3 V`, 15 PVT points (incl. `RBAD` monitor) |
| Bias Current Output (`IBIAS`) | `9.60 µA` | `7.62 – 11.15 µA` | Into diode-connected `5/1` 5V NMOS mirror |
| PSRR (`10 Hz / 1 kHz / 100 kHz / 1 MHz`) | `67.3 / 67.2 / 51.7 / 51.0 dB` | `51.1 – 52.2 dB` @ `100 kHz` | `27 °C`, 5 corners |
| Cold-Start Settling (`±1%`) | `24.33 µs` | `22.38 – 26.25 µs` | `VHOLD`: `0 → 3.3 V` in `10 µs` (`TT 27°C / FF 85°C / SS -40°C`) |
| Reference Fault Flag (`RBAD`) | `0.48 mV` (steady) | `≤ 0.92 mV` (steady) · `3.30 V` (fault) | Asserts on `-1.5 V / 500 ns` `VHOLD` glitch, recovers to `0.48 mV` |
| Local Mismatch (`σ / 3σ`, `N = 100`) | `32.29 mV` (`2.60%` / `7.80%`) | `1169.6 – 1317.3 mV` | `TT, 27 °C`, RC-extracted devices (`median TC: 170.1 ppm/°C`) |
| Physical Verification | `0` Magic DRC · `0` Antenna · `0` KLayout DRC | Unique LVS (`59/59`, `27/27` nets, `5/5` pins) | `gds/sky130_sec_ref.gds` vs `netlist/sky130_sec_ref.spice` |

## Files

- `gds/sky130_sec_ref.gds` — hierarchical SKY130A layout (`118.0 × 192.5 µm`; pins: `vhold`, `vss`, `vref`, `ibias`, `rbad`)
- `netlist/sky130_sec_ref.spice` — schematic subcircuit (`_pex_c.spice` and full RC `_pex_rc.spice` also included)
- `verification/` — Magic DRC/antenna, KLayout MR DRC, layer density, and Netgen LVS reports
- `results/benchmark.json` — full 5-corner PVT, PSRR, cold-start, fault-monitor, and Monte Carlo data
- `LICENSE` — Apache-2.0
