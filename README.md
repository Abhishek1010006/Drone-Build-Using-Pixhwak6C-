# Pixhawk 6C Autonomous Quadcopter — Build, Configuration & Calibration Guide

Complete, field-tested hardware wiring manual, Mission Planner firmware & calibration guide, ESC/motor testing procedure, arming setup, thrust/payload analysis, and troubleshooting log for a **Quad-X multirotor** powered by the **Holybro Pixhawk 6C**, **EMAX MT2213 935KV motors**, **Readytosky 40A ESCs**, **Lemon 3S 5000mAh LiPo**, and **FlySky FS-i6 / FS-i6X + FS-iA6B (PPM)**.

> **Visual Policy:** All software calibration screens and reference diagrams in this repository use **real Mission Planner screenshots** (local captures + official images from [ArduPilot Documentation](https://ardupilot.org/copter/)), **official hardware diagrams** from [Holybro Docs](https://docs.holybro.com/autopilot/pixhawk-6c) and [PX4 User Guide](https://docs.px4.io/main/en/assembly/quick_start_pixhawk6c.html), and **real build photos** of the assembled quadcopter.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [Hardware Bill of Materials (BOM)](#hardware-bill-of-materials-bom)
- [Modular Setup Guides (Read in Order)](#modular-setup-guides-read-in-order)
- [Quick-Reference Troubleshooting Index](#quick-reference-troubleshooting-index)
- [Project Roadmap](#project-roadmap)
- [Official Image References & Credits](#official-image-references--credits)

---

## Repository Structure

```text
Pixhawk 6C Quadcopter Build & Calibration Tutorial/
├── README.md                                  # Project overview, BOM, repo map & image references
├── 01_Hardware_Connections.md                 # Steps 1–10 physical wiring (official diagrams + real photos)
├── 02_Firmware_and_Configuration.md           # ArduCopter flashing, calibrations, FlySky PPM & switch setup
├── 03_Testing_and_Arming_Setup.md             # Servo output, ESC calibration, Motor Test & arming setup
├── Thrust_and_Payload_Analysis.md             # F450 weight budget, thrust-to-weight, payload & endurance analysis
└── images/
    ├── hardware/                              # Official Pixhawk 6C diagrams + real build & soldering photos
    │   ├── hw_00_pixhawk6c_overview.png
    │   ├── hw_00_pixhawk6c_sample_wiring.jpg
    │   ├── hw_00_pixhawk6c_orientation.jpg
    │   ├── hw_01_02_power_module_diagram.png
    │   ├── hw_01_02_power_module_real.png
    │   ├── hw_01_f450_pdb_soldering_diagram.jpg
    │   ├── hw_01_f450_pdb_soldering_real.jpg
    │   ├── hw_03_04_esc_motor_bullets_official.jpg
    │   ├── hw_03_04_esc_main_pwm_real.png
    │   ├── hw_03_04_pwm_breakout_pinout.jpg
    │   ├── hw_05_06_flysky_ppm_diagram.png
    │   ├── hw_05_06_flysky_ppm_real.png
    │   ├── hw_05_flysky_fsi6_tx_official.jpg
    │   ├── hw_05_flysky_ia6b_rx_official.jpg
    │   ├── hw_07_telemetry_telem1_diagram.png
    │   ├── hw_07_10_telemetry_gps_real.png
    │   ├── hw_08_09_gps_orientation_official.jpg
    │   └── hw_10_frame_positioning_diagram.png
    ├── calibration/                           # Real Mission Planner & ArduPilot calibration screens
    │   ├── cal_01_install_firmware_pixhawk6c.png
    │   ├── cal_02_telem_devmgr_and_mp_port.jpg
    │   ├── cal_02_connect_com_port_mp.png
    │   ├── cal_03_frame_type_quad_x.jpg
    │   ├── cal_04_accel_calibration_mp.png
    │   ├── cal_04_accel_positions_guide.jpg
    │   ├── cal_04_accel_calibration_success.png
    │   ├── cal_05_compass_onboard_mp.png
    │   ├── cal_06_radio_calibration_mp.png
    │   ├── cal_06_radio_calibration_done.jpg
    │   ├── cal_07_aux_switch_check_mp.png
    │   ├── cal_07_config_flight_modes_ch_mp.png
    │   ├── cal_07_flight_modes_mp.png
    │   ├── cal_07_full_parameter_list_mp.png
    │   ├── cal_07_radio_failsafe_mp.png
    │   ├── cal_07_user_params_modify_mp.jpg
    │   ├── cal_08_servo_output_1000us.png
    │   ├── cal_09_esc_calibration_mp.png
    │   ├── cal_10_remove_props_warning.png
    │   ├── cal_10_quad_x_motor_order.svg
    │   ├── cal_10_motor_test_mp.png
    │   ├── cal_10_prop_spin_direction.png
    │   └── cal_11_hud_disarmed_messages_mp.png
    ├── leds/                                  # Official ArduPilot Pixhawk RGB LED status animations
    │   ├── rgb_initializing.gif
    │   ├── rgb_bad_gps.gif
    │   ├── rgb_good_gps.gif
    │   ├── rgb_prearmfail.gif
    │   ├── rgb_controlfs.gif
    │   ├── rgb_battfs.gif
    │   ├── rgb_armed_nogps.gif
    │   └── rgb_armed.gif
    └── troubleshooting/                       # Real Mission Planner error dialogs
        ├── err_01_timeout_autoscan.png
        └── err_02_command_denied_motor_test.png
```

---

## Hardware Bill of Materials (BOM)

| Subsystem | Hardware / Module | Pixhawk 6C Port | Protocol / Configuration |
| :--- | :--- | :--- | :--- |
| **Flight Controller** | Holybro Pixhawk 6C (STM32H743) | Core | ArduCopter V4.7.3 (`Pixhawk6C` target) |
| **Frame** | F450 Quad-X Frame (450 mm) | — | `FRAME_CLASS = 1` (Quad), `FRAME_TYPE = 1` (X) |
| **Motors (×4)** | EMAX MT2213 935KV Brushless | Via ESCs | 2× CW + 2× CCW (Quad-X layout) |
| **Propellers (×4)** | `10 × 4.5` (`1045`) | Motor Shafts | Initial 3S baseline (`8045` recommended for 4S) |
| **ESCs (×4)** | Readytosky 40A Brushless ESC | `I/O PWM OUT` (Main 1–4) | Standard PWM (`MOT_PWM_TYPE = 0`, `1000–2000` µs) |
| **Battery** | Lemon 3S 5000mAh LiPo | Via PM02 XT60 | `11.1` V nominal (`12.6` V full), `55.5` Wh |
| **Power Distribution** | Holybro PM02 Power Module + PDB | `POWER1` | Regulated 5V + voltage/current sensing |
| **RC Transmitter** | FlySky FS-i6 / FS-i6X | Wireless 2.4 GHz | `Output mode = PPM`, CH5 = `SwA` (Arm), CH6 = `SwC` (Modes) |
| **RC Receiver** | FlySky FS-iA6B (6-Ch) | **`PPM/SBUS RC`** *(NOT `TELEM1`, NOT `SBUS OUT`)* | Bound via `B/VCC`; PPM from `PPM/CH1`; `RC_PROTOCOLS = 6` |
| **Telemetry Radio** | SiK Telemetry Radio Pair (433 MHz) | `TELEM1` | MAVLink 2 (`57600` baud) |
| **GPS & Compass** | External GNSS + Compass Puck | `GPS1` | UART + I2C (standalone module without safety button) |
| **Ground Station** | Mission Planner (Windows) | USB (`115200`) / Telemetry (`57600`) | Manual COM port selection (never `AUTO`) |

---

## Modular Setup Guides (Read in Order)

1. **[01 — Hardware Connections](./01_Hardware_Connections.md)**  
   Physical wiring for Steps 1–10: Pixhawk 6C port overview, **F450 PDB soldering**, Power Module (`POWER1`), Readytosky 40A ESCs + **Holybro PWM breakout pinout** (`I/O PWM OUT` Main 1–4), **FlySky FS-i6 + FS-iA6B binding** (with YouTube tutorials) & **`PPM/SBUS RC`** wiring, Telemetry Radio (`TELEM1`), GPS/Compass (`GPS1`), and frame mounting.

2. **[02 — Firmware Installation & Configuration](./02_Firmware_and_Configuration.md)**  
   Step-by-step Mission Planner setup with real screenshots & **LED color status guides**: flashing `Pixhawk6C`, Windows Device Manager COM port selection, Frame Type (`Quad X`), 6-position Accelerometer & Level calibration, Onboard Compass calibration, FlySky PPM Radio calibration, **`RC_PROTOCOLS = 6`**, **Channel 5 Arm/Disarm (`RC5_OPTION = 153`)** in **User Params**, Flight Modes (`SwC` → CH6), Radio Failsafe, and connection error fixes.

3. **[03 — Testing & Arming Setup](./03_Testing_and_Arming_Setup.md)**  
   Verifying `Servo Output` (`1000` µs), Semi-Automatic ESC Calibration (over USB or Telemetry), props-off **Motor Test** (`A`, `B`, `C`, `D` sequence & Quad-X spin directions), **`RC_PROTOCOLS = 6` + Channel 5 Arm/Disarm** bench validation with LED state indicators, and resolving `Command was denied` or continuous ESC beeping.

4. **[04 — Thrust & Payload Analysis](./Thrust_and_Payload_Analysis.md)**  
   Master **`3S` vs. `4S` & `9"` vs. `10"` propeller payload comparison table**, complete F450 weight budget & AUW calculation, EMAX MT2213 935KV specs, battery options, Thrust-to-Weight Ratio (TWR), and flight-time estimates.

---

## Quick-Reference Troubleshooting Index

| Symptom / Error | Root Cause | Quick Fix | Full Details |
| :--- | :--- | :--- | :--- |
| **FS-iA6B binds, but zero stick movement in Mission Planner** | Plugged into `SBUS OUT` or `TELEM1`, or TX still in `PWM` mode | Plug FS-iA6B `PPM/CH1` into **`PPM/SBUS RC`** and set TX to **`PPM`** | [01_Hardware_Connections.md](./01_Hardware_Connections.md#troubleshooting--hardware-issues-faced) |
| **`Timeout waiting autoscan` / `Semaphore timeout period has expired`** | `AUTO` scan hits stalled Bluetooth COM port or wrong Pixhawk port (SLCAN vs MAVLink) | Open Device Manager, pick the exact MAVLink `COMx` manually at `115200` (USB) or `57600` (Telemetry) | [02_Firmware_and_Configuration.md](./02_Firmware_and_Configuration.md#troubleshooting--software-issues-faced) |
| **Motor Test: `Command was denied by the autopilot`** | Active hardware safety switch lock (`BRD_SAFETY_DEFLT = 1`) or RC throttle failsafe without receiver | Set `BRD_SAFETY_DEFLT = 0`; temporarily set `FS_THR_ENABLE = 0` & `ARMING_CHECK = 0` only for receiver-less bench tests | [03_Testing_and_Arming_Setup.md](./03_Testing_and_Arming_Setup.md#troubleshooting--testing--arming-issues-faced) |
| **Continuous rapid motor beeping on battery + safety switch** | `MOT_PWM_TYPE` set to DShot on `I/O PWM OUT`, upside-down servo plug, or uncalibrated ESCs | Confirm Signal wire orientation, set `MOT_PWM_TYPE = 0`, and run ESC calibration | [03_Testing_and_Arming_Setup.md](./03_Testing_and_Arming_Setup.md#troubleshooting--testing--arming-issues-faced) |

---

## Project Roadmap

### Phase 1 — Bench Bring-Up & Calibration (Completed)
- [x] Wire Power Module, Readytosky 40A ESCs, EMAX MT2213 935KV motors, Telemetry (`TELEM1`), GPS (`GPS1`), and FlySky FS-iA6B (`PPM/SBUS RC`).
- [x] Flash ArduCopter V4.7.3 (`Pixhawk6C` target) and resolve Windows serial port enumeration issues.
- [x] Complete Accel, Level, Compass, and FlySky PPM Radio Calibrations.
- [x] Configure `MOT_PWM_TYPE = 0`, calibrate ESCs over telemetry, and verify Quad-X motor order & spin directions.
- [x] Configure `RC_PROTOCOLS = 6` (`PPM + IBUS`), Arm/Disarm (`SwA` → CH5, `RC5_OPTION = 153`), and Flight Modes (`SwC` → CH6, `FLTMODE_CH = 6`).

### Phase 2 — Field Pre-Flight & Hover Tuning (Next)
- [ ] Calibrate Battery Monitor (`BATT_MONITOR`, voltage & current divider).
- [ ] Verify outdoor GPS 3D Fix (`HDOP < 1.5`), EKF3 health, and Compass/Motor interference.
- [ ] Test Throttle Failsafe (`FS_THR_VALUE = 975`) and Return-to-Launch (`RTL`).
- [ ] First hover test in **Stabilize**, followed by **AltHold** and **Loiter**.

### Phase 3 — Autonomous Missions & Companion SBC (Planned)
- [ ] Waypoint mission planning and geofencing in Mission Planner.
- [ ] Companion computer integration over `TELEM2` / `UART4` MAVLink.

---

## Official Image References & Credits

Every external image stored under `./images/` was retrieved from official project documentation and is cited beneath its corresponding step:

| Source | Documentation URL | Assets Used |
| :--- | :--- | :--- |
| **Holybro Pixhawk 6C Docs** | [Sample Wiring Diagram](https://docs.holybro.com/autopilot/pixhawk-6c/sample-wiring-diagram) | `hw_00_pixhawk6c_sample_wiring.jpg` |
| **PX4 Autopilot User Guide** | [Pixhawk 6C Quick Start](https://docs.px4.io/main/en/assembly/quick_start_pixhawk6c.html) | `hw_00_pixhawk6c_orientation.jpg`, `hw_08_09_gps_orientation_official.jpg` |
| **ArduPilot Hardware Docs** | [Holybro Pixhawk 6C Overview](https://ardupilot.org/copter/docs/common-holybro-pixhawk6C.html) | `hw_00_pixhawk6c_overview.png` |
| **ArduPilot Copter Docs** | [Frame Type](https://ardupilot.org/copter/docs/frame-type-configuration.html), [Accel](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html), [Compass](https://ardupilot.org/copter/docs/common-compass-calibration-in-mission-planner.html), [Radio](https://ardupilot.org/copter/docs/common-radio-control-calibration.html), [FlySky RC](https://ardupilot.org/copter/docs/common-flysky-rc.html), [Aux Functions](https://ardupilot.org/copter/docs/common-auxiliary-functions.html), [Flight Modes](https://ardupilot.org/copter/docs/common-rc-transmitter-flight-mode-configuration.html), [Failsafe](https://ardupilot.org/copter/docs/radio-failsafe.html), [ESC & Motors](https://ardupilot.org/copter/docs/connect-escs-and-motors.html), [ESC Cal](https://ardupilot.org/copter/docs/esc-calibration.html), [SiK Telemetry](https://ardupilot.org/copter/docs/common-sik-telemetry-radio.html), [LEDs Meaning](https://ardupilot.org/copter/docs/common-leds-pixhawk.html) | `cal_02_*`–`cal_07_*`, `cal_10_*`, `hw_03_04_esc_motor_bullets_official.jpg`, `hw_05_flysky_*`, `images/leds/rgb_*.gif` |
| **ArduPilot Mission Planner Docs** | [Loading Firmware](https://ardupilot.org/planner/docs/common-loading-firmware-onto-pixhawk.html), [Configuration & Tuning](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html), [Flight Data](https://ardupilot.org/planner/docs/mission-planner-flight-data.html) | `cal_02_connect_com_port_mp.png`, `cal_07_config_flight_modes_ch_mp.png`, `cal_07_full_parameter_list_mp.png`, `cal_11_hud_disarmed_messages_mp.png` |
| **Local Bench Build & Uploads** | Real drone hardware photos, F450 PDB soldering diagrams, Holybro PWM breakout pinout & Mission Planner captures | `hw_*_real.png`, `hw_*_diagram.*`, `hw_01_f450_pdb_*`, `hw_03_04_pwm_breakout_pinout.jpg`, `cal_01_*`, `cal_07_user_params_modify_mp.jpg`, `cal_08_*`, `cal_09_*`, `err_*` |
