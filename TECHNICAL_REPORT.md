# Ford Ranger 2.5 TDCi — Stage 1 Plus + Popcorn (4500 RPM SVRL Hardcut) + EGR Delete Technical Calibration Report (Rev 4)

## 1. Vehicle, ECU, and File Identification

| Property | Value |
| :--- | :--- |
| **Vehicle / Engine** | 2011 Ford Ranger 2.5 TDCi (`WL-C`, Stock: 143 PS / 330 Nm) |
| **ECU Hardware** | Bosch **EDC16C7-7.30** (`MPC555/556` + `1 MB AM29BL802CB` External Flash) |
| **Software ID (SW)** | `1037500027P382_v95` (`EWLC0EDC16C7-7.30`, `00018881WLEGMazdA`) |
| **Data Format** | 16-bit Big-Endian (`HiLo` / Motorola) |
| **Original Flash** | `backup.FLS` (`1,048,576` bytes) |
| **Modified Flash (Checksum Corrected — KTAG BDM Ready)** | `Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_CHK.FLS` (`1,048,576` bytes) |
| **Modified Flash (Raw / Unchecksummed)** | `Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_NOCHK.FLS` (`1,048,576` bytes) |
| **SHA256 (`backup.FLS`)** | `7867BE5D8218C8BF8F5D0B4B3CC34007091E75C36A867ACE04E6D89C79B2B851` |
| **SHA256 (`_CHK.FLS` — Flash This)** | `8DE0D78E4ADAAFF97F2889AF420F01007AA7F74BE9B603D4753428FEF429A3A2` |
| **SHA256 (`_NOCHK.FLS`)** | `7EF0A981DED5AD4828051D7E9A3BEE90E3C3474034FC9FDC97D5BEEFA6ACBCFE` |
| **Checksum Update (`0x0FDFFC`)** | `0xEBC2078C` → **`0x28647D8F`** (`BlockCheck` + `MoCROM` = `0xCAFEAFFE` PASS) |
| **Total Modified Bytes (`_CHK.FLS`)** | `5,647` bytes (`5,643` calibration + `4` checksum bytes; **0** stray bytes) |
| **Target Power / Torque** | **Stage 1 Plus:** ~175–180 PS / ~400–410 Nm |

---

## 2. DAMOS Cross-Validation & PowerPC Firmware Verification

Because no exact `P382` / `1037500027` `.a2l` project exists in the reference archive, every map address, axis unit, scaling formula, and DTC/FID relation was verified through **cross-validation** against two independent sources:

