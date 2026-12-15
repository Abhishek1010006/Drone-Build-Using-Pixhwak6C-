# 04 — 450mm Quadcopter: Weight, Thrust & Payload Analysis

[← Previous: 03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md) | [Table of Contents](./README.md) | **Guide 4 of 4 — Engineering Analysis**

User-friendly engineering weight budget, **3S vs. 4S battery & 9-inch / 10-inch propeller master comparison**, thrust-to-weight ratio (TWR), payload capacity, ESC current margin, and flight-time estimation for the **F450 Quad-X** powered by **4 × EMAX MT2213 935KV** motors and **4 × Readytosky 40A ESCs**.

| Build Parameter | Specification |
| :--- | :--- |
| **Frame** | F450 Quad-X (`450` mm diagonal wheelbase) |
| **Flight Controller** | Holybro Pixhawk 6C (`ArduCopter V4.7.3`) |
| **Motors (×4)** | EMAX MT2213 935KV Brushless Outrunner (`53` g each, `18` A max continuous) |
| **ESCs (×4)** | Readytosky 40A Brushless ESC (`MOT_PWM_TYPE = 0`) |
| **Baseline Battery** | Lemon 3S 5000mAh LiPo (`11.1` V nominal, `12.6` V full) |
| **Baseline Propellers** | `10 × 4.5` (`1045` — manufacturer-validated 3S setup) |
| **Avionics** | External GPS/Compass (`GPS1`), 433 MHz Telemetry (`TELEM1`), FlySky FS-iA6B (`PPM/SBUS RC`) |

---

## Table of Contents

