# 04 — 450mm Quadcopter: Weight, Thrust & Payload Analysis

[← Previous: 03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md) | [Table of Contents](./README.md) | **Guide 4 of 4 — Engineering Analysis**

Engineering weight budget, propulsion matching, thrust-to-weight ratio (TWR), payload capacity, ESC current margin, and flight-time estimation for the **F450 Quad-X** platform built in Guides `01`–`03`.

| Build Parameter | Specification |
| :--- | :--- |
| **Frame** | F450 Quad-X (450 mm diagonal wheelbase) |
| **Flight Controller** | Holybro Pixhawk 6C (ArduCopter V4.7.3) |
| **Motors (×4)** | EMAX MT2213 935KV Brushless Outrunner |
| **ESCs (×4)** | Readytosky 40A Brushless ESC (`MOT_PWM_TYPE = 0`) |
| **Battery** | Lemon 3S 5000mAh LiPo (`11.1` V nominal, `12.6` V full) |
| **Propellers** | `10 × 4.5` (`1045` — initial 3S configuration) |
| **Avionics** | External GPS/Compass (`GPS1`), 433 MHz Telemetry (`TELEM1`), FlySky FS-iA6B (`PPM/SBUS RC`) |

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Hardware Specifications](#2-hardware-specifications)
3. [Individual Component Weight Analysis & AUW](#3-individual-component-weight-analysis--auw)
4. [Motor Specifications (EMAX MT2213 935KV)](#4-motor-specifications-emax-mt2213-935kv)
5. [Propulsion Configuration (3S vs. 4S)](#5-propulsion-configuration-3s-vs-4s)
6. [Total Theoretical Thrust Calculation](#6-total-theoretical-thrust-calculation)
7. [Propeller Size Comparison (`9045` / `1045` / `1145`)](#7-propeller-size-comparison-9045--1045--1145)
8. [Battery Energy Analysis](#8-battery-energy-analysis)
9. [Thrust-to-Weight Ratio (TWR)](#9-thrust-to-weight-ratio-twr)
10. [Payload Capacity Calculation](#10-payload-capacity-calculation)
11. [ESC Electrical Margin Analysis](#11-esc-electrical-margin-analysis)
12. [Flight-Time Estimation](#12-flight-time-estimation)
13. [Final Engineering Assessment & Bench Checklist](#13-final-engineering-assessment--bench-checklist)

---

## 1. Project Overview

This analysis evaluates the lifting capability, propulsion efficiency, payload capacity, and expected flight endurance of our 450 mm quadcopter across battery and propeller options before outdoor hover and payload trials.

Specifically, it examines:
- Total hardware weight and **All-Up Weight (AUW)**
- **EMAX MT2213 935KV** thrust, RPM, and electrical loading
- **9-inch (`9045`)**, **10-inch (`1045`)**, and **11-inch (`1145`)** propeller trade-offs
- **3S (`11.1` V)** vs. **4S (`14.8` V)** battery configurations
- **Thrust-to-Weight Ratio (TWR)** and **usable payload capacity**
- **Readytosky 40A ESC** compatibility and thermal safety
- **Flight-time estimation** methodology

![Frame Component Layout and CG Positioning](./images/hardware/hw_10_frame_positioning_diagram.png)
*Image Ref:* `./images/hardware/hw_10_frame_positioning_diagram.png` (F450 Quad-X avionics & center-of-gravity mounting layout)

---

## 2. Hardware Specifications

| Subsystem | Model / Specification | Qty | Integration Guide |
| :--- | :--- | :---: | :--- |
| **Frame** | F450 Quad-X Frame (450 mm) | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#step-10-gps-compass--telemetry-positioning-on-the-frame) |
| **Brushless Motors** | EMAX MT2213 935KV | 4 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-34-emax-mt2213-935kv-motors--readytosky-40a-escs--io-pwm-out-main-14) |
| **ESCs** | Readytosky 40A Brushless ESC | 4 | [03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md#step-2-semi-automatic-esc-calibration-usb-or-wireless-telemetry) |
| **Flight Controller** | Holybro Pixhawk 6C | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#pixhawk-6c-port-overview--official-wiring-reference) |
| **Battery** | Lemon 3S 5000mAh LiPo | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-12-power-module-pm02--pdb--power1) |
| **Power Module** | Holybro PM02 Power Module + PDB | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-12-power-module-pm02--pdb--power1) |
| **RC Receiver** | FlySky FS-iA6B (PPM on `CH1`) | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-56-flysky-fs-ia6b-receiver--pixhawk-6c-ppmsbus-rc-port) |
| **Telemetry Radio** | SiK 433 MHz Air Module | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#step-7-air-telemetry-radio--telem1) |
| **GPS & Compass** | External GNSS + Compass Puck + Mast | 1 | [01 — Hardware Connections](./01_Hardware_Connections.md#steps-89-external-gps--compass-module--gps1) |
| **Propellers** | `10 × 4.5` (`1045` CW/CCW pairs) | 4 | [03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md#step-3-bench-motor-test--quad-x-spin-direction-check) |

---

## 3. Individual Component Weight Analysis & AUW

Every gram of airframe and avionics directly reduces available payload margin. The table below distinguishes **manufacturer specifications** from **provisional estimates** that must be confirmed on a digital scale.

| # | Component | Qty | Unit Weight | Total Weight | Data Basis |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | F450 Frame (with bottom PDB plate) | 1 | *To be measured* (~280 g typical) | *To be measured* | Scale check required |
| 2 | EMAX MT2213 935KV Motors | 4 | 53 g | **212 g** | Manufacturer spec |
| 3 | Readytosky 40A ESCs | 4 | ~28 g | **112 g** | Provisional estimate |
| 4 | Lemon 3S 5000mAh LiPo | 1 | ~354 g | **354 g** | Provisional estimate |
| 5 | Holybro Pixhawk 6C | 1 | ~59 g | **59 g** | Manufacturer approx. |
| 6 | External GPS & Compass Module | 1 | ~25 g | **25 g** | Provisional estimate |
| 7 | Holybro PM02 Power Module | 1 | ~20 g | **20 g** | Provisional estimate |
| 8 | GPS Mast / Stand | 1 | ~20 g | **20 g** | Provisional estimate |
| 9 | FlySky FS-iA6B RC Receiver | 1 | ~15 g | **15 g** | Manufacturer spec (`14.9` g) |
| 10 | 433 MHz Air Telemetry Radio | 1 | ~20 g | **20 g** | Provisional estimate |
| 11 | `10 × 4.5` Propellers | 4 | ~13 g | **52 g** | Provisional estimate |
| 12 | Wiring, Zip Ties & Connectors | 1 set | ~30 g | **30 g** | Provisional estimate |
| — | **Subtotal (Excluding Frame)** | — | — | **919 g** | Sum of rows 2–12 |

> **Important:** Replace all provisional estimates with measured digital-scale weights before treating the total as a confirmed All-Up Weight (AUW).

### Preliminary AUW Calculation

$$\text{Subtotal (Electronics + Propulsion)} = 212 + 112 + 354 + 59 + 25 + 20 + 20 + 15 + 20 + 52 + 30 = 919\text{ g}$$

$$\text{Preliminary AUW} = 919\text{ g} + \text{Measured F450 Frame Weight}$$

Using a typical F450 frame weight of `280` g as an **illustrative example**:

$$\text{Illustrative AUW} = 919\text{ g} + 280\text{ g} = 1199\text{ g}\;(1.199\text{ kg})$$

| Power Module & Frame Installation | ESC, PWM & Avionics Integration |
| :---: | :---: |
| ![Real Hardware Power Module Connection](./images/hardware/hw_01_02_power_module_real.png) | ![Real Hardware ESC to I/O PWM OUT Main 1-4](./images/hardware/hw_03_04_esc_main_pwm_real.png) |
| *Image Ref:* `./images/hardware/hw_01_02_power_module_real.png` (Actual PM02 & Pixhawk 6C mounting) | *Image Ref:* `./images/hardware/hw_03_04_esc_main_pwm_real.png` (Actual Readytosky 40A ESC & PWM wiring) |

---

## 4. Motor Specifications (EMAX MT2213 935KV)

The **EMAX MT2213** is a 2213-stator (`12N14P`) brushless outrunner motor designed specifically for medium multirotors on `3S` or `4S` LiPo packs.

| Parameter | Specification |
| :--- | :--- |
| **Manufacturer / Model** | EMAX / MT2213 |
| **KV Rating** | `935` KV (RPM/V) |
| **Dimensions (Dia × Length)** | `27.9` mm × `39.7` mm |
| **Weight** | `53` g (per motor) |
| **Recommended ESC** | `18` A (minimum continuous rating) |
| **Maximum Specified Thrust** | `860` g (datasheet peak figure) |
| **Supported Battery** | `3S` (`11.1` V) / `4S` (`14.8` V) |
| **Recommended 3S Propeller** | `1045` (`10 × 4.5`) |
| **Recommended 4S Propeller** | `8045` (`8 × 4.5`) |

### Unloaded RPM vs. Battery Voltage

$$\text{RPM}_{\text{no-load}} = \text{KV} \times V_{\text{nominal}}$$

- **3S LiPo (`11.1` V nominal):** `935 × 11.1` = **`10,378.5` RPM** (`11,781` RPM at `12.6` V full charge)
- **4S LiPo (`14.8` V nominal):** `935 × 14.8` = **`13,838` RPM** (`15,708` RPM at `16.8` V full charge)

*(Actual loaded RPM under propeller drag will be lower than these no-load values.)*

---

## 5. Propulsion Configuration (3S vs. 4S)

The motor datasheet specifies two validated battery–propeller pairings:

| Configuration | Battery Pack | Recommended Propeller | Primary Characteristic |
| :--- | :--- | :--- | :--- |
| **Config A (Current Build)** | **3S (`11.1` V)** | **`10 × 4.5` (`1045`)** | Higher disc efficiency; matches existing Lemon 3S 5000mAh pack |
| **Config B (Higher Voltage)** | **4S (`14.8` V)** | **`8 × 4.5` (`8045`)** | Higher RPM with smaller disc to limit motor torque & heat |

Larger propellers sweep a larger air disc (improving static lift per watt up to a point), but increase torque and current draw—requiring careful verification of motor temperature and amp draw whenever changing size.

![Official ArduPilot Quad-X Motor Order Diagram](./images/calibration/cal_10_quad_x_motor_order.svg)
*Image Ref:* `./images/calibration/cal_10_quad_x_motor_order.svg` — [ArduPilot Connect ESCs and Motors](https://ardupilot.org/copter/docs/connect-escs-and-motors.html)

---

## 6. Total Theoretical Thrust Calculation

Using the datasheet's published maximum thrust of `860` g per motor across 4 motors:

$$\text{Total Theoretical Max Thrust} = 4 \times 860\text{ g} = 3440\text{ g}\;(3.44\text{ kgf})$$

| Metric | Value | Notes |
| :--- | :---: | :--- |
| **Number of Motors** | `4` | Quad-X (`FRAME_CLASS = 1`, `FRAME_TYPE = 1`) |
| **Datasheet Max Thrust / Motor** | `860` g | Peak specification (typically `4S` / full-pack bench rating) |
| **Combined Theoretical Max Thrust** | **`3440` g (`3.44` kgf)** | Upper theoretical ceiling |

> **Practical Engineering Note:** On a **3S (`11.1` V) pack with `1045` propellers**, published EMAX MT2213 bench tests typically deliver **`~620–720` g** per motor at high throttle (`~2480–2880` g combined) under real voltage sag. Always treat `3.44` kgf as an upper theoretical bound and verify actual static thrust on a bench test stand.

---

## 7. Propeller Size Comparison (`9045` / `1045` / `1145`)

| Propeller | Diameter | Pitch | Manufacturer Validation | Evaluation Status |
| :--- | :---: | :---: | :--- | :--- |
| **`8045`** | `8"` | `4.5"` | Validated for **4S** | Recommended only if upgrading to 4S |
| **`9045`** | `9"` | `4.5"` | Not published on datasheet | Optional test (lower disc area, faster response) |
| **`1045`** | **`10"`** | **`4.5"`** | **Validated for 3S** | **Recommended starting configuration** |
| **`1145`** | `11"` | `4.5"` | Not published on datasheet | High overload risk — do not fly without current/temp test |

### Trade-Off Summary
- **9-Inch (`9045`):** Lower rotational inertia and crisper throttle response, but smaller swept area; thrust and hover efficiency on 3S must be measured.
- **10-Inch (`1045` — Recommended Baseline):** Matches the EMAX MT2213 3S specification and fits the F450 arm geometry cleanly with safe tip clearance.
- **11-Inch (`1145`):** Larger air disc increases torque demand and current draw substantially, risking motor overheating on `935` KV at `3S`. Must not be flown unless bench current and winding temperature are verified within safe limits.

![Official CW and CCW Propeller Direction](./images/calibration/cal_10_prop_spin_direction.png)
*Image Ref:* `./images/calibration/cal_10_prop_spin_direction.png` — [ArduPilot Propeller Orientation Guide](https://ardupilot.org/copter/docs/connect-escs-and-motors.html)

---

## 8. Battery Energy Analysis

### Existing Pack: Lemon 3S 5000mAh LiPo

| Parameter | 3S (Existing) | 4S (Alternative) |
| :--- | :---: | :---: |
| **Cell Configuration** | `3S` (`11.1` V nominal) | `4S` (`14.8` V nominal) |
| **Fully Charged Voltage** | `12.6` V (`4.2` V/cell) | `16.8` V (`4.2` V/cell) |
| **Capacity** | `5000` mAh (`5.0` Ah) | Depends on pack (e.g., `5000` mAh) |
| **Nominal Stored Energy** | **`55.5` Wh** (`11.1 V × 5 Ah`) | `74.0` Wh (`14.8 V × 5 Ah`) |
| **Estimated Weight** | `~354` g | Heavier (requires AUW recalculation) |
| **Recommended Propeller** | `1045` (`10 × 4.5`) | `8045` (`8 × 4.5`) |

> **Usable Energy Rule:** To protect LiPo cycle life and avoid mid-flight voltage collapse, reserve at least `20%` capacity (`3.5` V/cell under load / `~10.5` V for 3S). Effective usable capacity on a `5.0` Ah pack is **`4.0` Ah** (`~44.4` Wh nominal).

---

## 9. Thrust-to-Weight Ratio (TWR)

$$\text{TWR} = \frac{\text{Total Thrust}}{\text{All-Up Weight (AUW)}}$$

Using the **illustrative AUW of `1.199` kg** (including FS-iA6B receiver and Telemetry Radio) against the `3.44` kgf datasheet maximum:

$$\text{TWR}_{\text{max spec}} = \frac{3.44\text{ kgf}}{1.199\text{ kg}} \approx \mathbf{2.87 : 1}$$

*(Even at a conservative real-world 3S `1045` combined thrust of `~2.60` kgf, TWR remains **`~2.17 : 1`**, comfortably above the `2:1` design target.)*

### Engineering Interpretation Guidelines

| TWR | Flight Capability |
| :---: | :--- |
| **`< 1.0 : 1`** | Cannot lift off or sustain hover |
| **`1.0 : 1`** | Theoretical static hover limit (zero climb or attitude control margin) |
| **`1.5 : 1`** | Sluggish hover; limited wind resistance and recovery margin |
| **`2.0 : 1`** | **Standard preliminary design target** (hovers near ~50% throttle) |
| **`2.5 : 1`** | Good thrust reserve for stable maneuvering and payload trials |
| **`≥ 3.0 : 1`** | High theoretical reserve for agile flight or heavier auxiliary payloads |

---

## 10. Payload Capacity Calculation

For any target TWR (such as **`2.0 : 1`** for safe hover at ~50% throttle):

$$\text{Max Allowable AUW} = \frac{\text{Verified Total Thrust}}{\text{Required TWR}}$$

$$\text{Payload Capacity} = \text{Max Allowable AUW} - \text{Measured AUW}$$

### Illustrative Estimates at `2:1` TWR (`AUW = 1.199` kg)

| Thrust Basis | Combined Thrust | Max AUW at `2:1` TWR | Theoretical Payload Margin |
| :--- | :---: | :---: | :---: |
| **Datasheet Maximum (`4 × 860` g)** | `3.44` kgf | `1.72` kg (`1720` g) | **`521` g** |
| **Conservative 3S `1045` Estimate (`4 × 650` g)** | `2.60` kgf | `1.30` kg (`1300` g) | **`101` g** *(verify on thrust stand)* |

> **Key Takeaway:** Always re-run `Payload = (Verified Total Thrust / 2) - Measured AUW` after weighing your finished quadcopter and measuring actual `3S + 1045` static thrust.

---

## 11. ESC Electrical Margin Analysis

| Parameter | Specification |
| :--- | :---: |
| **Installed ESCs** | `4 × Readytosky 40A` |
| **Continuous Rating per ESC** | `40` A |
| **Combined Nominal Rating** | `160` A |
| **EMAX MT2213 Recommended ESC** | `18` A |
| **Pixhawk 6C Output Protocol** | `MOT_PWM_TYPE = 0` (Standard PWM on `I/O PWM OUT 1–4`) |

Because `40` A ESCs provide more than **2×** the `18` A motor recommendation, ESC current headroom is generous. However, **ESC rating does not protect the motor from over-current**: motor winding temperature and battery C-rating limits must still be respected when testing larger propellers or higher-voltage packs.

---

## 12. Flight-Time Estimation

Using a conservative `80%` usable discharge limit on the `5000` mAh (`5.0` Ah) Lemon 3S LiPo:

$$\text{Usable Capacity} = 5.0\text{ Ah} \times 0.80 = 4.0\text{ Ah}$$

$$\text{Estimated Flight Time (minutes)} = \left(\frac{\text{Usable Capacity (Ah)}}{\text{Average Hover Current (A)}}\right) \times 60$$

| Average Total Hover Current | Estimated Endurance (`4.0` Ah usable) | Typical Operating Condition |
| :---: | :---: | :--- |
| **`10` A** | **24.0 min** | Very light unloaded cruise (optimistic) |
| **`12` A** | **20.0 min** | Efficient unloaded hover |
| **`15` A** | **16.0 min** | **Typical F450 hover with ~1.2 kg AUW** |
| **`20` A** | **12.0 min** | Hover with moderate payload or wind |
| **`25` A** | **9.6 min** | Heavy payload / aggressive maneuvering |

*(Actual endurance must be verified via controlled hover logs and `BATT_MONITOR` calibration in Mission Planner.)*

---

## 13. Final Engineering Assessment & Bench Checklist

### Recommended Initial Flight Configuration

| Component | Recommended Starting Setup |
| :--- | :--- |
| **Frame** | F450 Quad-X |
| **Motors** | `4 × EMAX MT2213 935KV` |
| **ESCs** | `4 × Readytosky 40A` (`MOT_PWM_TYPE = 0`) |
| **Battery** | `Lemon 3S 5000mAh LiPo` |
| **Propellers** | **`10 × 4.5` (`1045`)** |
| **Flight Controller** | Holybro Pixhawk 6C (`ArduCopter V4.7.3`) |
| **Payload** | **None (`0` g)** for initial hover & PID/battery verification |

### Pre-Payload Validation Checklist

1. Measure the actual weight of the completed quadcopter (with battery) on a digital scale to establish exact **Measured AUW**.
2. Verify ESC calibration (`ESC_CALIBRATION`) and motor spin directions (`Test motor A–D`, props off) per [03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md).
3. Verify propeller pitch and CW/CCW orientation before mounting (`1045` props on `3S`).
4. Calibrate `BATT_MONITOR` voltage divider and current-per-volt in Mission Planner using a multimeter / wattmeter.
5. Perform an **unloaded hover test** in `Stabilize` and `AltHold` and log average hover current (`CURR` / `BAT.Curr`) from DataFlash logs.
6. Monitor motor and ESC temperatures immediately after a 2-minute hover.
7. Gradually add test payload in small increments (`100` g steps) while confirming hover throttle stays near or below `~55–60%`.

---

[← Previous: 03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md) | [Table of Contents](./README.md)