1. **Reference Bosch EDC16 A2L / Binary Projects:**
   - `edc16_13.a2l` + `.s19` (`X000 B_EDC16`): Primary reference sharing the `0x8C0000` Bosch calibration base layout (`EngPrt`, `FMTC`, `FlMng`, `PCR`, `Rail`, `DSM`) and `COMPU_METHOD` conversions (`backup.FLS` header `0x0C02A9` explicitly tags `EDC16C31/.../X000`).
   - `e35374a0.a2l` + `.bin` (Ford/PSA `EDC16C34`): Cross-reference for `AccPed` (Driver's Wish), `AirCtl` (EGR), `EngPrt`, `PCR`, `PFlt` (confirming DPF absence), `Rail`, and `FlMng_rLmbdSmk_MAP`.
   - `4M534389.a2l` + `.hex` (BMW `EDC16C31` `1 MB AM29BL802CB`): `0x0C0000` 1 MB Flash calibration structure and `FlMng` lambda smoke limiters.

2. **Direct PowerPC Machine-Code Disassembly (`backup.FLS` + `backup.MPC`):**
   - Extracted the complete 260-entry Bosch module pointer table (`FLS:0x000058..0x000464`, indexed via `r15` = `0xFFFF0000` + `0x800058` / `0x8C0000` base).
   - Disassembled `EngPrt` torque/IQ limiting and `SVRL` (`MPC:0x03D888..0x03DC18` → `FLS:0x8190E8..0x819114` → `MPC:0x04704C` / `0x047FE0`), `DrvFlt` / `CoEng` torque-shaping paths (`MPC:0x02D10C..0x02DC64` / `MPC:0x0320DC..0x032308`), `FlMng` smoke limiter division (`MPC:0x03FBE4..0x03FF60`), `PCR_DevPos` (`FLS:0x809BC0..0x80A6DC`), `EGR` hysteresis control (`FLS:0x80BCF0..0x80C120`), `Rail` selection/limiting (`MPC:0x04EE88..0x050D00`), `Main SOI` selection & clamping (`MPC:0x0432CC..0x043BA8`), and `DSM` DTC/FID tables (`FLS:0x804440..0x8044B0`, `MPC:0x036000..0x0360B0`).

---

## 3. Factory DPF Absence Proof

This Euro 4 calibration (`1037500027P382_v95`) has **no factory DPF (Diesel Particulate Filter)**:

1. **Module Pointer Table:** No `PFlt` module pointer exists in `FLS:0x000058..0x000464`; the layout steps directly from `PCR` (`0x8EE704`) → `PCV/Prp` (`0x8EEEA8`) → `Rail` (`0x8EF1D0`).
2. **OBD DTC Table:** Across all 163 entries in `0x0C8734..0x0C8C4C`, there are zero DPF, differential pressure, or exhaust gas temperature DTCs (`P2002`, `P242F`, `P2452..P2463`, etc.).
3. **Post-Injection Maps:** `InjCrv` regeneration post-injection maps are zeroed from factory.

> Conclusion: No non-existent DPF switches were touched.

---

## 4. Modified Maps (WinOLS Addresses & Calibration Details)

### 4.1 Driver's Wish (`AccPed_trqEng_MAP`)
- **Address:** Header `0x0C106E` (`16x16`) | X-Axis (RPM): `0x0C1072` (`0..5200`) | Y-Axis (Pedal): `0x0C1092` (`0..8192`) | **Z-Data:** `0x0C10B2`
- **Unit / Scaling:** `0.1 mm³/str` (`0.1`)
- **Modification:** Idle/launch (`0..675 RPM`) and low/mid throttle (`<= 55%` pedal, `Y <= 4506`) remain 100% factory stock. `1000..5200 RPM` and `60%..100%` pedal (`Y = 4915..8192`) are increased progressively by **+2% to +8%** (ceiling `1220` = `122.0 mm³/str`, row monotonicity preserved).
  - Example `2000 RPM / 100%`: `1072` → **`1158`** (`115.8 mm³/str`)
  - Example `3600 RPM / 100%`: `1042` → **`1125`** (`112.5 mm³/str`)

---

### 4.2 Torque / Injection Limiters & True Bosch EDC16 `SVRL` Popcorn (`0x0CA5E0 = 4500 RPM`)
PowerPC disassembly of `DrvFlt` (`MPC:0x02D10C..0x02DC64`) and `CoEng` overrun logic (`MPC:0x0320DC..0x032308`) proved why torque-limiter-only popcorn cuts feel soft: when torque drops to `0`, `DrvFlt` filters fueling through time constant `0x0C6AE6 = 328` (with torque-limiter step-freeze disabled at `0x0C6254 = 0x00`), while `CoEng_trqOffsLim_C` (`0x0C7492 = +50`, `+5.0 mm³`) and the overrun delay timers (`0x0C746A..0x0C7490`) cushion the cut.

**Rev 4 switches Popcorn 4500 RPM to the true Bosch EDC16 Single Value Rev Limiter (`SVRL`, `EngPrt_nOvrSpd_C`) paired with a flat `4500..4700 RPM` fuel shelf:**
- **`0x0CA5E0` (`EngPrt_nOvrSpd_C`, `5100 → 4500 RPM`):** `MPC:0x03D888..0x03D8B0` directly compares `RPM > 0x0CA5E0` (zero hysteresis, zero delay) and triggers `FLS:0x8190E8..0x819114`, where enable bit 11 (`0x0C7388`) and `CoEng_stShOffOvrSpd_C` (`0x0C73C4 = 0x03`) are factory active.
- **Instant Reversible Hardcut, Zero DTCs:** Bit 1 (`MPC:0x04704C`) zeros main, pilot, and post IQ (`0.00 mm³`) and bit 0 (`MPC:0x047FE0` / `0x0480D4`) zeros injector duration (`0 µs`) in one cycle — completely bypassing `DrvFlt` and `CoEng` overrun damping. Bit 2 (`MPC:0x04E6C0`, PCV/rail dump) is **not** set in `0x03`, keeping rail pressure charged for instant recovery, and the shutoff is purely reversible with zero DTCs logged.
- **Flat `4500..4700 RPM` Fuel Shelf & Stock Cold Curve (`0x0CA648`):** Keeping `0x0CA69A` at `52.00 mm³` (`0x0CA7E0` / `0x0CA2CE` at `57.0 mm³`) across `4500..4700 RPM` keeps `DrvFlt` charged during `4500–4550 RPM` bounces for crisp `0 ↔ 52.00 mm³` combustion pulses (`4900..5000 RPM = 0` failsafe preserved). Cold-engine curve `0x0CA648` is restored **100% factory stock** (`backup.FLS` verbatim) since `0x0CA5E0 = 4500` enforces the cold over-rev cut too.

| Map | Header / Axis / Z Address | Size | Unit | Modification (Rev 4) |
| :--- | :--- | :---: | :---: | :--- |
| **SVRL (`EngPrt_nOvrSpd_C`)** | `0x0CA5E0` (Scalar) | `1x1` | `RPM` | `5100` → **`4500 RPM`** (instant reversible hardcut, 0 DTC, rail stays pressurized). |
| **Ceiling IQ Limiter** | `0x0CA5E2` / Z: `0x0CA616` | `1x25` | `0.01 mm³/str` | All `10000` (`100.00`) cells → **`11000`** (`110.00 mm³/str`). |
| **Main Net IQ Limiter (`EngPrt_qLim_CUR`)** | `0x0CA69A` / X: `0x0CA69C` / Z: `0x0CA6CE` | `1x25` | `0.01 mm³/str` | Stock X-axis preserved (`[4500, 4700, 4900, 4910, 5000]`). Peak `8270 → 9750` (`97.50 mm³/str`), `3500`: `9150`, `4250`: `6800`, **`4500..4700 RPM = 5200` (`52.00 mm³` flat shelf)**, **`4900..5000 RPM = 0`**. |
| **Cold-Start / Warm-Up Protection Limiter** | `0x0CA648` / X: `0x0CA64A` / Z: `0x0CA672` | `1x20` | `0.01 mm³/str` | **Restored 100% factory stock (`backup.FLS` `0x0CA648..0x0CA699` verbatim, `0` diffs)**; cold `4500 RPM` cut handled by `0x0CA5E0` SVRL. |
| **Gross IQ Limiters (`EngPrt_trqNLim_CUR` & `Eng_trqSpd_CUR`)** | `0x0CA7E0` (X: `0x0CA7E2`, Z: `0x0CA814`) & `0x0CA2CE` (X: `0x0CA2D0`, Z: `0x0CA302`) | `1x25` (2×) | `0.1 mm³/str` | Stock X-axis preserved. Peak `877 → 1025` (`102.5 mm³/str`), `3500`: `965`, `4250`: `730`, **`4500..4700 RPM = 570` (`57.0 mm³` flat shelf)**, **`4900..5000 RPM = 0`**. |

- **Complete Rev 4 Z-Curves:**
  - `0x0CA5E0` (`EngPrt_nOvrSpd_C`): **`4500`** (`0x1194`)
  - `0x0CA6CE` (`0x0CA69A`): `[6368, 6368, 6368, 6368, 4800, 5310, 5880, 7300, 8800, 9450, 9650, 9750, 9750, 9750, 9750, 9500, 9150, 8650, 8000, 6800, 5200, 5200, 0, 0, 0]`
  - `0x0CA672` (`0x0CA648`): `[9179, 9179, 9179, 9179, 9179, 9179, 9179, 9168, 8695, 8650, 8440, 8385, 7920, 7320, 6650, 5860, 4798, 3817, 3093, 2000]` *(100% factory stock)*
  - `0x0CA814` & `0x0CA302`: `[687, 687, 687, 687, 530, 581, 638, 780, 930, 995, 1015, 1025, 1025, 1025, 1025, 1000, 965, 915, 850, 730, 570, 570, 0, 0, 0]`

---

### 4.3 Smoke Limiters (`FlMng` Smoke Maps)
- **Z-Data Addresses (2 Identical Maps):** `0x0CBDBC` and `0x0CC8FA` (`16x29`)
- **Shared Axes:** X (16 RPM): `0x0CC89E` (`700..4500`) | Y (29 MAF `0.1 mg/str`): `0x0CC8C0` (`2500..18000`)
- **Verified Firmware Formula (`MPC:0x03FCAC` / `0x03FF18`):** `IQ_smoke (0.01 mm³/str) = (MAF * 690) / MapVal` → **Lower map value = more fuel** (`MapVal ≈ 840 * λ`).
- **Modification (Rev 3 — Clean Smoke-Free `λ ≈ 1.07–1.10` Calibration):**
  - `700..1000 RPM` and low airflow (`MAF <= 600 mg/str`) left 100% factory stock (no low-RPM smoke).
  - `1250..4500 RPM` and `MAF >= 625 mg/str` smoothly blended (reaching full target at `MAF = 775 mg/str`):
    - `1250 RPM`: **`905`** (`λ ≈ 1.077`)
    - `1500..2750 RPM`: **`900`** (`λ ≈ 1.071`; `83.8 mm³/str` / `AFR ≈ 15.62` at `~1093 mg/str` peak `1500 RPM` MAF)
    - `3000..3500 RPM`: **`905`** (`λ ≈ 1.077`)
    - `3750..4500 RPM`: **`915`** (`λ ≈ 1.089`)
  - Any factory cell already lower (richer) than target was preserved (`min(old, target)`).
  - Verified Smoke Limit at `1250 mg/str` MAF: `2000–2500 RPM` (`Z=900`) → **`95.83 mm³/str`**, `3000–3500 RPM` (`Z=905`) → **`95.30 mm³/str`**, `4000–4500 RPM` (`Z=915`) → **`94.26 mm³/str`**.

---

### 4.4 Boost Pressure Maps (`PCR`) & `SVBL`
1. **Boost Target (`PCR_pDesBas_MAP` — 4 Identical `20x20` Maps):**
   - **Addresses:** `0x0EB6B4`, `0x0EBA28`, `0x0EBD9C`, `0x0EC110` (Z-data at `addr + 0x54`)
   - **Unit:** Relative (gauge) boost pressure in `hPa` / `mbar` (`1 mbar`)
   - **Modification:** `750..1250 RPM`, `4750..5000 RPM`, and low load (`IQ <= 30.00 mm³/str`) kept 100% stock. `1500..4500 RPM` scaled progressively with load factor `[0.15..1.00]`; peak target `1150 mbar` → **`1350 mbar`** (`+0.20 bar`, `2350 mbar` absolute).
2. **Boost Limiter vs Atmospheric Pressure (`PCR_pDesMaxAP_MAP` — 2 Identical `18x16` Maps):**
   - **Addresses:** `0x0EC484` and `0x0EDEEA` (Z-data at `addr + 0x48`)
   - **Modification:** `1500..4500 RPM` sea-level columns (`904..1013 hPa`) set `+20 mbar` above new Boost Target (peak `1150 → 1370 mbar`; `4250 RPM`: `756 → 1000 mbar`, `4500 RPM`: `583 → 840 mbar`). Altitude columns (`673..897 hPa`) scaled proportionally to prevent turbo overspeed at high elevation.
3. **Single Value Boost Limiter (`SVBL`, `PCR_pDesMax_C`):**
   - **Address:** `0x0EC70C` (`1x1` uint16)
   - **Modification:** `1150` → **`1380 mbar`** (Hierarchy: `1350 < 1370 < 1380 mbar`).
4. **Positive Boost Deviation Threshold (`PCR_DevPos`, `P2263` Spool-Lag Margin):**
   - **Address:** `0x0EE762` (`12x12`, Z-data `0x0EE796`, verified at `FLS:0x80A574`)
   - **Modification:** The 27 active threshold cells at `1800, 2000, 2600 RPM` across `32..110 mm³/str` raised from **`200 mbar` (`0.20 bar`)** to **`300 mbar` (`0.30 bar`)** to prevent false `P2263` underboost triggers during sudden low/mid-RPM WOT spool-up. All `32767` cells, negative deviation (`0x0EE8B6`), and `P2263` DTC (`0x0C8E1A = 0x03`) remain 100% stock/active.

---

### 4.5 Rail Pressure (`Rail_pSetPoint` & Limiters & SVRL)
1. **7× `16x16` Rail Pressure Setpoint Maps:**
   - **Z Addresses:** `0x0F0A3C`, `0x0F0C3C`, `0x0F0E3C`, `0x0F103C`, `0x0F123C`, `0x0F143C`, `0x0F163C` (Shared axes: X=`0x0F0896` `[399..4500 RPM]`, Y=`0x0F08B8` `[0..9600 IQ]`)
   - **Unit:** `0.1 bar` (`16000` = `1600 bar`)
   - **Modification (Rev 3):** `399..1200 RPM` and `IQ <= 36.00 mm³/str` (idle/cruise) untouched. `1400..4500 RPM` and `40..96 mm³/str` increased by **`+15` to `+60 bar`** (`+150..+600`), capped at **`16500` (`1650 bar`)**, across **all 7 maps uniformly** without row-monotonicity forcing (fixing an earlier discrepancy where factory dip-cells in maps `#6` and `#7` caused `+155.5 bar` / `+123.5 bar` spikes).
2. **Rail Limiters & SVRLs:**
   - **`0x0F08DA` (`15x10` Rail Max vs Fuel Temperature, Z: `0x0F0910`, `FLS:0x81600C`):** Only normal-temperature `16000` cells (`40..65 °C`) raised to **`16600` (`1660 bar`)**; high fuel-temperature protection columns (`70..95 °C`: `15270..12220`) left stock.
   - **`0x0F1BCE` (`16x8` Rail Max, Z: `0x0F1C02`):** All 128 cells `16000` → **`16600` (`1660 bar`)**.
   - **SVRL #1 (`0x0F062E`) & SVRL #2 (`0x0F1BCA`):** `16000` → **`16600` (`1660 bar`)**.
   - **Rail High Limit (`0x0EF748`):** `16500` → **`16800` (`1680 bar`)**.
   - *(Hardware trip limits `0x0EF746 = 17200`, `0x0EFA0A = 17500`, `0x0EFA16 = 17500` preserved untouched.)*

---

### 4.6 EGR Delete (Full Closed `-100` Overrun-Safe + DTC Masking)
1. **6× Primary EGR Hysteresis Curves (`1x25`, verified at `FLS:0x80BD00..0x80C120`):**
   - `0x0C4A56` (Z: `0x0C4A8A`), `0x0C4ABC` (Z: `0x0C4AF0`), `0x0C4B22` (Z: `0x0C4B56`), `0x0C4B88` (Z: `0x0C4BBC`), `0x0C4BEE` (Z: `0x0C4C22`), `0x0C4C54` (Z: `0x0C4C88`) → all `6 × 25 = 150` Z values set to **`-100` (`0xFF9C`)**.
   - *Firmware Proof:* `FLS:0x80C0D4..0x80C11C` compares injected fuel (`IQ`) against these curves (`cmpw`). Setting `0` can touch the threshold during overrun (`IQ = 0`) or idle transitions, whereas **`-100`** guarantees `IQ >= 0 > -100` under all operating conditions, locking the EGR shutoff bit closed.
2. **2× Active Secondary EGR Hysteresis Curves (`1x25`):**
   - `0x0C578E` (Z: `0x0C57C2`) and `0x0C58C0` (Z: `0x0C58F4`) → all `2 × 25 = 50` Z values set to **`-100`** (`0xFF9C`, matching factory-disabled adjacent curves).
3. **EGR Base Duty Map (`0x0C37AA`, `16x16`, Z: `0x0C37EE`):**
   - All 256 cells (max `5240`) set to **`0`**.
4. **EGR OBD DTC Error-Class Bytes (`0x0C8D92..0x0C8E35`, 8 bytes) & Limp-Mode (FID) Check:**
   - Verified `0x0C90C2` DSM FID table via `MPC:0x0210C0` (`MPC:0x036000`): none of the 8 EGR DTC entries trigger torque-limiting limp-home **`FID 45`** (`0x0CA77A`) — only EGR/air monitoring FIDs (`6, 8, 17, 39, 40`). Setting `ErrorClass = 0x00` masks MIL and fault logging at `FLS:0x803C24` (`0x804458` 1-based DFC indexing verified).

| DTC Table Index | P-Code(s) | Error-Class Addr | Stock → Mod |
| :---: | :--- | :---: | :---: |
| `18` | `P0402` | `0x0C8DA4` | `0x07` → **`0x00`** |
| `19` | `P0401` | `0x0C8DA5` | `0x07` → **`0x00`** |
| `38` | `P2145`, `P2144`, `P2143` | `0x0C8DB8` | `0x06` → **`0x00`** |
| `39` | `P0490` | `0x0C8DB9` | `0x06` → **`0x00`** |
| `40` | `P0489` | `0x0C8DBA` | `0x06` → **`0x00`** |
| `41` | `P0403` | `0x0C8DBB` | `0x06` → **`0x00`** |
| `42` | `P0406`, `P0405` | `0x0C8DBC` | `0x06` → **`0x00`** |
| `46` | `P0404` | `0x0C8DC0` | `0x07` → **`0x00`** |

---

### 4.7 Fuel Temperature Torque Limiter (`0x0C7896`, `15x10` — Hot-Fuel Power Loss Fix)
- **Address:** Header `0x0C7896` (`15x10`) | X-Axis (RPM): `0x0C789A` (`0..4750`) | Y-Axis (Fuel Temp `0.1 K`, `3131..3681` = `40..95 °C`): `0x0C78B8` | **Z-Data:** `0x0C78CC` (`0.1 mm³/str` gross, `MPC:0x032818` verified)
- **Firmware Finding:** Factory calibration capped `3000–4250 RPM` fueling down to `81.9 → 47.6 mm³/str` inside normal warm-fuel temps (`65–80 °C`). Because `0x0F08DA` also reduces rail pressure at `70–80 °C` (`1527 → 1374 bar`), Rev 3 balances these 18 cells monotonically to preserve safe injection duration (`EOI`).
- **Modification (`65–80 °C` only; `<= 60 °C` (`32767`) and `>= 85 °C` (`85, 90, 95 °C` CP3 protection) 100% stock):**
  - `3000 RPM`: `70 °C`: `819 → 950`, `75 °C`: `814 → 910`, `80 °C`: `804 → 860`
  - `3200 RPM`: `65 °C`: `783 → 950`, `70 °C`: `779 → 920`, `75 °C`: `772 → 880`, `80 °C`: `767 → 825`
  - `3500 RPM`: `65 °C`: `749 → 915`, `70 °C`: `744 → 880`, `75 °C`: `738 → 840`, `80 °C`: `730 → 785`
  - `3750 RPM`: `65 °C`: `693 → 865`, `70 °C`: `691 → 830`, `75 °C`: `678 → 790`, `80 °C`: `662 → 725`
  - `4000 RPM`: `75 °C`: `629 → 735`, `80 °C`: `623 → 675`
  - `4250 RPM`: `80 °C`: `476 → 530`

---

### 4.8 Main Start of Injection (`Main SOI` — 14× `20x20` Maps)
- **Z-Data Addresses (`0x0CF5C4` module, 14 Maps):** `0x0D0A56`, `0x0D0D76`, `0x0D1296`, `0x0D15B6`, `0x0D1AD6`, `0x0D1DF6`, `0x0D2316`, `0x0D2636`, `0x0D2B56`, `0x0D2E76`, `0x0D3396`, `0x0D36B6`, `0x0D3BD6`, `0x0D3EF6`
- **Shared Axes & Unit:** X (20 RPM): `0x0D05F6` (`500..5400`) | Y (20 IQ): `0x0D0620` (`0..13000`) | Factor: `0.0234375 °BTDC/unit` (`+43 ≈ +1.0°`, `+64 ≈ +1.5°`, `+85 ≈ +2.0°`). Upper SOI limiter `0x0D06E0` is `40.01°` everywhere (no clipping).
- **Rev 3 Rationale & Modification:** Factory SOI maps are flat past `75 mm³/str` (`64 mm³/str` at `3500+ RPM`). To prevent late End-of-Injection (`EOI > 18° ATDC`) and elevated EGT under Stage 1+ fueling, progressive timing advance (`+0.7°..+2.0°`, capped at `20.0° BTDC` / `853`) was added strictly in above-stock high-load columns (`75..130 mm³/str`, `1800..4000 RPM`):
  - `1800 RPM`: `90 mm³`: `+0.7°` (`+30`), `100..130 mm³`: `+1.0°` (`+43`)
  - `2000 RPM`: `90 mm³`: `+1.1°` (`+45`), `100..130 mm³`: `+1.5°` (`+64`)
  - `2200 RPM`: `90 mm³`: `+1.2°` (`+53`), `100..130 mm³`: `+1.8°` (`+75`)
  - `2500..3500 RPM`: `90 mm³`: `+1.4°` (`+60`), `100..130 mm³`: `+2.0°` (`+85`)
  - `4000 RPM`: `75 mm³`: `+1.0°` (`+43`), `90..130 mm³`: `+2.0°` (`+85`)
  - Idle, low/mid load (`<= 64 mm³`, `<= 75 mm³` except `4000 RPM`), and `4500+ RPM` remain 100% factory stock.

---

## 5. RPM Comparison & Physics / EOI Audit Table (Rev 4)

| RPM (`orig → mod`) | Main IQ Limiter (`0x0CA69A`, `0.01 mm³`) | Gross IQ Limiter (`0x0CA7E0`, `0.1 mm³`) | Boost Target Max (`mbar`) | Boost Lim Sea (`mbar`) | Rail Max (`0.1 bar`) | SOI (`°BTDC`) | EOI (`°ATDC`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1000 → 1000 RPM` | `5880 → 5880` | `638 → 638` | `250 → 250` | `250 → 250` | `10200 → 10200` | `4.0° → 4.0°` | `+4.1° → +3.9°` |
| `1500 → 1500 RPM` | `8020 → 8800` | `852 → 930` | `857 → 960` | `857 → 980` | `11900 → 12500` | `3.6° → 3.6°` | `+11.8° → +12.0°` |
| `2000 → 2000 RPM` | `8130 → 9650` | `863 → 1015` | `1057 → 1240` | `1057 → 1260` | `13000 → 13600` | `5.6° → 6.9°` | `+14.2° → +15.9°` |
| `2500 → 2500 RPM` | `8250 → 9750` | `875 → 1025` | `1087 → 1290` | `1087 → 1310` | `14000 → 14600` | `9.1° → 10.9°` | `+14.8° → +16.6°` |
| `3000 → 3000 RPM` | `8270 → 9750` | `877 → 1025` | `1148 → 1350` | `1148 → 1370` | `15000 → 15600` | `13.3° → 15.1°` | `+14.4° → +16.6°` |
| `3500 → 3500 RPM` | `7660 → 9150` | `816 → 965` | `1149 → 1350` | `1149 → 1370` | `16000 → 16500` | `16.2° → 17.7°` | `+12.6° → +15.8°` |
| `4000 → 4000 RPM` | `6390 → 8000` | `689 → 850` | `966 → 1150` | `962 → 1170` | `16000 → 16500` | `17.5° → 18.8°` | `+9.6° → +14.8°` |
| `4500 → 4500 RPM` | `3850 → 5200` | `435 → 570` | `667 → 820` (`52 mm³`: `760`) | `583 → 840` | `16000 → 16500` | `19.0° → 19.7°` | `-2.2° → +2.7°` |
| `4700 → >4500 (SVRL)` | `2610 → 5200 (shelf)` / **Cut: `0 mm³`** | `311 → 570 (shelf)` / **Cut: `0 µs`** | `464 → 464` | `371 → 371` | `16000 → 16500` *(charged)* | `—` | `—` |

---

## 6. Factory Protection & Reference Maps Preserved Stock

- **Injection Duration (`0x0E70B6`, `16x28`):** Factory calibrated up to `140 mm³/str` and `1800 bar` — preserved untouched (zero extrapolation).
- **VGT Base Duty (`PCR_rCtlBas_MAP`, `0x0E9744..0x0EA00E`, `16x21`):** Preserved stock to prevent overboost spikes under closed-loop PID.
- **Coolant Overheat Protection (`> 103 °C`, `0x0CA97A`, `16x16`):** Stock.
- **Cold-Engine Warm-Up Curve (`< 70 °C`, `0x0CA648`, `1x20`, `750..4900 RPM`):** **100% factory stock** (`0x0CA5E0 = 4500` handles cold over-rev protection cleanly).
- **High Fuel-Temperature Protection (`>= 85 °C`, `0x0C7896` & `70..95 °C` Rail derating `0x0F08DA`):** Stock.
- **Limp-Mode Limiter (`0x0CA77A`, `1x25`):** Stock.
- **Rail Hardware Trip Ceilings (`0x0EF746 = 1720 bar`, `0x0EFA0A/16 = 1750 bar`):** Stock.

---

## 7. PowerPC Firmware Zero-Defect Audit Summary

| Subsystem | Address / Code Evidence | Audit Result |
| :--- | :--- | :--- |
| **SVRL Hardcut (`EngPrt_nOvrSpd_C`)** | `0x0CA5E0 = 4500`, `MPC:0x03D888..0x03D8B0`, `FLS:0x8190E8..0x819114`, `0x0C73C4 = 0x03`, `MPC:0x04704C` | Bypasses `DrvFlt` (`0x0C6AE6`) and `CoEng` (`0x0C7492`) overrun damping to cut IQ to `0 mm³` / `0 µs` in one cycle while keeping rail charged and logging **0 DTCs**. |
| **MAP Sensor (`BPSCD` / `P0108`)** | `0x0C7164`, `0x0C71F4 = 2300`, `MPC:0x02E574..0x02E7EC` | `2300` is the sensor-fault substitute value, not a fault limit; linearization reaches `3000 mbar` abs (`1350 mbar` gauge ≈ `2350 mbar` abs is safe). |
| **Torque Monitoring (`OvRMon` / `P0606`)** | `0x0C0C7C` (`8192`), `MPC:0x0286B0..0x028740`, `0x0C1386` | Monitoring ceiling is `8192` (`100%`); `+8%` Driver's Wish does not trigger level-2 `P0606`/`P0607`. |
| **Gear & Stationary Limiters (`Gbx`)** | `0x0CD544`, `FLS:0x81A7BC..0x81A930`, `0x0CA5E0` | Gear curves (`1x15`) are fixed at `10000` (`100.00 mm³`); `0x0CA5E0 = 4500 RPM` SVRL executes identically in neutral and all gears without damping. |
| **Rail High-Pressure Trip (`P0088`)** | `0x0EF748=16800`, `0x0EF746=17200`, `0x0EFA0A/16=17500` | Target `1650 bar < SVRL 1660 bar < release 1680 bar < trip 1720/1750 bar`. |
| **Duration & SOI Timing** | `0x0E70B6` (`140 mm³` / `1800 bar`), `0x0D0A56..` (`+0.7..2.0°`) | No duration extrapolation; `EOI <= +16.6° ATDC` across all full-load RPMs. |
| **DPF Absence (`PFlt`)** | `0x000058..0x000464`, `0x0C8734..0x0C8C4C` | `PFlt` module and DPF DTCs do not exist in this build. |

---

## 8. Bosch EDC16C7-7.30 Checksum Verification & KTAG BDM Flashing

1. **Firmware Checksum Proof (`backup.MPC` Disassembly):**
   - **Bootloader `BlockCheck` (`MPC:0x0046B0` → `0x004430` `Sum32`):** Verifies Block 0 (`0x000000..0x03FFFF`), Block 1 (`0x040000..0x0BFFFF`), and Block 2 (`0x0C0000..0x0FDFFF`) as `0xFADECAFE + Sum32 == 0xCAFEAFFE`. In `_CHK.FLS`, the 32-bit Big-Endian checksum word at `0x0FDFFC..0x0FDFFF` was updated `0xEBC2078C → 0x28647D8F`, passing all 3 blocks plus block chain links (`0x0FDF74 = 0x945432B1`, `0x0FDF78 = 0x676FF2A5`).
   - **Runtime `MoCROM` Check (`MPC:0x026780..0x02679C`):** Sums `0x0C0BFC..0x0C0F13` (`0xCAFEAFFE`); our calibration starts at `0x0C10B2`, leaving `MoCROM` 100% factory stock.
   - **1024-bit RSA Signature (`0x0FDF7C..0x0FDFFB`):** Disassembly of `MPC:0x0078E4` / `0x003AFC` proves RSA verification runs **only during OBD KWP2000 flashing (`0x0038F8`)**, never during normal boot/operation. Therefore **`_CHK.FLS` MUST be flashed via KTAG BDM (never OBD).**
2. **BDM Procedure:**
   - Keep a secure backup of `backup`, `backup.MPC`, `backup.EPR`, and `backup.FLS`.
   - Write **External Flash (`ExtFlash` / `.FLS`) only**; never touch `MPC` or `EPR`.
   - Use `Ranger_2.5TDCi_1037500027_Stg1Plus_Popcorn4500_EGRoff_CHK.FLS`.

---
*Copyright (C) 2026 [Kaan Yıldırım (Ayem Kaan Yildirim)](https://kaanyildirim.com/) · [GitHub](https://github.com/AyemKaan/Ford-Ranger-2.5-TDCi-WLC-EDC16C7-7) · Licensed under GNU GPL-3.0 (Section 7(b) mandatory attribution — see `NOTICE`).*