1. [Master Comparison Table: 3S vs. 4S Batteries & 9" / 10" Propellers](#1-master-comparison-table-3s-vs-4s-batteries--9--10-propellers)
2. [All Battery Options Comparison (`3S` & `4S` Capacities)](#2-all-battery-options-comparison-3s--4s-capacities)
3. [Project Overview & Hardware Specifications](#3-project-overview--hardware-specifications)
4. [Individual Component Weight Analysis & AUW](#4-individual-component-weight-analysis--auw)
5. [Motor Specifications (`EMAX MT2213 935KV`)](#5-motor-specifications-emax-mt2213-935kv)
6. [Propeller Size Breakdown (`8045` / `9045` / `1045` / `1145`)](#6-propeller-size-breakdown-8045--9045--1045--1145)
7. [Thrust-to-Weight Ratio (TWR) & Payload Formulas](#7-thrust-to-weight-ratio-twr--payload-formulas)
8. [ESC Electrical Margin Analysis](#8-esc-electrical-margin-analysis)
9. [Flight-Time Estimation](#9-flight-time-estimation)
10. [Final Engineering Assessment & Pre-Payload Checklist](#10-final-engineering-assessment--pre-payload-checklist)

---

## 1. Master Comparison Table: 3S vs. 4S Batteries & 9" / 10" Propellers

This master table compares the **exact same quadcopter (`4 × EMAX MT2213 935KV` + `4 × Readytosky 40A ESC`, dry weight `~845` g without battery)** across **3S (`11.1` V)** and **4S (`14.8` V)** batteries paired with **9-inch (`9045`)** and **10-inch (`1045`)** propellers (plus the manufacturer-recommended `8045` on 4S for safe high-voltage reference).

> **How Payload Is Calculated:** Using the safe **`2:1` Thrust-to-Weight Ratio (TWR)** rule (drone hovers smoothly at ~50% throttle with reserve for wind and maneuvers):
> $$\text{Extra Weight It Can Carry (Payload)} = \left(\frac{\text{Total 4-Motor Thrust}}{2}\right) - \text{Drone AUW (with Battery)}$$

| Battery Pack | Prop Size | Thrust / Motor (Est. / Spec) | Total Thrust (4 Motors) | Drone AUW (w/ Battery) | Max AUW at `2:1` TWR | **Extra Weight It Can Carry (`2:1` TWR)** | Motor Current & Safety Status | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **3S `5000mAh`** (`11.1` V, ~354 g) | **9" (`9045`)** | ~`550–600` g *(est.)* | ~`2200–2400` g | ~`1199` g | ~`1100–1200` g | **`0–1` g** *(Minimal reserve)* | ~`8.5` A/motor — Very cool & safe | Agile unloaded flight only; switch to `1045` for payload |
| **3S `5000mAh`** (`11.1` V, ~354 g) | **10" (`1045`)** | **`640–720` g** *(spec max `860` g)* | **`2560–2880` g** *(`3440` g peak)* | ~`1199` g | **`1280–1440` g** *(`1720` g peak)* | **`~80–240` g** *(`521` g peak ceiling)* | ~`9.5–10.5` A/motor — Optimal | **Recommended Starting Setup** (safe & datasheet-backed) |
| **4S `4000mAh`** (`14.8` V, ~380 g) | **8" (`8045`)** | **`720–860` g** *(4S spec)* | **`2880–3440` g** | ~`1225` g | **`1440–1720` g** | **`~215–495` g** | ~`10.7–12` A/motor — Safe | **Best Safe 4S Setup** (official 4S datasheet pairing) |
| **4S `5000mAh`** (`14.8` V, ~470 g) | **8" (`8045`)** | **`720–860` g** *(4S spec)* | **`2880–3440` g** | ~`1315` g | **`1440–1720` g** | **`~125–405` g** | ~`10.7–12` A/motor — Safe | Longer 4S endurance, slightly less payload than 4S `4000mAh` |
| **4S `4000mAh`** (`14.8` V, ~380 g) | **9" (`9045`)** | ~`800–900` g *(est.)* | ~`3200–3600` g | ~`1225` g | ~`1600–1800` g | **`~375–575` g** | ~`14–16` A/motor — **Warm (Near `18` A limit)** | **Highest Safe-ish Payload**; requires bench amp & motor-temp check |
| **4S `5000mAh`** (`14.8` V, ~470 g) | **9" (`9045`)** | ~`800–900` g *(est.)* | ~`3200–3600` g | ~`1315` g | ~`1600–1800` g | **`~285–485` g** | ~`14–16` A/motor — **Warm (Near `18` A limit)** | Good 4S heavy-lift endurance; verify amps & heat first |
| **4S (`14.8` V)** | **10" (`1045`)** | ~`950–1100` g *(over-driven)* | ~`3800–4400` g | ~`1225–1315` g | — | **UNSAFE (Do Not Fly)** | **`> 18–22` A/motor — Exceeds `230` W limit** | **NOT RECOMMENDED:** Overheats & burns EMAX MT2213 windings |

### Key Takeaways from the Master Table
- **More Weight with 3S:** Use **`10 × 4.5` (`1045`)** propellers (`~80–240` g realistic payload, up to `~521` g theoretical ceiling at `2:1` TWR). `9045` on `3S` sacrifices too much thrust for payload carrying.
- **More Weight with 4S:** Switching from `3S` to `4S` increases RPM by **+33%** (`14.8` V vs `11.1` V), unlocking **`~215–575` g** of extra payload depending on battery weight and prop (`8045` safe datasheet baseline, or `9045` after verifying current stays `< 18` A per motor).
- **Never Pair `4S + 1045` on 935KV:** Even though a 10" prop on 4S looks tempting on paper, `935 KV × 14.8 V` with a `1045` blade over-amps the `18` A / `230` W MT2213 stator and risks mid-air motor failure.

---

## 2. All Battery Options Comparison (`3S` & `4S` Capacities)

Because heavier high-capacity batteries eat into payload capacity, choosing the right mAh size matters just as much as `3S` vs `4S`:

| Battery Type | Voltage (Nominal / Full) | Stored Energy | Typical Pack Weight | Drone AUW (Dry `845` g + Batt) | Best Prop Pairing | Ideal Mission Role |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **3S `2200mAh`** | `11.1` V / `12.6` V | `24.4` Wh | ~`185` g | ~`1030` g | `1045` | Short-range testing & light payload (~`250–410` g extra at `2:1`) |
| **3S `3300mAh`** | `11.1` V / `12.6` V | `36.6` Wh | ~`265` g | ~`1110` g | `1045` | Balanced 3S flight time + moderate payload (~`170–330` g extra) |
| **3S `5000mAh` (Current)** | **`11.1` V / `12.6` V** | **`55.5` Wh** | ~**`354` g** | ~**`1199` g** | **`1045`** | **Maximum 3S endurance** (~`16–20` min unloaded; `~80–240` g payload) |
| **4S `3300mAh`** | `14.8` V / `16.8` V | `48.8` Wh | ~`330` g | ~`1175` g | `8045` / `9045`* | High-thrust 4S payload lifting (~`265–625` g extra depending on prop) |
| **4S `4000mAh`** | `14.8` V / `16.8` V | `59.2` Wh | ~`380` g | ~`1225` g | `8045` / `9045`* | **Best 4S payload-to-endurance balance** |
| **4S `5000mAh`** | `14.8` V / `16.8` V | `74.0` Wh | ~`470` g | ~`1315` g | `8045` / `9045`* | Maximum 4S flight time for heavy autonomous mapping missions |

*\*Verify current `< 18` A per motor and winding temperature before flying `4S + 9045`.*

---

## 3. Project Overview & Hardware Specifications

This analysis evaluates the lifting capability, propulsion efficiency, payload margin, and expected flight time of our 450 mm quadcopter before outdoor hover and payload trials.

![Frame Component Layout and CG Positioning](./images/hardware/hw_10_frame_positioning_diagram.png)
*Image Ref:* `./images/hardware/hw_10_frame_positioning_diagram.png` (F450 Quad-X avionics & center-of-gravity mounting layout)

| Subsystem | Model / Specification | Qty | Integration Guide |
| :--- | :--- | :---: | :--- |
| **Frame** | F450 Quad-X Frame (450 mm) | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#step-10-gps-compass--telemetry-positioning-on-the-frame) |
| **Brushless Motors** | EMAX MT2213 935KV | 4 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-34-emax-mt2213-935kv-motors-readytosky-40a-escs--pwm-breakout--io-pwm-out-main-14) |
| **ESCs** | Readytosky 40A Brushless ESC | 4 | [03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md#step-2-semi-automatic-esc-calibration-usb-or-wireless-telemetry) |
| **Flight Controller** | Holybro Pixhawk 6C | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#pixhawk-6c-port-overview--official-wiring-reference) |
| **Battery** | Lemon 3S 5000mAh LiPo | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-12-f450-pdb-soldering--power-module-pm02--power1) |
| **Power Module** | Holybro PM02 Power Module + F450 PDB | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-12-f450-pdb-soldering--power-module-pm02--power1) |
| **RC Receiver** | FlySky FS-iA6B (`PPM/CH1`) | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-56-flysky-fs-i6-binding--fs-ia6b-connection--ppmsbus-rc) |
| **Telemetry Radio** | SiK 433 MHz Air Module | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#step-7-air-telemetry-radio--telem1) |
| **GPS & Compass** | External GNSS + Compass Puck + Mast | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-89-external-gps--compass-module--gps1) |
| **Propellers** | `10 × 4.5` (`1045` CW/CCW pairs) | 4 | [03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md#step-3-bench-motor-test--quad-x-spin-direction-check) |

---

## 4. Individual Component Weight Analysis & AUW

| # | Component | Qty | Unit Weight | Total Weight | Data Basis |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | F450 Frame (with integrated PDB plate) | 1 | *To be measured* (~`280` g typical) | *To be measured* | Scale check required |
| 2 | EMAX MT2213 935KV Motors | 4 | `53` g | **`212` g** | Manufacturer spec |
| 3 | Readytosky 40A ESCs | 4 | ~`28` g | **`112` g** | Provisional estimate |
| 4 | Holybro Pixhawk 6C | 1 | ~`59` g | **`59` g** | Manufacturer approx. |
| 5 | External GPS & Compass Module | 1 | ~`25` g | **`25` g** | Provisional estimate |
| 6 | Holybro PM02 Power Module | 1 | ~`20` g | **`20` g** | Provisional estimate |
| 7 | GPS Mast / Stand | 1 | ~`20` g | **`20` g** | Provisional estimate |
| 8 | FlySky FS-iA6B RC Receiver | 1 | ~`15` g | **`15` g** | Manufacturer spec (`14.9` g) |
| 9 | 433 MHz Air Telemetry Radio | 1 | ~`20` g | **`20` g** | Provisional estimate |
| 10 | `10 × 4.5` Propellers | 4 | ~`13` g | **`52` g** | Provisional estimate |
| 11 | Wiring, Zip Ties & Connectors | 1 set | ~`30` g | **`30` g** | Provisional estimate |
| — | **Dry Avionics + Propulsion (No Frame, No Battery)** | — | — | **`565` g** | Sum of rows 2–11 |
| 12 | Lemon 3S 5000mAh LiPo Battery | 1 | ~`354` g | **`354` g** | Provisional estimate |
| — | **Subtotal (Excluding Frame)** | — | — | **`919` g** | `565 g + 354 g` |

$$\text{Dry Weight (with typical 280 g F450 Frame, no battery)} = 565\text{ g} + 280\text{ g} = 845\text{ g}$$

$$\text{Illustrative AUW (with Lemon 3S 5000mAh)} = 919\text{ g} + 280\text{ g} = \mathbf{1199\text{ g}\;(1.199\text{ kg})}$$

> **Important:** Replace all provisional estimates with measured digital-scale weights before finalizing your flight payload.

| Power Module & Frame Installation | ESC, PWM & Avionics Integration |
| :---: | :---: |
| ![Real Hardware Power Module Connection](./images/hardware/hw_01_02_power_module_real.png) | ![Real Hardware ESC to I/O PWM OUT Main 1-4](./images/hardware/hw_03_04_esc_main_pwm_real.png) |
| *Image Ref:* `./images/hardware/hw_01_02_power_module_real.png` (Actual PM02 & Pixhawk 6C mounting) | *Image Ref:* `./images/hardware/hw_03_04_esc_main_pwm_real.png` (Actual Readytosky 40A ESC & PWM wiring) |

---

## 5. Motor Specifications (`EMAX MT2213 935KV`)

| Parameter | Specification |
| :--- | :--- |
| **Manufacturer / Model** | EMAX / MT2213 (`12N14P`) |
| **KV Rating** | `935` KV (RPM/V) |
| **Dimensions (Dia × Length)** | `27.9` mm × `39.7` mm |
| **Weight** | `53` g (per motor) |
| **Recommended ESC** | `18` A minimum (`18` A max continuous motor rating, `~230` W max) |
| **Maximum Specified Thrust** | `860` g (datasheet peak figure) |
| **Supported Battery** | `3S` (`11.1` V) / `4S` (`14.8` V) |
| **Recommended 3S / 4S Propellers** | `1045` on `3S` / `8045` on `4S` |

### Unloaded RPM vs. Battery Voltage

$$\text{RPM}_{\text{no-load}} = \text{KV} \times V_{\text{nominal}}$$

- **3S LiPo (`11.1` V nominal):** `935 × 11.1` = **`10,378.5` RPM** (`11,781` RPM at `12.6` V full charge)
- **4S LiPo (`14.8` V nominal):** `935 × 14.8` = **`13,838` RPM** (`15,708` RPM at `16.8` V full charge)

![Official ArduPilot Quad-X Motor Order Diagram](./images/calibration/cal_10_quad_x_motor_order.svg)
*Image Ref:* `./images/calibration/cal_10_quad_x_motor_order.svg` — [ArduPilot Connect ESCs and Motors](https://ardupilot.org/copter/docs/connect-escs-and-motors.html)

---

## 6. Propeller Size Breakdown (`8045` / `9045` / `1045` / `1145`)

| Propeller | Diameter × Pitch | Best Voltage | Engineering Notes |
| :--- | :---: | :---: | :--- |
| **`8045`** | `8" × 4.5"` | **4S (`14.8` V)** | Official datasheet 4S pairing (`~720–860` g at `~10.7` A). Too small for heavy lift on `3S` (`~470` g max). |
| **`9045`** | `9" × 4.5"` | `3S` or `4S`*(caution)* | Lower inertia & crisp response. Safe on `3S` (`~550–600` g est.); strong lift on `4S` (`~800–900` g est.) but requires amp/heat verification. |
| **`1045`** | `10" × 4.5"` | **3S (`11.1` V)** | **Recommended baseline for Lemon 3S 5000mAh** (`~640–720` g continuous, `860` g peak). **Do NOT use on `4S`!** |
| **`1145`** | `11" × 4.5"` | Neither *(Untested)* | Excess torque & current draw; high risk of motor overheating. Do not fly without bench thrust/temp testing. |

![Official CW and CCW Propeller Direction](./images/calibration/cal_10_prop_spin_direction.png)
*Image Ref:* `./images/calibration/cal_10_prop_spin_direction.png` — [ArduPilot Propeller Orientation Guide](https://ardupilot.org/copter/docs/connect-escs-and-motors.html)

---

## 7. Thrust-to-Weight Ratio (TWR) & Payload Formulas

$$\text{TWR} = \frac{\text{Total 4-Motor Thrust}}{\text{All-Up Weight (AUW)}}$$

$$\text{Payload Capacity} = \left(\frac{\text{Verified Total Thrust}}{\text{Required TWR}}\right) - \text{Measured AUW}$$

| TWR | Flight Capability |
| :---: | :--- |
| **`< 1.0 : 1`** | Cannot lift off or sustain hover |
| **`1.0 : 1`** | Theoretical static hover limit (zero climb or attitude margin) |
| **`1.5 : 1`** | Sluggish hover; poor wind resistance and recovery |
| **`2.0 : 1`** | **Standard design target** (hovers cleanly near ~50% throttle) |
| **`2.5 : 1`** | Good thrust reserve for agile flight & payload trials |
| **`≥ 3.0 : 1`** | High thrust reserve for heavy auxiliary payloads or windy operations |

---

## 8. ESC Electrical Margin Analysis

| Parameter | Specification |
| :--- | :---: |
| **Installed ESCs** | `4 × Readytosky 40A` |
| **Continuous Rating per ESC** | `40` A (`160` A combined) |
| **EMAX MT2213 Recommended ESC** | `18` A |
| **Pixhawk 6C Output Protocol** | `MOT_PWM_TYPE = 0` (`1000–2000` µs PWM on `I/O PWM OUT 1–4`) |

The `40` A ESCs provide over **2×** headroom above the motor's `18` A rating, meaning the **motor winding thermal limit** (not the ESC) is always the limiting factor on `4S` or large propellers.

---

## 9. Flight-Time Estimation

Assuming an `80%` usable LiPo discharge limit (reserving `20%` to prevent voltage sag and cell damage):

$$\text{Usable Capacity (Ah)} = \text{Rated Capacity (Ah)} \times 0.80$$

$$\text{Flight Time (minutes)} = \left(\frac{\text{Usable Capacity (Ah)}}{\text{Average Total Hover Current (A)}}\right) \times 60$$

| Average Total Hover Current | **3S `5000mAh`** (`4.0` Ah usable) | **4S `4000mAh`** (`3.2` Ah usable) | **4S `5000mAh`** (`4.0` Ah usable) |
| :---: | :---: | :---: | :---: |
| **`12` A** | `20.0` min | `16.0` min | `20.0` min |
| **`15` A** *(~1.2 kg typical hover)* | **`16.0` min** | `12.8` min | `16.0` min |
| **`20` A** *(w/ payload)* | `12.0` min | `9.6` min | `12.0` min |
| **`25` A** *(heavy payload)* | `9.6` min | `7.7` min | `9.6` min |

*(Note: Because `4S` delivers higher voltage (`14.8` V vs `11.1` V), hover power `P = V × I` requires roughly **25% fewer amps** for the same lift wattage, making `4S 5000mAh` endure longer than `3S 5000mAh` at equal AUW.)*

---

## 10. Final Engineering Assessment & Pre-Payload Checklist

### Summary Recommendation
- **For initial build & maiden flight:** Start with **`Lemon 3S 5000mAh` + `10 × 4.5` (`1045`)** propellers (`0` g initial payload).
- **To carry more payload later:** Upgrade to a **`4S 4000mAh` / `4S 5000mAh`** battery with **`8 × 4.5` (`8045`)** (safe factory spec) or **`9 × 4.5` (`9045`)** (verify `< 18` A/motor and motor temperature on the bench first). Never run `1045` on `4S`.

### Pre-Payload Validation Checklist
1. Weigh the completed quadcopter (with battery) on a digital scale to replace provisional weights with **Measured AUW**.
2. Complete ESC calibration (`ESC_CALIBRATION`) and props-off **Motor Test** (`A–D`) per [03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md).
3. Verify propeller pitch and CW/CCW orientation before mounting.
4. Calibrate `BATT_MONITOR` voltage divider and current-per-volt in Mission Planner.
5. Perform an **unloaded hover test** in `Stabilize` and `AltHold` and log average hover current (`BAT.Curr`).
6. Check motor and ESC temperatures immediately after a 2-minute hover.
7. Add payload gradually in **`100` g increments** while keeping hover throttle near or below `~55–60%`.

---

[← Previous: 03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md) | [Table of Contents](./README.md)
