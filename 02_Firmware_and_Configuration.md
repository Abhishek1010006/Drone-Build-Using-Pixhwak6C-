# 02 — Firmware Installation & Mission Planner Configuration

[← Previous: 01 — Hardware Connections](./01_Hardware_Connections.md) | [Table of Contents](./README.md) | [Next: 03 — Testing & Arming Setup →](./03_Testing_and_Arming_Setup.md)

This guide walks through every software step in **Mission Planner** using **real Mission Planner screenshots** (local build captures + official documentation screenshots from [ArduPilot Docs](https://ardupilot.org/copter/)): flashing ArduCopter onto the **Pixhawk 6C**, identifying the right Windows COM port, completing all mandatory sensor & radio calibrations, configuring **FlySky PPM** parameters, assigning **Flight Modes (`SwC`)**, **Arming Toggle (`SwA`)**, and **Radio Failsafe**, and fixing Windows serial connection errors.

---

## Step 1: Flash ArduCopter Firmware (`Pixhawk6C`)

1. Disconnect the LiPo battery and unplug the Pixhawk 6C USB cable.
2. Open **Mission Planner → Setup → Install Firmware**.
3. Click the **Copter** icon (e.g., `ArduCopter V4.7.3 OFFICIAL`).
4. When prompted, plug the Pixhawk 6C directly into a rear motherboard USB port (avoid unpowered USB hubs).
5. When the **Platform** selection dialog appears (`More than one choice exists`), select:
   - **`Pixhawk6C`** *(Select this)*: Standard build for Readytosky 40A PWM ESCs connected to `I/O PWM OUT (Main 1–4)`.
   - **`Pixhawk6C-bdshot`**: Only for Bidirectional DShot ESCs wired to `FMU PWM OUT (AUX)`.
   - **`Ignore`**: Only when flashing a custom `.apj` file for a different STM32H743 target.
6. Click **Upload Firmware** and wait until Mission Planner prints **Done** and plays the startup tones.

![Real Mission Planner Firmware Platform Selection](./images/calibration/cal_01_install_firmware_pixhawk6c.png)
*Image Ref:* `./images/calibration/cal_01_install_firmware_pixhawk6c.png` (Actual Mission Planner 1.3.82 firmware upload capture for this Pixhawk 6C build; official workflow: [Loading Firmware onto Pixhawk](https://ardupilot.org/planner/docs/common-loading-firmware-onto-pixhawk.html))

---

## Step 2: Connect to Mission Planner (Check Device Manager — Avoid `AUTO`)

After flashing, Windows creates **two** virtual COM ports for the Pixhawk 6C:
- **Port 1 (Lower COM number):** **MAVLink** (use this port).
- **Port 2 (Higher COM number):** **SLCAN** (CAN bus debugging — do not select).

1. Unplug and replug the USB cable (wait 5 seconds).
2. Press `Win + X` → **Device Manager → Ports (COM & LPT)** and note the assigned `COM` port.
3. In Mission Planner's top-right dropdown:
   - **Over USB:** Select that exact **`COMx`** port manually (never `AUTO`) and set baud rate to **`115200`**.
   - **Over Telemetry Radio (`TELEM1`):** Select the Ground Telemetry USB dongle's `COM` port and set baud rate to **`57600`**.
4. Click **Connect** and wait for parameters to finish downloading.

| Windows Device Manager + Telemetry COM Selection | Manual USB COM Port Dropdown (Avoid `AUTO`) |
| :---: | :---: |
| ![Device Manager and Mission Planner COM Port](./images/calibration/cal_02_telem_devmgr_and_mp_port.jpg) | ![Mission Planner COM Port and 115200 Baud Selection](./images/calibration/cal_02_connect_com_port_mp.png) |
| *Image Ref:* `./images/calibration/cal_02_telem_devmgr_and_mp_port.jpg` — [ArduPilot SiK Telemetry Docs](https://ardupilot.org/copter/docs/common-sik-telemetry-radio.html) | *Image Ref:* `./images/calibration/cal_02_connect_com_port_mp.png` — [ArduPilot Connect with MP Docs](https://ardupilot.org/planner/docs/common-loading-firmware-onto-pixhawk.html) |

---

## Step 3: Frame Type Configuration (`Quad X`)

1. Navigate to **Setup → Mandatory Hardware → Frame Type**.
2. Under **Frame Class**, select **Quad** (`FRAME_CLASS = 1`).
3. Under **Frame Type**, select **X** (`FRAME_TYPE = 1`).

![Mission Planner Frame Type Selection](./images/calibration/cal_03_frame_type_quad_x.jpg)
*Image Ref:* `./images/calibration/cal_03_frame_type_quad_x.jpg` — [ArduPilot Frame Type Configuration](https://ardupilot.org/copter/docs/frame-type-configuration.html)

---

## Step 4: Accelerometer & Level Calibration

1. Navigate to **Setup → Mandatory Hardware → Accel Calibration**.
2. Click **Calibrate Accel** and hold the quadcopter completely still in each of the 6 prompted orientations (**Level**, **Left side**, **Right side**, **Nose down**, **Nose up**, **Back side**), pressing a key or clicking **Click when Done** at each step.
3. Once **Calibration successful** appears, place the quadcopter on a verified flat surface and click **Calibrate Level**.

| Mission Planner Accel Calibration Screen | 6-Position Orientation Guide | Calibration Complete |
| :---: | :---: | :---: |
| ![Mission Planner Accel Calibration](./images/calibration/cal_04_accel_calibration_mp.png) | ![ArduCopter 6-Position Accelerometer Orientations](./images/calibration/cal_04_accel_positions_guide.jpg) | ![Mission Planner Accel Calibration Success](./images/calibration/cal_04_accel_calibration_success.png) |
| *Image Ref:* `./images/calibration/cal_04_accel_calibration_mp.png` — [ArduPilot Accel Calibration](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html) | *Image Ref:* `./images/calibration/cal_04_accel_positions_guide.jpg` — [ArduPilot Accel Calibration](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html) | *Image Ref:* `./images/calibration/cal_04_accel_calibration_success.png` — [ArduPilot Accel Calibration](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html) |

---

## Step 5: Compass Calibration (Onboard Mag Calibration)

1. Move away from metal desks, laptops, and power supplies (ideally outdoors with a 3D GPS fix).
2. Navigate to **Setup → Mandatory Hardware → Compass**.
3. Verify your external mast-mounted compass on `GPS1` is **Priority 1** and marked **External**.
4. Under **Onboard Mag Calibration**, click **Start** and smoothly rotate the drone through all 3 axes (pitch, roll, yaw) until the progress bars reach **100%** and you hear three rising confirmation tones.
5. Click **Accept / OK** and **reboot** the Pixhawk 6C when prompted.
   - *(Tip: If you get `Inconsistent Compasses` pre-arm errors indoors, uncheck internal compasses temporarily or recalibrate outdoors away from steel rebar.)*

![Mission Planner Onboard Compass Calibration](./images/calibration/cal_05_compass_onboard_mp.png)
*Image Ref:* `./images/calibration/cal_05_compass_onboard_mp.png` — [ArduPilot Compass Calibration in Mission Planner](https://ardupilot.org/copter/docs/common-compass-calibration-in-mission-planner.html)

---

## Step 6: Radio Calibration (FlySky FS-iA6B PPM on `PPM/SBUS RC`)

1. Power on your FlySky FS-i6 / FS-i6X transmitter (verify **System → RX Setup → Output mode = `PPM`**).
2. Navigate to **Setup → Mandatory Hardware → Radio Calibration** and confirm the green bars respond to:
   - `CH1`: Roll | `CH2`: Pitch | `CH3`: Throttle | `CH4`: Yaw | `CH5`: `SwC` | `CH6`: `SwA`.
3. Click **Calibrate Radio**, move all sticks and both switches (`SwC`, `SwA`) to their physical extremes so the red min/max markers record the full `~1000–2000` µs range.
4. Center the Roll, Pitch, and Yaw sticks, place **Throttle at minimum (bottom)**, and click **Click when Done** → **OK**.

| Live RC Bars Before Calibration | Recording Stick & Switch Extremes (`Click when Done`) |
| :---: | :---: |
| ![Mission Planner Radio Calibration Screen](./images/calibration/cal_06_radio_calibration_mp.png) | ![Mission Planner Radio Calibration Extremes](./images/calibration/cal_06_radio_calibration_done.jpg) |
| *Image Ref:* `./images/calibration/cal_06_radio_calibration_mp.png` — [ArduPilot Radio Control Calibration](https://ardupilot.org/copter/docs/common-radio-control-calibration.html) | *Image Ref:* `./images/calibration/cal_06_radio_calibration_done.jpg` — [ArduPilot Radio Control Calibration](https://ardupilot.org/copter/docs/common-radio-control-calibration.html) |

---

## Step 7: Flight Modes, Arming Switch, Failsafe & Full Parameter List

### A. Flight Mode 3-Position Switch (`SwC` → Channel 5)
1. **On FlySky FS-i6 / FS-i6X:** `Menu → Functions setup → Aux. channels → Channel 5 = SwC`.
2. **In Mission Planner:** Open **Setup → Mandatory Hardware → Flight Modes**:
   - Confirm **`FLTMODE_CH = 5`**.
   - Flip `SwC` through all 3 positions and verify the green highlight jumps between **Flight Mode 1**, **Flight Mode 4**, and **Flight Mode 6**.
   - Assign **Flight Mode 1 = `Stabilize`**, **Flight Mode 4 = `AltHold`**, **Flight Mode 6 = `Loiter`**, then click **Save Modes**.

![Mission Planner Flight Modes Screen](./images/calibration/cal_07_flight_modes_mp.png)
*Image Ref:* `./images/calibration/cal_07_flight_modes_mp.png` — [ArduPilot RC Transmitter Flight Mode Configuration](https://ardupilot.org/copter/docs/common-rc-transmitter-flight-mode-configuration.html)

### B. Core RC, ESC, Safety & Arming Switch Parameters (`CONFIG → Full Parameter List`)

Open **CONFIG → Full Parameter List**, search for and set each parameter below, click **Write Params**, and reboot the Pixhawk 6C:

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **`RC_PROTOCOLS`** | `1` *(All)* or `2` *(PPM)* | Decodes FlySky PPM input on the **`PPM/SBUS RC`** port |
| **`BRD_SAFETY_DEFLT`** | `0` | Disables physical safety switch lock (standalone GPS has no button) |
| **`MOT_PWM_TYPE`** | `0` | Normal PWM output required for Readytosky 40A ESCs on `I/O PWM OUT 1–4` |
| **`FLTMODE_CH`** | `5` | Assigns Channel 5 (`SwC`) as the Flight Mode switch |
| **`RC6_OPTION`** | `153` | Assigns Channel 6 (`SwA`) as **Arm/Disarm** toggle (`Aux. channels → Channel 6 = SwA` on TX) |
| **`FS_THR_ENABLE`** | `1` | Enables Radio Throttle Failsafe (RTL on TX signal loss) |
| **`FS_THR_VALUE`** | `975` | Triggers failsafe when Channel 3 Throttle drops below `975` µs |
| **`RCMAP_ROLL / PITCH / THROTTLE / YAW`** | `1 / 2 / 3 / 4` | Standard FlySky AETR channel mapping |

![Mission Planner Full Parameter List](./images/calibration/cal_07_full_parameter_list_mp.png)
*Image Ref:* `./images/calibration/cal_07_full_parameter_list_mp.png` — [ArduPilot Mission Planner Configuration & Tuning](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html)

### C. Radio Throttle Failsafe Setup (Required for FlySky PPM)
Because analog PPM does not transmit a digital link-loss flag, you must configure the transmitter's hardware failsafe so the receiver drops Throttle below `975` µs if signal is lost:

1. **On FlySky FS-i6 / FS-i6X:** `System → RX Setup → Failsafe` → enable **Channel 3 (Throttle)** and set it to **`0%` / `-100%`** (outputs `< 975` µs, e.g., `950` µs on TX power-off).
2. **In Mission Planner:** Open **Setup → Mandatory Hardware → FailSafe**, select **`Enabled always RTL`** (`FS_THR_ENABLE = 1`), and set **`FS Pwm = 975`**.

![Mission Planner Radio Failsafe Screen](./images/calibration/cal_07_radio_failsafe_mp.png)
*Image Ref:* `./images/calibration/cal_07_radio_failsafe_mp.png` — [ArduPilot Radio Failsafe Documentation](https://ardupilot.org/copter/docs/radio-failsafe.html)

---

## Troubleshooting & Software Issues Faced

### Issue 1: `Connect Failed` / `Timeout waiting autoscan/no mavlink device connected`

![Real Error Screenshot - Timeout Waiting Autoscan](./images/troubleshooting/err_01_timeout_autoscan.png)
*Image Ref:* `./images/troubleshooting/err_01_timeout_autoscan.png` (Actual Mission Planner error capture)

- **Symptom:** Immediately after flashing `Pixhawk6C`, clicking **Connect** fails with `Timeout waiting autoscan/no mavlink device connected`.
- **Root Cause:** After rebooting from bootloader mode, Windows assigns two new COM ports (`MAVLink` + `SLCAN`), and Mission Planner's `AUTO` scan or old `9600` baud rate misses the MAVLink heartbeat.
- **Fix:**
  1. Unplug USB and LiPo for 5 seconds, then reconnect USB directly to the PC.
  2. Open **Device Manager → Ports (COM & LPT)** and find the lower-numbered `USB Serial Device (COMx)` for Pixhawk 6C.
  3. Select that exact **`COMx`** manually in Mission Planner (never `AUTO`), set **`115200`** baud (or `57600` for Telemetry), and click **Connect**.

### Issue 2: `WinIOError: The semaphore timeout period has expired`
```text
The semaphore timeout period has expired.
   at System.IO.Ports.InternalResources.WinIOError(Int32 errorCode, String str)
   at MissionPlanner.Comms.WinSerialPort.Open()
```
- **Symptom:** Clicking **Connect** hangs for several seconds and crashes with a .NET `WinSerialPort.Open()` semaphore timeout exception.
- **Root Cause:**
  1. Mission Planner's `AUTO` scan tried to open a stalled Windows virtual Bluetooth serial port (e.g., `Standard Serial over Bluetooth link COM1`).
  2. Or peripheral current draw (GPS + Telemetry + Receiver) browned out a weak USB port during first boot, hanging the STM32 USB CDC driver.
- **Fix:**
  1. Use a rear motherboard USB port with a short, data-rated USB-C cable (temporarily unplug peripherals if USB power is weak).
  2. Always select the exact Pixhawk MAVLink `COM` port manually—never use `AUTO`.
  3. Close competing GCS apps (QGroundControl, Betaflight, Arduino IDE) that lock serial ports.

### Issue 3: Wrong Firmware Platform Target Chosen
- **Symptom:** Board stays stuck in `STM32 BOOTLOADER` or fails to spin PWM ESCs after flashing.
- **Root Cause:** Flashing an incompatible target or selecting `Pixhawk6C-bdshot` when ESCs are standard PWM on `I/O PWM OUT 1–4`.
- **Fix:** Reflash and explicitly select **`Pixhawk6C`** in the Platform dialog.

---

[← Previous: 01 — Hardware Connections](./01_Hardware_Connections.md) | [Table of Contents](./README.md) | [Next: 03 — Testing & Arming Setup →](./03_Testing_and_Arming_Setup.md)
