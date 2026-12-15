# 01 — Hardware Wiring & Connections (Pixhawk 6C Quadcopter)

[← Back to README](./README.md) | **Guide 1 of 3** | [Next: 02 — Firmware & Configuration →](./02_Firmware_and_Configuration.md)

This guide covers every physical hardware connection (Steps 1–10) for building the **Holybro Pixhawk 6C** Quad-X drone with **EMAX MT2213 935KV motors**, **Readytosky 40A ESCs**, **FlySky FS-iA6B receiver (PPM)**, **433 MHz Telemetry Radio**, and **External GPS/Compass**.

---

## Pixhawk 6C Port Overview & Official Wiring Reference

Before plugging in any cables, verify the port layout, forward orientation arrow, and official Holybro full-system wiring topology.

| Pixhawk 6C Hardware & Orientation | Official Holybro Full-System Wiring |
| :---: | :---: |
| ![Holybro Pixhawk 6C Port Layout](./images/hardware/hw_00_pixhawk6c_overview.png) | ![Holybro Pixhawk 6C Sample Wiring Diagram](./images/hardware/hw_00_pixhawk6c_sample_wiring.jpg) |
| *Image Ref:* `./images/hardware/hw_00_pixhawk6c_overview.png` — [ArduPilot Pixhawk 6C Docs](https://ardupilot.org/copter/docs/common-holybro-pixhawk6C.html) | *Image Ref:* `./images/hardware/hw_00_pixhawk6c_sample_wiring.jpg` — [Holybro Sample Wiring Diagram](https://docs.holybro.com/autopilot/pixhawk-6c/sample-wiring-diagram) |

---

## Port Allocation Summary

| Step | Component / Module | Pixhawk 6C Port | Signal / Protocol | Critical Rule |
| :--- | :--- | :--- | :--- | :--- |
| **1–2** | Power Module (PM02) + PDB | `POWER1` | 5V Regulated + V/I Sense | Do not power the servo rail from ESC BECs if PM02 is connected |
| **3–4** | 4× Readytosky 40A ESCs + EMAX MT2213 935KV | `I/O PWM OUT` (Main 1–4) | Standard PWM (`1000–2000` µs) | **Bottom pin = Signal**, Top pin = GND |
| **5–6** | FlySky FS-iA6B Receiver (`PPM/CH1`) | **`PPM/SBUS RC`** | **PPM** (from `CH1`) | **Use `PPM/SBUS RC` ONLY — NOT `TELEM1`, NOT `SBUS OUT`** |
| **7** | SiK Air Telemetry Radio (433 MHz) | `TELEM1` | MAVLink 2 (`57600` baud) | Dedicated strictly to Telemetry Radio |
| **8–9** | External GPS + Compass Module | `GPS1` | UART + I2C (10-pin JST-GH) | Align forward arrow with Pixhawk 6C nose arrow |
| **10** | Frame Mounting & Separation | Center CG + Top Mast | EMI Isolation | Keep GPS high & away from PDB/ESC high-current wires |

---

## Steps 1–2: Power Module (PM02) & PDB → `POWER1`

1. Solder the main LiPo XT60 input and all four Readytosky 40A ESC power leads (`+` Red, `-` Black) to the Power Distribution Board (PDB) or PM02 distribution pads.
2. Plug the 6-pin JST-GH cable from the **Power Module** directly into **`POWER1`** on the Pixhawk 6C.
3. Verify polarity and check for shorts with a multimeter **before** connecting a LiPo battery.

| Wiring Diagram (Steps 1–2) | Real Hardware Build Photo (Steps 1–2) |
| :---: | :---: |
| ![Steps 1-2 Power Module Connection Diagram](./images/hardware/hw_01_02_power_module_diagram.png) | ![Real Hardware Power Module Connection](./images/hardware/hw_01_02_power_module_real.png) |
| *Image Ref:* `./images/hardware/hw_01_02_power_module_diagram.png` (Custom build schematic) | *Image Ref:* `./images/hardware/hw_01_02_power_module_real.png` (Actual quadcopter bench photo) |

---

## Steps 3–4: EMAX MT2213 935KV Motors & Readytosky 40A ESCs → `I/O PWM OUT (Main 1–4)`

1. Connect the 3 bullet/phase wires of each **EMAX MT2213 935KV** motor to its corresponding **Readytosky 40A ESC**. *(If a motor spins backward later during Motor Test, swap any two of these three phase wires.)*
2. Connect the 10-pin JST-GH cable from **`I/O PWM OUT`** on the Pixhawk 6C to the Holybro PWM breakout board, then plug the 4 ESC signal leads into **Main 1–4** using the ArduCopter **Quad-X** layout:
   - **Main 1:** Front-Right → spins **CCW**
   - **Main 2:** Rear-Left → spins **CCW**
   - **Main 3:** Front-Left → spins **CW**
   - **Main 4:** Rear-Right → spins **CW**
3. **Strict Pin Polarity on PWM Rail:**
   - **Ground (`GND`):** Black / Brown (Top pin)
   - **`+5V`:** Red (Middle pin)
   - **Signal (`S`):** White / Yellow (Bottom pin, closest to PCB)
   - *(Do NOT plug PWM ESCs into `FMU PWM OUT` [AUX] unless using DShot and remapping outputs 9–12.)*

| Motor-to-ESC Phase Connection (Official Reference) | Real Hardware Build Photo (Steps 3–4) |
| :---: | :---: |
| ![Official ArduPilot Motor and ESC Bullet Connectors](./images/hardware/hw_03_04_esc_motor_bullets_official.jpg) | ![Real Hardware ESC to I/O PWM OUT Main 1-4](./images/hardware/hw_03_04_esc_main_pwm_real.png) |
| *Image Ref:* `./images/hardware/hw_03_04_esc_motor_bullets_official.jpg` — [ArduPilot Connect ESCs & Motors](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) | *Image Ref:* `./images/hardware/hw_03_04_esc_main_pwm_real.png` (Actual quadcopter bench photo) |

---

## Steps 5–6: FlySky FS-iA6B Receiver → Pixhawk 6C `PPM/SBUS RC` Port

> **CRITICAL PORT RULE:** Connect the FlySky FS-iA6B receiver strictly to the **`PPM/SBUS RC`** input port on the Pixhawk 6C.
> - **Do NOT connect to `TELEM1`** (`TELEM1` is reserved for the Telemetry Radio).
> - **Do NOT connect to `SBUS OUT`** (`SBUS OUT` is an output-only header for gimbals/servos and gives zero RC stick input).

1. **Pixhawk 6C Side (`PPM/SBUS RC` port):**
   - **Bottom Pin (closest to PCB):** Signal (Yellow / White)
   - **Middle Pin:** `+5V` (Red)
   - **Top Pin:** Ground (`GND` — Black / Brown)
2. **FlySky FS-iA6B Receiver Side (`PPM/CH1`):**
   - Plug the 3-pin servo cable vertically into **`PPM/CH1`** (leftmost column):
     - **Top/Left Pin (closest to `PPM/CH1` label):** Signal (Yellow / White)
     - **Middle Pin:** `+5V` (Red)
     - **Bottom/Right Pin:** Ground (`GND` — Black / Brown)
3. **FlySky FS-i6 / FS-i6X Transmitter Setup:**
   - Bind receiver using the bind plug on `B/VCC` while holding **BIND** on the transmitter, then remove the bind plug.
   - Hold **OK** → **System** → **RX Setup** → **Output mode** → select **`PPM`** → hold **CANCEL** to save.
   - Verify the LED on the FS-iA6B turns **solid red** when the transmitter is powered on.

| Wiring Diagram (Steps 5–6) | Real Hardware Build Photo (Steps 5–6) |
| :---: | :---: |
| ![Steps 5-6 FlySky FS-iA6B to Pixhawk 6C PPM/SBUS RC Port](./images/hardware/hw_05_06_flysky_ppm_diagram.png) | ![Real Hardware FlySky FS-iA6B to PPM/SBUS RC Port](./images/hardware/hw_05_06_flysky_ppm_real.png) |
| *Image Ref:* `./images/hardware/hw_05_06_flysky_ppm_diagram.png` (Custom wiring diagram) | *Image Ref:* `./images/hardware/hw_05_06_flysky_ppm_real.png` (Actual quadcopter bench photo) |

---

## Step 7: Air Telemetry Radio → `TELEM1`

1. Plug the 6-pin JST-GH cable from the **433 MHz Air Telemetry Module** into the **`TELEM1`** port on the Pixhawk 6C.
2. Plug the matching **Ground Telemetry USB Dongle** into your Windows PC.
3. Both modules default to **`57600` baud** (MAVLink 2) and automatically pair (solid green LED on both units).

| Telemetry Link Diagram (Step 7) | Real Hardware Build Photo (Steps 7–10) |
| :---: | :---: |
| ![Step 7 Telemetry Radio to TELEM1](./images/hardware/hw_07_telemetry_telem1_diagram.png) | ![Real Hardware Telemetry and GPS Mounting](./images/hardware/hw_07_10_telemetry_gps_real.png) |
| *Image Ref:* `./images/hardware/hw_07_telemetry_telem1_diagram.png` (Custom wiring diagram) | *Image Ref:* `./images/hardware/hw_07_10_telemetry_gps_real.png` (Actual quadcopter bench photo) |

---

## Steps 8–9: External GPS & Compass Module → `GPS1`

1. Plug the 10-pin JST-GH cable from the **External GPS / Compass Module** into the **`GPS1`** port on the Pixhawk 6C.
2. Align the forward arrow on the **GPS/Compass puck** identically with the forward arrow on the **Pixhawk 6C**—both must point strictly toward the **front (nose)** of the quadcopter.

| Pixhawk 6C Orientation (Official PX4 Ref) | GPS/Compass Orientation (Official PX4 Ref) |
| :---: | :---: |
| ![Official Pixhawk 6C Forward Orientation](./images/hardware/hw_00_pixhawk6c_orientation.jpg) | ![Official GPS Module Forward Orientation](./images/hardware/hw_08_09_gps_orientation_official.jpg) |
| *Image Ref:* `./images/hardware/hw_00_pixhawk6c_orientation.jpg` — [PX4 Pixhawk 6C Quick Start](https://docs.px4.io/main/en/assembly/quick_start_pixhawk6c.html) | *Image Ref:* `./images/hardware/hw_08_09_gps_orientation_official.jpg` — [PX4 Pixhawk 6C Quick Start](https://docs.px4.io/main/en/assembly/quick_start_pixhawk6c.html) |

---

## Step 10: GPS, Compass & Telemetry Positioning on the Frame

1. Mount the **Pixhawk 6C** at the center of gravity (CG) on vibration-damping foam pads with its white arrow pointing straight to the nose.
2. Mount the **GPS/Compass puck** on an elevated mast (10–15 cm above the top plate) to isolate the compass from magnetic interference generated by the PDB, LiPo wires, and Readytosky 40A ESCs.
3. Mount the **Telemetry Radio antenna** vertically on a rear/side arm, physically separated from the 2.4 GHz FlySky receiver antennas (keep the dual receiver antennas at a 90° V-angle).

![Step 10 GPS Compass and Telemetry Positioning](./images/hardware/hw_10_frame_positioning_diagram.png)
*Image Ref:* `./images/hardware/hw_10_frame_positioning_diagram.png` (Custom frame layout & EMI separation guide)

---

## Troubleshooting & Hardware Issues Faced

### Issue 1: FS-iA6B Has No SBUS, and Pixhawk 6C Has No `RCIN` Label
- **Symptom:** The FS-iA6B only supports `i-BUS` and `PPM`, while the Pixhawk 6C labels its RC input port **`PPM/SBUS RC`**.
- **Root Cause:** FS-iA6B `i-BUS` is a non-inverted UART protocol, whereas hardware `SBUS` inputs expect inverted SBUS or standard PPM.
- **Fix:** Wire FS-iA6B **`PPM/CH1`** directly to Pixhawk 6C **`PPM/SBUS RC`** and set the FlySky transmitter to **`Output mode: PPM`**. *(Never use `TELEM1` for RC input.)*

### Issue 2: Accidental Plugging into `SBUS OUT`
- **Symptom:** The FS-iA6B LED is solid red (bound), but Mission Planner shows zero movement on all bars in **Radio Calibration**.
- **Root Cause:** The 3-pin cable was inserted into **`SBUS OUT`** (an output-only port for external servos/gimbals) instead of the **`PPM/SBUS RC`** input port.
- **Fix:** Move the 3-pin cable to **`PPM/SBUS RC`** immediately.

### Issue 3: No Physical Safety Switch Button on Standalone GPS Module
- **Symptom:** The Pixhawk 6C has no onboard safety switch, and the standalone GPS puck connected to `GPS1` has no physical safety switch button.
- **Root Cause:** ArduPilot defaults to `BRD_SAFETY_DEFLT = 1`, keeping motor outputs locked until a physical safety switch on `GPS1` is pressed.
- **Fix:** Disable the hardware safety switch requirement in Mission Planner (`CONFIG → Full Parameter List → BRD_SAFETY_DEFLT = 0`), write parameters, and reboot (covered in [02_Firmware_and_Configuration.md](./02_Firmware_and_Configuration.md)).

### Issue 4: Upside-Down ESC Plugs on `I/O PWM OUT`
- **Symptom:** ESCs emit continuous error beeps or fail to initialize after connecting power.
- **Root Cause:** Signal wire (white/yellow) was placed on the Ground (`GND`) pin instead of the Signal (`S`) pin.
- **Fix:** Verify every connector follows the rail marking (`S` = Signal, `+` = 5V, `-` = GND).

---

[← Back to README](./README.md) | [Next: 02 — Firmware & Configuration →](./02_Firmware_and_Configuration.md)
