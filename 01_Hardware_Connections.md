# 01 — Hardware Wiring & Connections (Pixhawk 6C Quadcopter)

[← Back to README](./README.md) | **Guide 1 of 4** | [Next: 02 — Firmware & Configuration →](./02_Firmware_and_Configuration.md)

This guide covers every physical hardware step (Steps 1–10) for building the **Holybro Pixhawk 6C** Quad-X drone on an **F450 frame** with **EMAX MT2213 935KV motors**, **Readytosky 40A ESCs**, **FlySky FS-i6 / FS-i6X + FS-iA6B receiver (PPM)**, **433 MHz Telemetry Radio**, and **External GPS/Compass**—including F450 PDB soldering, PWM breakout wiring, and FlySky transmitter/receiver binding.

---

## Pixhawk 6C Port Overview & Official Wiring Reference

Before soldering or plugging in any cables, verify the Pixhawk 6C port layout and Holybro's official full-system wiring topology.

| Pixhawk 6C Hardware & Ports | Official Holybro Full-System Wiring |
| :---: | :---: |
| ![Holybro Pixhawk 6C Port Layout](./images/hardware/hw_00_pixhawk6c_overview.png) | ![Holybro Pixhawk 6C Sample Wiring Diagram](./images/hardware/hw_00_pixhawk6c_sample_wiring.jpg) |
| *Image Ref:* `./images/hardware/hw_00_pixhawk6c_overview.png` — [ArduPilot Pixhawk 6C Docs](https://ardupilot.org/copter/docs/common-holybro-pixhawk6C.html) | *Image Ref:* `./images/hardware/hw_00_pixhawk6c_sample_wiring.jpg` — [Holybro Sample Wiring Diagram](https://docs.holybro.com/autopilot/pixhawk-6c/sample-wiring-diagram) |

---

## Port Allocation Summary

| Step | Component / Module | Pixhawk 6C Port | Signal / Protocol | Critical Rule |
| :--- | :--- | :--- | :--- | :--- |
| **1–2** | F450 PDB Soldering + Power Module (PM02) | `POWER1` | 5V Regulated + V/I Sense | Tin pads cleanly; verify no `+`/`-` short with a multimeter before LiPo |
| **3–4** | 4× Readytosky 40A ESCs + EMAX MT2213 935KV | `I/O PWM OUT` (Main 1–4 via Breakout) | Standard PWM (`1000–2000` µs) | Match `S`, `+`, `-` markings on the Holybro PWM Breakout Board |
| **5–6** | FlySky FS-iA6B Receiver (`PPM/CH1`) | **`PPM/SBUS RC`** | **PPM** (from `CH1`) | Bind via `B/VCC` first; plug into **`PPM/SBUS RC` ONLY** (NOT `TELEM1`/`SBUS OUT`) |
| **7** | SiK Air Telemetry Radio (433 MHz) | `TELEM1` | MAVLink 2 (`57600` baud) | Dedicated strictly to Telemetry Radio |
| **8–9** | External GPS + Compass Module | `GPS1` | UART + I2C (10-pin JST-GH) | Align forward arrow with Pixhawk 6C nose arrow |
| **10** | Frame Mounting & Separation | Center CG + Top Mast | EMI Isolation | Keep GPS high & away from PDB/ESC high-current wires |

---

## Steps 1–2: F450 PDB Soldering & Power Module (PM02) → `POWER1`

### A. How to Solder ESCs & Battery Leads to the F450 Bottom PDB Plate
The F450 lower frame plate includes integrated copper Power Distribution Board (PDB) pads at each arm corner and at the rear battery slot:

1. **Prep & Pre-Tin Pads:** Clean all corner `+` / `-` pads with isopropyl alcohol. Using a **60W+ soldering iron at `350–380 °C`** with rosin-core `63/37` or `60/40` solder, apply a small glossy dome of solder ("pre-tin") onto every `+` and `-` pad.
2. **Pre-Tin ESC & Battery Wires:** Strip `3–4 mm` of insulation from the thick **Red (`+`)** and **Black (`-`)** power leads of all four Readytosky 40A ESCs and the PM02 / XT60 battery lead, twist the strands, and pre-tin the tips.
3. **Solder ESC Power Leads (All 4 Corners):**
   - Place each ESC's **Red (`+`)** wire onto the **`+`** pad and **Black (`-`)** wire onto the **`-`** pad at its corresponding arm corner.
   - Hold the iron tip for `2–3` seconds until the solder flows smoothly around the wire, then hold steady while it cools into a **shiny, concave fillet** (avoid dull/cold joints).
4. **Solder Battery / PM02 Power Input:**
   - Solder the PM02 **input/output XT60 pigtail** (or main battery lead) to the dedicated rear **`+` / `-`** pads marked on the F450 plate.
5. **Multimeter Continuity Check (Mandatory):**
   - Set a multimeter to **Continuity / Resistance** mode and probe across `+` and `-` before ever plugging in a battery. **There must be NO dead short (`0 Ω` beep).** *(A brief capacitor charge chirp followed by rising resistance is normal.)*

| F450 PDB Soldering Layout Diagram | Real F450 PDB Soldered ESC Connections |
| :---: | :---: |
| ![F450 PDB ESC and Battery Soldering Diagram](./images/hardware/hw_01_f450_pdb_soldering_diagram.jpg) | ![Real Photo of ESCs Soldered to F450 PDB](./images/hardware/hw_01_f450_pdb_soldering_real.jpg) |
| *Image Ref:* `./images/hardware/hw_01_f450_pdb_soldering_diagram.jpg` (F450 bottom plate `+`/`-` pad schematic) | *Image Ref:* `./images/hardware/hw_01_f450_pdb_soldering_real.jpg` (Real soldered F450 PDB joints & central `+`/`-` battery pads) |

### B. Connecting the Power Module (PM02) to Pixhawk 6C `POWER1`
1. Connect the LiPo XT60 plug → PM02 input → F450 PDB battery pads.
2. Plug the 6-pin JST-GH cable from the **PM02 Power Module** directly into **`POWER1`** on the Pixhawk 6C.

| Power Module Wiring Diagram | Real Hardware Build Photo (`POWER1` & PM02) |
| :---: | :---: |
| ![Steps 1-2 Power Module Connection Diagram](./images/hardware/hw_01_02_power_module_diagram.png) | ![Real Hardware Power Module Connection](./images/hardware/hw_01_02_power_module_real.png) |
| *Image Ref:* `./images/hardware/hw_01_02_power_module_diagram.png` (Custom PM02 schematic) | *Image Ref:* `./images/hardware/hw_01_02_power_module_real.png` (Actual quadcopter bench photo) |

---

## Steps 3–4: EMAX MT2213 935KV Motors, Readytosky 40A ESCs & PWM Breakout → `I/O PWM OUT (Main 1–4)`

1. **Motor-to-ESC 3-Phase Wires:** Connect the 3 bullet/phase wires of each **EMAX MT2213 935KV** motor to its **Readytosky 40A ESC**. *(Order does not matter initially—if a motor spins backward during Motor Test, swap any two of these three wires.)*
2. **Pixhawk 6C to Holybro PWM Breakout Board:**
   - Plug the 10-pin JST-GH cable from **`I/O PWM OUT`** on the Pixhawk 6C into the **`PWM IN`** port (`VDD, CH1–CH8, GND`) on the Holybro PWM Breakout Board.
3. **ESCs to `PWM OUT 1–4` (Quad-X Mapping):**
   - Plug the 4 ESC servo leads into **`PWM OUT` Channels 1–4** on the breakout board:
     - **CH1 (Main 1):** Front-Right → spins **CCW**
     - **CH2 (Main 2):** Rear-Left → spins **CCW**
     - **CH3 (Main 3):** Front-Left → spins **CW**
     - **CH4 (Main 4):** Rear-Right → spins **CW**
4. **Strict Pin Polarity on PWM Breakout (`S` / `+` / `-`):**
   - Look at the side label on the Holybro PWM Breakout Board (`S`, `+`, `-`):
     - **Signal (`S` — Yellow / White):** Top/inner row (closest to the `S` rail)
     - **`+5V` (`+` — Red):** Middle row
     - **Ground (`-` — Black / Brown):** Bottom/outer row
   - *(Do NOT plug PWM ESCs into `FMU PWM OUT` [AUX] unless running DShot and remapping outputs 9–12.)*

| Holybro PWM Breakout Board Pinout (`I/O PWM OUT`) | Motor-to-ESC Bullet Connectors | Real Hardware Build Photo (Steps 3–4) |
| :---: | :---: | :---: |
| ![Holybro Pixhawk 6C PWM Breakout Pinout](./images/hardware/hw_03_04_pwm_breakout_pinout.jpg) | ![Official ArduPilot Motor and ESC Bullet Connectors](./images/hardware/hw_03_04_esc_motor_bullets_official.jpg) | ![Real Hardware ESC to I/O PWM OUT Main 1-4](./images/hardware/hw_03_04_esc_main_pwm_real.png) |
| *Image Ref:* `./images/hardware/hw_03_04_pwm_breakout_pinout.jpg` (Holybro 8-Ch PWM Breakout Pinout) | *Image Ref:* `./images/hardware/hw_03_04_esc_motor_bullets_official.jpg` — [ArduPilot Docs](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) | *Image Ref:* `./images/hardware/hw_03_04_esc_main_pwm_real.png` (Actual quadcopter bench photo) |

---

## Steps 5–6: FlySky FS-i6 Binding & FS-iA6B Connection → `PPM/SBUS RC`

### A. How to Bind the FlySky FS-i6 / FS-i6X Transmitter & FS-iA6B Receiver
Before connecting the receiver to the Pixhawk 6C, pair (bind) your transmitter and receiver once:

1. **Insert the Bind Plug:** Insert the black loop **bind plug** onto the **`B/VCC`** pins at the top edge of the **FS-iA6B** receiver.
2. **Power the Receiver (Do NOT plug power into `B/VCC`):** Supply `5V` power (e.g., from a 5V BEC/ESC or Pixhawk `PPM/SBUS RC` 5V rail) into any open channel header (`CH1`–`CH6`). The red LED on the FS-iA6B will **flash rapidly**, confirming Bind Mode.
3. **Enter Bind Mode on FS-i6 / FS-i6X:**
   - Ensure the transmitter is **OFF**.
   - Press and hold the **`BIND KEY`** button (bottom-left front on FS-i6, labeled `BIND RANGE TEST`) while sliding the **POWER** switch **ON**.
   - Release the button once the LCD shows **`RX Binding...`**.
4. **Verify Bind Success:** The transmitter displays **`Binding OK`** (or returns to main screen with RX voltage) and the FS-iA6B red LED turns **solid red**.
5. **Remove Bind Plug & Restart:**
   - Power **OFF** the receiver, then power **OFF** the transmitter.
   - **Remove the bind plug** from **`B/VCC`** *(critical—if left installed, the receiver enters bind mode on every boot)*.
   - Power the transmitter **ON** first, then power the receiver **ON** → verify a **solid red LED**.

| FlySky FS-i6 Transmitter (`BIND RANGE TEST` Key & Switches) | FlySky FS-iA6B Receiver (`B/VCC` & `PPM/CH1` Ports) |
| :---: | :---: |
| ![Official FlySky FS-i6 Transmitter](./images/hardware/hw_05_flysky_fsi6_tx_official.jpg) | ![Official FlySky FS-iA6B Receiver](./images/hardware/hw_05_flysky_ia6b_rx_official.jpg) |
| *Image Ref:* `./images/hardware/hw_05_flysky_fsi6_tx_official.jpg` — [ArduPilot FlySky RC Docs](https://ardupilot.org/copter/docs/common-flysky-rc.html) | *Image Ref:* `./images/hardware/hw_05_flysky_ia6b_rx_official.jpg` — [ArduPilot FlySky RC Docs](https://ardupilot.org/copter/docs/common-flysky-rc.html) |

**Video Tutorials (YouTube):**
- [Flysky FS-IA6B Binding Receiver To FS-i6 Transmitter (Step-by-Step)](https://www.youtube.com/watch?v=_CUTHX74pbY)
- [How to Bind a FlySky FS-i6 RC Transmitter to Receiver FS-IA6B](https://www.youtube.com/watch?v=jB3BhA2F20o)

### B. Wire FS-iA6B (`PPM/CH1`) → Pixhawk 6C (`PPM/SBUS RC`)

> **CRITICAL PORT RULE:** Connect the FlySky FS-iA6B receiver strictly to the **`PPM/SBUS RC`** input port on the Pixhawk 6C.
> - **Do NOT connect to `TELEM1`** (`TELEM1` is reserved for the Telemetry Radio).
> - **Do NOT connect to `SBUS OUT`** (`SBUS OUT` is an output-only header for gimbals/servos and gives zero RC stick input).

1. **Pixhawk 6C Side (`PPM/SBUS RC` port):**
   - **Bottom Pin (closest to PCB):** Signal (Yellow / White)
   - **Middle Pin:** `+5V` (Red)
   - **Top Pin:** Ground (`GND` — Black / Brown)
2. **FlySky FS-iA6B Receiver Side (`PPM/CH1`):**
   - Plug the 3-pin servo cable vertically into **`PPM/CH1`** (leftmost column):
     - **Signal (Yellow / White):** Pin closest to `PPM/CH1` label
     - **`+5V` (Red):** Middle pin
     - **Ground (`GND` — Black / Brown):** Outer pin
3. **Enable PPM Output on FlySky FS-i6 / FS-i6X:**
   - Hold **OK** → **System** → **RX Setup** → **Output mode** → select **`PPM`** → hold **CANCEL** to save.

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
2. Mount the **GPS/Compass puck** on an elevated mast (`10–15 cm` above the top plate) to isolate the compass from magnetic interference generated by the PDB, LiPo wires, and Readytosky 40A ESCs.
3. Mount the **Telemetry Radio antenna** vertically on a rear/side arm, physically separated from the `2.4 GHz` FlySky receiver antennas (keep the dual receiver antennas at a `90°` V-angle).

![Step 10 GPS Compass and Telemetry Positioning](./images/hardware/hw_10_frame_positioning_diagram.png)
*Image Ref:* `./images/hardware/hw_10_frame_positioning_diagram.png` (Custom frame layout & EMI separation guide)

---

## Troubleshooting & Hardware Issues Faced

### Issue 1: FS-iA6B Has No SBUS, and Pixhawk 6C Has No `RCIN` Label
- **Symptom:** The FS-iA6B only supports `i-BUS` and `PPM`, while the Pixhawk 6C labels its RC input port **`PPM/SBUS RC`**.
- **Root Cause:** FS-iA6B `i-BUS` is a non-inverted UART protocol, whereas hardware `SBUS` inputs expect inverted SBUS or standard PPM.
- **Fix:** Wire FS-iA6B **`PPM/CH1`** directly to Pixhawk 6C **`PPM/SBUS RC`** and switch the FlySky transmitter to **`Output mode: PPM`**. *(Never use `TELEM1` for RC input.)*

### Issue 2: Accidental Plugging into `SBUS OUT`
- **Symptom:** The FS-iA6B LED is solid red (bound), but Mission Planner shows zero movement on all bars in **Radio Calibration**.
- **Root Cause:** The 3-pin cable was inserted into **`SBUS OUT`** (an output-only port for external servos/gimbals) instead of the **`PPM/SBUS RC`** input port.
- **Fix:** Move the 3-pin cable to **`PPM/SBUS RC`** immediately.

### Issue 3: No Physical Safety Switch Button on Standalone GPS Module
- **Symptom:** The Pixhawk 6C has no onboard safety switch, and the standalone GPS puck connected to `GPS1` has no physical safety switch button.
- **Root Cause:** ArduPilot defaults to `BRD_SAFETY_DEFLT = 1`, keeping motor outputs locked until a physical safety switch on `GPS1` is pressed.
- **Fix:** Disable the hardware safety switch requirement in Mission Planner (`CONFIG → Full Parameter List → BRD_SAFETY_DEFLT = 0`), write parameters, and reboot (covered in [02_Firmware_and_Configuration.md](./02_Firmware_and_Configuration.md)).

### Issue 4: Upside-Down ESC Plugs on `I/O PWM OUT` / Breakout Board
- **Symptom:** ESCs emit continuous error beeps or fail to initialize after connecting power.
- **Root Cause:** Signal wire (white/yellow) was placed on the Ground (`-`) pin instead of the Signal (`S`) pin.
- **Fix:** Always match the Holybro PWM Breakout Board markings (`S` = Signal, `+` = 5V, `-` = GND).

---

[← Back to README](./README.md) | [Next: 02 — Firmware & Configuration →](./02_Firmware_and_Configuration.md)
