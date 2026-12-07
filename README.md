# Ford Ranger 2.5 TDCi (WL-C) — Bosch EDC16C7-7.30 (`SW 1037500027P382_v95`) Stage 1+ Tuning Package

[![ECU](https://img.shields.io/badge/ECU-Bosch_EDC16C7--7.30-0ea5e9?style=for-the-badge)](https://github.com/AyemKaan/Ford-Ranger-2.5-TDCi-WLC-EDC16C7-7)
[![SW](https://img.shields.io/badge/SW-1037500027P382__v95-38bdf8?style=for-the-badge)](https://github.com/AyemKaan/Ford-Ranger-2.5-TDCi-WLC-EDC16C7-7)
[![Stage 1+](https://img.shields.io/badge/Stage_1+-175--180_PS_%2F_400--410_Nm-22c55e?style=for-the-badge)](./TECHNICAL_REPORT.md)
[![Popcorn](https://img.shields.io/badge/Popcorn_Hardcut-4500_RPM-f97316?style=for-the-badge)](./TECHNICAL_REPORT.md)
[![EGR](https://img.shields.io/badge/EGR-OFF_%2B_DTCs_Masked-ef4444?style=for-the-badge)](./TECHNICAL_REPORT.md)
[![Checksum](https://img.shields.io/badge/Checksum-0xCAFEAFFE_Verified-10b981?style=for-the-badge)](./TECHNICAL_REPORT.md)

Firmware-audited **Rev 3** calibration package (**Stage 1+ ~175–180 PS / ~400–410 Nm**, **4500 RPM Vertical-Wall Popcorn Hardcut**, and **Overrun-Safe EGR Delete + OBD DTC Masking**) for the **2011 Ford Ranger 2.5 TDCi (`WL-C`)** equipped with **Bosch EDC16C7-7.30** (`MPC555/556` + `1 MB AM29BL802CB` External Flash).

All modified maps, limiters, scaling factors, DTC error classes, DSM Fault Identification (`FID`) links, End-of-Injection (`EOI`) combustion timing, and `BlockCheck` / `MoCROM` checksums were verified directly by disassembling the ECU's own PowerPC (`MPC` + `FLS`) machine code alongside cross-referenced Bosch EDC16 A2L definitions.

---

## Vehicle & ECU Specifications

| Parameter | Value |
| :--- | :--- |
| **Vehicle / Engine** | 2011 Ford Ranger 2.5 TDCi (`WL-C` 4-cyl 16V Common-Rail, Euro 4) |
| **Stock Output** | `143 PS` (`105 kW`) / `330 Nm` |
| **Target Stage 1+ Output** | `~175–180 PS` / `~400–410 Nm` |
| **ECU Hardware** | Bosch **EDC16C7-7.30** (`MPC555/556` + `1,048,576`-byte `AM29BL802CB` External Flash) |
| **Software / Calibration ID** | `1037500027P382_v95` (`EWLC0EDC16C7-7.30`, `00018881WLEGMazdA`) |
| **Data Format** | 16-bit Big-Endian (`HiLo` / Motorola) |
| **DPF Hardware / Software** | **Factory Absent** (verified via module pointer table, 163-row OBD DTC table, and zeroed `InjCrv` post-injection maps) |
| **Flashing Method** | **KTAG BDM Only (External Flash `.FLS`)** — *do NOT flash via OBD* (KWP2000 RSA check at `MPC:0x003AFC`) |

---

## Repository Files & SHA256 Checksums

| File | Description | Size | SHA256 |
| :--- | :--- | :---: | :--- |
| [`backup.FLS`](./backup.FLS) | Original factory KTAG BDM External Flash read | `1,048,576` B | `7867BE5D8218C8BF8F5D0B4B3CC34007091E75C36A867ACE04E6D89C79B2B851` |
| [`backup.MPC`](./backup.MPC) | Original factory KTAG BDM internal `MPC555/556` read (reference for firmware disassembly) | `459,008` B | — |
| [`Stage1Plus_Popcorn4500_EGRoff/Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_CHK.FLS`](./Stage1Plus_Popcorn4500_EGRoff/Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_CHK.FLS) | **Ready-to-flash KTAG BDM file (Rev 3, Checksum corrected `0x0FDFFC`: `0xEBC2078C -> 0x46C78F0F`)** | `1,048,576` B | `CA89BD565BC4096B4618556D75BEFC0A3B51472E7F688AB7C6881118D21A1A43` |
| [`Stage1Plus_Popcorn4500_EGRoff/Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_NOCHK.FLS`](./Stage1Plus_Popcorn4500_EGRoff/Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_NOCHK.FLS) | Raw unchecksummed Rev 3 External Flash (for WinOLS / tool-based checksum tools) | `1,048,576` B | `5F768A41FB522F75697A368EEE026236635C49F41E64F78EB27D4DDB91F42D1C` |
| [`TECHNICAL_REPORT.md`](./TECHNICAL_REPORT.md) | Complete engineering report, WinOLS addresses, PowerPC disassembly proofs & EOI/AFR audit | — | — |

> **Privacy & Cleanliness Note:** Private EEPROM / PATS immobilizer / VIN data (`backup.EPR` and the combined `backup` container) and third-party DAMOS packs are intentionally excluded via `.gitignore`.

---

## Calibration Summary (Rev 3)

- **Byte-Level Integrity:** `5,666` modified bytes total in `_CHK.FLS` (`5,662` calibration bytes + `4` checksum bytes at `0x0FDFFC..0x0FDFFF`, **0 stray bytes**). Executable code (`0x000000..0x0BFFFF`), calibration header + `MoCROM` (`0x0C0000..0x0C10B1`), checksum chain links + RSA signature (`0x0FDF70..0x0FDFFB`), and trailing `0xFF` padding (`0x0FE000..0x0FFFFF`) are **100% untouched**.
- **Driver's Wish (`AccPed_trqEng_MAP`, `0x0C106E`, `16x16`):** Idle (`0..675 RPM`) and low/cruise pedal (`<= 55%`) left factory stock; `1000..5200 RPM` above `60%` pedal scaled progressively `+2%` to `+8%` (ceiling `122.0 mm³/str`).
- **IQ Limiters & 4500 RPM Vertical Popcorn (`0x0CA69A`, `0x0CA7E0`, `0x0CA2CE`, `0x0CA5E2`):**
  - Peak net IQ raised from `82.70` to **`97.50 mm³/str`** (gross `102.5 mm³/str`, ceiling `0x0CA5E2` raised `100.00 -> 110.00 mm³/str`).
  - Breakpoint wall tightened to `4500 -> 4501 RPM` (`52.00 -> 0.00 mm³/str` net; `57.0 -> 0.0 mm³/str` gross) for clean cut without hanging on interpolated mid-values.
- **Cold-Engine Warm-Up Protection Restored (`0x0CA648`, `1x20`):** Verified in `MPC:0x03D8E8` / `FLS:0x823FC0` as the `< 70 °C` warm-up limiter (`750..4500 RPM` restored 100% to factory `91.79..38.17 mm³/str`; only `4501..4900 RPM = 0` kept).
- **Smoke / Lambda Limiters (`FlMng`, `0x0CBDBC` & `0x0CC8FA`, `16x29`):** Calibrated via exact firmware formula `IQ = (MAF * 690) / MapVal` to **`900–915`** (`λ ≈ 1.077–1.10`, `AFR >= 15.6`) for clean smoke-free Stage 1+ power while preserving any cells already richer from factory.
- **Boost Control & `P2263` Spool-Lag Margin (`PCR`):**
  - `4× Boost Target` (`0x0EB6B4..`, `20x20`): `+0.20 bar` peak (`1150 -> 1350 mbar` gauge / `~2350 mbar` abs); `<= 1250 RPM` and low load untouched.
  - `2× Boost Limiter vs Atmo` (`0x0EC484`, `0x0EDEEA`): `1370 mbar` at sea level, altitude columns proportionally scaled.
  - `SVBL` (`0x0EC70C`): `1150 -> 1380 mbar`.
  - `PCR_DevPos` (`0x0EE762`, `12x12`): 27 active cells at `1800/2000/2600 RPM` raised `200 -> 300 mbar` to avoid false `P2263` underboost codes during rapid spool (`P2263` DTC `0x0C8E1A = 0x03` remains active).
- **Rail Pressure & Limiters (`0x0F0A3C..0x0F163C`):** All 7 `16x16` rail setpoint maps synchronized with `+15..+60 bar` (`1650 bar` ceiling; Rev 2's unintended `+155.5 bar` / `+123.5 bar` jumps on maps `#6` and `#7` eliminated). `SVRL #1/#2` (`0x0F062E`, `0x0F1BCA`), `0x0F1BCE`, and normal-temp cells (`40..65 °C`) of `0x0F08DA` (Fuel Temp Rail Max) set to `1660 bar`; high-temp protection (`70..95 °C`) and hardware trips (`1720 / 1750 bar`) kept stock.
- **Main SOI Advance (`0x0D0A56..0x0D3EF6`, 14× `20x20`):** `+0.7°..+2.0°` added strictly in high-load columns (`75..130 mm³/str`, `1800..4000 RPM`, capped at `20.0° BTDC`), keeping full-load **End-of-Injection (`EOI`) `<= +16.6° ATDC`** across the rev range to control EGT.
- **Fuel Temp Torque Limiter (`0x0C7896`, `15x10`):** 18 cells in `65–80 °C` (`3000–4250 RPM`) smoothed to align with `0x0F08DA` hot-fuel rail derating (`>= 85 °C` CP3 protection untouched).
- **EGR Delete + DTC Masking:** All `6` primary + `2` active secondary EGR hysteresis curves set to **`-100` (`0xFF9C`)** (verified overrun-safe at `IQ = 0` in `FLS:0x80C0D4`), EGR Base Duty (`0x0C37AA`) zeroed, and all 8 EGR DTC error-class bytes masked to `0x00` (verified in `MPC:0x0210C0 -> 0x0C90C2` with zero `FID 45` limp-mode dependency).

---

## Stock vs Rev 3 Comparison & EOI/AFR Audit

| RPM | Net IQ (`0.01 mm³`) | Gross IQ (`0.1 mm³`) | Boost Target Max (`mbar`) | Boost Lim Sea (`mbar`) | Rail Max (`0.1 bar`) | SOI (`°BTDC`) | EOI (`°ATDC`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1000` | `5880 -> 5880` | `638 -> 638` | `250 -> 250` | `250 -> 250` | `10200 -> 10200` | `4.0° -> 4.0°` | `+4.1° -> +3.9°` |
| `1500` | `8020 -> 8800` | `852 -> 930` | `857 -> 960` | `857 -> 980` | `11900 -> 12500` | `3.6° -> 3.6°` | `+11.8° -> +12.0°` |
| `2000` | `8130 -> 9650` | `863 -> 1015` | `1057 -> 1240` | `1057 -> 1260` | `13000 -> 13600` | `5.6° -> 6.9°` | `+14.2° -> +15.9°` |
| `2500` | `8250 -> 9750` | `875 -> 1025` | `1087 -> 1290` | `1087 -> 1310` | `14000 -> 14600` | `9.1° -> 10.9°` | `+14.8° -> +16.6°` |
| `3000` | `8270 -> 9750` | `877 -> 1025` | `1148 -> 1350` | `1148 -> 1370` | `15000 -> 15600` | `13.3° -> 15.1°` | `+14.4° -> +16.6°` |
| `3500` | `7660 -> 9150` | `816 -> 965` | `1149 -> 1350` | `1149 -> 1370` | `16000 -> 16500` | `16.2° -> 17.7°` | `+12.6° -> +15.8°` |
| `4000` | `6390 -> 8000` | `689 -> 850` | `966 -> 1150` | `962 -> 1170` | `16000 -> 16500` | `17.5° -> 18.8°` | `+9.6° -> +14.8°` |
| `4500` | `3850 -> 5200` | `435 -> 570` | `667 -> 820` (`52 mm³`: `760`) | `583 -> 840` | `16000 -> 16500` | `19.0° -> 19.7°` | `-2.2° -> +2.7°` |
| `4700 -> 4501` | `2610 -> 0` | `311 -> 0` | `464 -> 464` | `371 -> 371` | `16000 -> 16500` | `—` | `—` |

---

## KTAG BDM Flashing Instructions (Brick-Free Procedure)

1. Always keep a safe copy of your original full BDM backup (`backup`, `backup.MPC`, `backup.EPR`, `backup.FLS`).
2. Connect a stable `12.5–13.5 V` bench power supply to the KTAG setup.
3. In KTAG BDM, select **External Flash (`ExtFlash` / `.FLS` / Maps) write ONLY** — **do NOT write or touch `MPC` or `EPR`**.
4. Select `Stage1Plus_Popcorn4500_EGRoff/Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_CHK.FLS`.
5. If KTAG prompts *"Select original file for checksum verification"*, point it to `backup.FLS` (or write `_NOCHK.FLS` if you explicitly want KTAG to compute checksums from scratch; `_CHK.FLS` already passes all 4 ECU `0xCAFEAFFE` checksums).
6. **Never flash this file over OBD** — OBD flashing triggers the 1024-bit RSA signature check (`0x0FDF7C..0x0FDFFB` via `MPC:0x003AFC`), whereas BDM bypasses OBD RSA and the ECU bootloader verifies only `BlockCheck` + `MoCROM`.
7. On the first test drive, log **actual vs requested boost** (to check VGT overshoot with stock VGT base duty) and verify no `P0101` MAF plausibility code triggers during extended idle with EGR closed.

---

## Disclaimer

This calibration package is intended strictly for **off-road / closed-course / motorsport** use and educational ECU reverse-engineering research. Inspect your vehicle's mechanical condition (turbocharger, injectors, CP3 pump, intercooler hoses, clutch/flywheel) before flashing any performance software. You assume full responsibility for compliance with local emissions and road-use regulations.
