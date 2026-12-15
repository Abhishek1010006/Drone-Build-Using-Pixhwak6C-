# 02 — Firmware Installation & Mission Planner Configuration

[← Previous: 01 — Hardware Connections](./01_Hardware_Connections.md) | [Table of Contents](./README.md) | [Next: 03 — Testing & Arming Setup →](./03_Testing_and_Arming_Setup.md)

This guide walks through every software step in **Mission Planner** using **real Mission Planner screenshots** (local build captures + official images from [ArduPilot Docs](https://ardupilot.org/copter/)): flashing ArduCopter onto the **Pixhawk 6C**, understanding **Pixhawk 6C & RGB LED status colors** at every powered step, selecting the right Windows COM port, running mandatory calibrations, configuring **`RC_PROTOCOLS = 6` (PPM + i-BUS)**, **`RC5_OPTION = 153` (Channel 5 Arm/Disarm)** in **User Params**, Flight Modes, and Radio Failsafe.

---

## Powered Status Guide: Pixhawk 6C & RGB LED Color Reference

Once the Pixhawk 6C is powered via USB or `POWER1`, two sets of LEDs report board health:
1. **Pixhawk 6C Top Case LEDs (`I/O` Left & `FMU` Right):**
   - **`PWR` (Solid Green):** Clean `5V` power to the `I/O` and `FMU` processors.
   - **`B/E` (Bootloader / Error — Amber/Red):** Flashes rapidly during firmware upload (`STM32 BOOTLOADER`); stays off in normal operation.
   - **`ACT` (Flashing Blue):** Normal processor heartbeat / SD card & firmware activity.
2. **External RGB Status LED (on `GPS1` / I2C):**

| RGB LED Pattern | Visual Preview | Meaning | Action / Step Context |
| :--- | :---: | :--- | :--- |
| **Red & Blue Alternating** | ![Initializing LED](./images/leds/rgb_initializing.gif) | **Booting / Gyro Calibration** | Hold drone completely still during initial power-up (`Step 2`). |
| **Flashing Blue** | ![Flashing Blue LED](./images/leds/rgb_bad_gps.gif) | **Disarmed, No 3D GPS Lock** | Normal indoors during `Frame`, `Accel`, `Radio`, and `User Params` setup. |
| **Flashing Green** | ![Flashing Green LED](./images/leds/rgb_good_gps.gif) | **Disarmed, 3D GPS Lock Ready** | Outdoors with good GPS fix; ready to arm (`Step 4` in Guide 03). |
| **Double-Flashing Yellow** | ![Pre-Arm Fail LED](./images/leds/rgb_prearmfail.gif) | **Pre-Arm Check Failed** | Check `DATA → Messages` in Mission Planner for exact `PreArm:` reason. |
| **Single-Flashing Yellow** | ![Radio Failsafe LED](./images/leds/rgb_controlfs.gif) | **Radio Throttle Failsafe** | TX off or signal lost (`FS_THR_VALUE` triggered). |
| **Yellow + Beep (Batt FS)** | ![Battery Failsafe LED](./images/leds/rgb_battfs.gif) | **Low Battery Failsafe** | LiPo voltage dropped below threshold; land immediately. |
| **Solid Blue** | ![Solid Blue Armed No GPS](./images/leds/rgb_armed_nogps.gif) | **ARMED (No GPS Lock)** | Motors live in `Stabilize` / `AltHold` indoors (props off!). |
| **Solid Green** | ![Solid Green Armed GPS](./images/leds/rgb_armed.gif) | **ARMED (3D GPS Lock)** | Motors live outdoors; ready for `Loiter` / `RTL` flight. |

*Image Ref:* `./images/leds/rgb_*.gif` — [ArduPilot Pixhawk LEDs Meaning](https://ardupilot.org/copter/docs/common-leds-pixhawk.html)

---

## Step 1: Flash ArduCopter Firmware (`Pixhawk6C`)

> **LED Behavior While Powered:** `I/O` and `FMU` **`PWR`** LEDs glow solid green; **`B/E`** flashes rapidly while bootloader erases and writes flash, then **`ACT`** blinks blue with the startup tone.

1. Disconnect the LiPo battery and unplug the Pixhawk 6C USB cable.
2. Open **Mission Planner → Setup → Install Firmware**.
3. Click the **Copter** icon (e.g., `ArduCopter V4.7.3 OFFICIAL`).
4. When prompted, plug the Pixhawk 6C directly into a rear motherboard USB port (avoid unpowered USB hubs).
5. When the **Platform** selection dialog appears (`More than one choice exists`), select:
   - **`Pixhawk6C`** *(Select this)*: Standard build for Readytosky 40A PWM ESCs connected to `I/O PWM OUT (Main 1–4)`.
   - **`Pixhawk6C-bdshot`**: Only for Bidirectional DShot ESCs wired to `FMU PWM OUT (AUX)`.
   - **`Ignore`**: Only when flashing a custom `.apj` file for another STM32H743 target.
6. Click **Upload Firmware** and wait until Mission Planner prints **Done**.

![Real Mission Planner Firmware Platform Selection](./images/calibration/cal_01_install_firmware_pixhawk6c.png)
*Image Ref:* `./images/calibration/cal_01_install_firmware_pixhawk6c.png` (Actual Mission Planner 1.3.82 capture; official docs: [Loading Firmware onto Pixhawk](https://ardupilot.org/planner/docs/common-loading-firmware-onto-pixhawk.html))

---

## Step 2: Connect to Mission Planner (Check Device Manager — Avoid `AUTO`)

> **LED Behavior While Powered:** RGB LED alternates **Red/Blue** for 3–5 seconds during gyro calibration, then switches to **Flashing Blue** (indoors, no GPS lock).

After flashing, Windows creates **two** virtual COM ports for the Pixhawk 6C:
- **Port 1 (Lower COM number):** **MAVLink** (use this port).
- **Port 2 (Higher COM number):** **SLCAN** (CAN bus debugging — do not select).

1. Unplug and replug the USB cable (wait 5 seconds).
2. Press `Win + X` → **Device Manager → Ports (COM & LPT)** and note the assigned `COM` port.
3. In Mission Planner's top-right dropdown:
   - **Over USB:** Select that exact **`COMx`** port manually (never `AUTO`) and set baud rate to **`115200`**.
   - **Over Telemetry Radio (`TELEM1`):** Select the Ground Telemetry USB dongle's `COM` port and set baud rate to **`57600`**.
4. Click **Connect** and wait for parameters to download.

| Windows Device Manager + Telemetry COM Selection | Manual USB COM Port Dropdown (Avoid `AUTO`) |
| :---: | :---: |
| ![Device Manager and Mission Planner COM Port](./images/calibration/cal_02_telem_devmgr_and_mp_port.jpg) | ![Mission Planner COM Port and 115200 Baud Selection](./images/calibration/cal_02_connect_com_port_mp.png) |
| *Image Ref:* `./images/calibration/cal_02_telem_devmgr_and_mp_port.jpg` — [ArduPilot SiK Telemetry Docs](https://ardupilot.org/copter/docs/common-sik-telemetry-radio.html) | *Image Ref:* `./images/calibration/cal_02_connect_com_port_mp.png` — [ArduPilot Connect with MP Docs](https://ardupilot.org/planner/docs/common-loading-firmware-onto-pixhawk.html) |

---

## Step 3: Frame Type Configuration (`Quad X`)

> **LED Behavior While Powered:** **Flashing Blue** (disarmed, awaiting sensor calibrations).

1. Navigate to **Setup → Mandatory Hardware → Frame Type**.
2. Under **Frame Class**, select **Quad** (`FRAME_CLASS = 1`).
3. Under **Frame Type**, select **X** (`FRAME_TYPE = 1`).

![Mission Planner Frame Type Selection](./images/calibration/cal_03_frame_type_quad_x.jpg)
*Image Ref:* `./images/calibration/cal_03_frame_type_quad_x.jpg` — [ArduPilot Frame Type Configuration](https://ardupilot.org/copter/docs/frame-type-configuration.html)

---

## Step 4: Accelerometer & Level Calibration

> **LED Behavior While Powered:** **Flashing Blue** while sampling each orientation; single confirmation chime on completion.

1. Navigate to **Setup → Mandatory Hardware → Accel Calibration**.
2. Click **Calibrate Accel** and hold the quadcopter completely still in all 6 prompted orientations (**Level**, **Left side**, **Right side**, **Nose down**, **Nose up**, **Back side**), pressing a key or clicking **Click when Done** at each step.
3. Once **Calibration successful** appears, place the quadcopter on a flat surface and click **Calibrate Level**.

| Mission Planner Accel Calibration Screen | 6-Position Orientation Guide | Calibration Complete |
| :---: | :---: | :---: |
| ![Mission Planner Accel Calibration](./images/calibration/cal_04_accel_calibration_mp.png) | ![ArduCopter 6-Position Accelerometer Orientations](./images/calibration/cal_04_accel_positions_guide.jpg) | ![Mission Planner Accel Calibration Success](./images/calibration/cal_04_accel_calibration_success.png) |
| *Image Ref:* `./images/calibration/cal_04_accel_calibration_mp.png` — [ArduPilot Accel Calibration](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html) | *Image Ref:* `./images/calibration/cal_04_accel_positions_guide.jpg` — [ArduPilot Accel Calibration](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html) | *Image Ref:* `./images/calibration/cal_04_accel_calibration_success.png` — [ArduPilot Accel Calibration](https://ardupilot.org/copter/docs/common-accelerometer-calibration.html) |

---

## Step 5: Compass Calibration (Onboard Mag Calibration)

> **LED Behavior While Powered:** **Flashing Cyan/Blue** during magnetometer sampling, followed by three rising confirmation tones when `100%` is reached.

1. Move away from metal desks, laptops, and power supplies (ideally outdoors).
2. Navigate to **Setup → Mandatory Hardware → Compass**.
3. Verify your external mast-mounted compass on `GPS1` is **Priority 1** and marked **External**.
4. Under **Onboard Mag Calibration**, click **Start** and smoothly rotate the drone through all 3 axes (pitch, roll, yaw) until the progress bars reach **100%**.
5. Click **Accept / OK** and **reboot** the Pixhawk 6C when prompted.

![Mission Planner Onboard Compass Calibration](./images/calibration/cal_05_compass_onboard_mp.png)
*Image Ref:* `./images/calibration/cal_05_compass_onboard_mp.png` — [ArduPilot Compass Calibration in Mission Planner](https://ardupilot.org/copter/docs/common-compass-calibration-in-mission-planner.html)

---

## Step 6: Radio Calibration (FlySky FS-iA6B PPM on `PPM/SBUS RC`)

> **LED Behavior While Powered:** **Flashing Blue** on Pixhawk (if TX is off and failsafe triggers, RGB flashes **Single Yellow** until TX is powered ON and receiver LED turns solid red).

1. Power on your bound FlySky FS-i6 / FS-i6X transmitter (**System → RX Setup → Output mode = `PPM`**).
2. Navigate to **Setup → Mandatory Hardware → Radio Calibration** and confirm the green bars respond to:
   - `CH1`: Roll | `CH2`: Pitch | `CH3`: Throttle | `CH4`: Yaw | `CH5`: `SwA` (or `SwC`) | `CH6`: `SwC` (or `SwA`).
3. Click **Calibrate Radio**, move all sticks and switches to their physical extremes (`~1000–2000` µs; high switch value must exceed `1800` µs).
4. Center Roll, Pitch, and Yaw, set **Throttle to minimum (bottom)**, and click **Click when Done** → **OK**.

| Live RC Bars Before Calibration | Recording Stick & Switch Extremes (`Click when Done`) |
| :---: | :---: |
| ![Mission Planner Radio Calibration Screen](./images/calibration/cal_06_radio_calibration_mp.png) | ![Mission Planner Radio Calibration Extremes](./images/calibration/cal_06_radio_calibration_done.jpg) |
| *Image Ref:* `./images/calibration/cal_06_radio_calibration_mp.png` — [ArduPilot Radio Control Calibration](https://ardupilot.org/copter/docs/common-radio-control-calibration.html) | *Image Ref:* `./images/calibration/cal_06_radio_calibration_done.jpg` — [ArduPilot Radio Control Calibration](https://ardupilot.org/copter/docs/common-radio-control-calibration.html) |

---

## Step 7: `CONFIG` Tab — `RC_PROTOCOLS = 6`, Channel 5 Arm/Disarm (`User Params`), Flight Modes & Failsafe

> **LED Behavior While Powered:** **Flashing Blue** (or **Double-Flashing Yellow** if `PreArm:` checks still detect missing GPS/safety/failsafe before writing parameters). After clicking **Write Params** and rebooting, LED returns to **Flashing Blue** (indoors) or **Flashing Green** (outdoors with 3D GPS fix).

### A. Step-by-Step: Move Flight Modes to Channel 6 & Add Channel 5 (`RC5_OPTION`) Arm/Disarm via `User Params`

By default, ArduCopter assigns **Channel 5** to Flight Modes (`FLTMODE_CH = 5`), so **`CONFIG → User Params`** only lists **`RC6_OPTION` through `RC14_OPTION`**. Follow these exact steps to move Flight Modes to **Channel 6** (`SwC`) and add **Channel 5 (`SwA`)** as your **Arm/Disarm** switch:

1. **On FlySky FS-i6 / FS-i6X Transmitter:**
   - Open `Menu → Functions setup → Aux. channels`:
     - **`Channel 5 = SwA`** *(2-position Arm / Disarm switch)*
     - **`Channel 6 = SwC`** *(3-position Flight Mode switch)*
2. **In Mission Planner (`CONFIG → Full Parameter List`):**
   - Set **`RC_PROTOCOLS = 6`** (`Bit 1 [2 = PPM] + Bit 2 [4 = IBUS] = 6` — dedicated to FlySky PPM/i-BUS).
   - Change **`FLTMODE_CH = 6`** *(moves Flight Modes from Channel 5 to Channel 6)*.
   - Also confirm:
     - **`BRD_SAFETY_DEFLT = 0`** *(disables physical safety switch requirement)*
     - **`MOT_PWM_TYPE = 0`** *(Normal PWM for Readytosky 40A ESCs)*
     - **`FS_THR_ENABLE = 1`** and **`FS_THR_VALUE = 975`** *(Throttle Failsafe)*
     - **`RCMAP_ROLL / PITCH / THROTTLE / YAW = 1 / 2 / 3 / 4`** *(AETR)*
   - Click **Write Params**.
3. **Configure Flight Modes on Channel 6 (`CONFIG → Flight Modes` or `SETUP → Flight Modes`):**
   - Confirm **`Current PWM:`** now reads **`6: ...`** instead of `5: 0` when flipping `SwC`.
   - Assign **Flight Mode 1 = `Stabilize`**, **Flight Mode 4 = `AltHold`**, **Flight Mode 6 = `Loiter`**, then click **Save Modes**.
4. **Add `RC5_OPTION` in `CONFIG → User Params` using `Modify`:**
   - Open **CONFIG → User Params** (notice only `RC6_OPTION`–`RC14_OPTION` appear initially).
   - Click the green **`Modify`** button at the top.
   - In the **`Params` (`Enter Param Names`)** popup box, add **`RC5_OPTION`** at the front of the comma-separated list:
     ```text
     RC5_OPTION,RC6_OPTION,RC7_OPTION,RC8_OPTION,RC9_OPTION,RC10_OPTION,RC11_OPTION,RC12_OPTION,RC13_OPTION,RC14_OPTION
     ```
   - Click **OK**. `RC5_OPTION` now appears in the **User Params** dropdown list!
5. **Assign `ArmDisarm` (`153`) to Channel 5 (`RC5_OPTION`):**
   - In **CONFIG → User Params**, set **`RC5_OPTION`** dropdown to **`ArmDisarm`** (parameter value **`153`**).
   - Ensure **`RC6_OPTION`** is set to **`Do Nothing`** (`0`), since Channel 6 is now used by Flight Modes (`FLTMODE_CH = 6`).
   - Click **Write Params** (or save in Full Parameter List) and **reboot** the Pixhawk 6C.

| 1. `CONFIG → Full Parameter List` (`FLTMODE_CH = 6`, `RC_PROTOCOLS = 6`) | 2. `CONFIG → Flight Modes` (`Current PWM` switches from `5` to `6`) | 3. `CONFIG → User Params` (Click `Modify` to add `RC5_OPTION`) |
| :---: | :---: | :---: |
| ![Mission Planner Full Parameter List](./images/calibration/cal_07_full_parameter_list_mp.png) | ![Mission Planner CONFIG Flight Modes Screen](./images/calibration/cal_07_config_flight_modes_ch_mp.png) | ![Mission Planner User Params Modify Button](./images/calibration/cal_07_user_params_modify_mp.jpg) |
| *Image Ref:* `./images/calibration/cal_07_full_parameter_list_mp.png` — [ArduPilot MP Config](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html) | *Image Ref:* `./images/calibration/cal_07_config_flight_modes_ch_mp.png` — [ArduPilot MP Config](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html) | *Image Ref:* `./images/calibration/cal_07_user_params_modify_mp.jpg` (Mission Planner `CONFIG → User Params` capture) |

### Summary of Core `CONFIG` Parameters

| Parameter | Value | Where Set | Purpose |
| :--- | :---: | :--- | :--- |
| **`RC_PROTOCOLS`** | **`6`** | `Full Parameter List` | Bitmask `2 (PPM) + 4 (IBUS)` — dedicated to FlySky PPM/i-BUS |
| **`FLTMODE_CH`** | **`6`** | `Full Parameter List` | Moves Flight Modes from CH5 to **Channel 6 (`SwC`)** |
| **`RC5_OPTION`** | **`153`** | `User Params` *(via `Modify`)* | Assigns **Channel 5 (`SwA`)** as **`ArmDisarm`** |
| **`RC6_OPTION`** | **`0`** | `User Params` | **`Do Nothing`** (keeps CH6 dedicated solely to Flight Modes) |
| **`BRD_SAFETY_DEFLT`** | `0` | `Full Parameter List` | Disables physical safety switch lock (standalone GPS has no button) |
| **`MOT_PWM_TYPE`** | `0` | `Full Parameter List` | Normal PWM output required for Readytosky 40A ESCs on `I/O PWM OUT 1–4` |
| **`FS_THR_ENABLE`** | `1` | `Full Parameter List` | Enables Radio Throttle Failsafe (RTL on TX signal loss) |
| **`FS_THR_VALUE`** | `975` | `Full Parameter List` | Triggers failsafe when Channel 3 Throttle drops below `975` µs |

### B. Verify Switch Extremes & Flight Modes (`Setup → Mandatory Hardware`)
1. Open **Setup → Mandatory Hardware → Radio Calibration** and flip **`SwA` (CH5)** Down—verify **Radio 5** exceeds **`1800` µs** (`~2000` µs).
2. Open **Setup → Mandatory Hardware → Flight Modes**, flip **`SwC` (CH6)** through its 3 positions, and confirm **Mode 1 (`Stabilize`)**, **Mode 4 (`AltHold`)**, and **Mode 6 (`Loiter`)** highlight cleanly, then click **Save Modes**.

| Verify Switch Exceeds `1800` µs (`Radio Calibration`) | Flight Modes Screen (`Save Modes`) |
| :---: | :---: |
| ![Mission Planner Auxiliary Switch Check](./images/calibration/cal_07_aux_switch_check_mp.png) | ![Mission Planner Flight Modes Screen](./images/calibration/cal_07_flight_modes_mp.png) |
| *Image Ref:* `./images/calibration/cal_07_aux_switch_check_mp.png` — [ArduPilot Auxiliary Functions](https://ardupilot.org/copter/docs/common-auxiliary-functions.html) | *Image Ref:* `./images/calibration/cal_07_flight_modes_mp.png` — [ArduPilot Flight Mode Setup](https://ardupilot.org/copter/docs/common-rc-transmitter-flight-mode-configuration.html) |

### C. Radio Throttle Failsafe Setup (Required for FlySky PPM)
Because analog PPM does not transmit a digital link-loss flag, configure the transmitter hardware failsafe:
1. **On FlySky FS-i6 / FS-i6X:** `System → RX Setup → Failsafe` → enable **Channel 3 (Throttle)** and set to **`0%` / `-100%`** (outputs `< 975` µs on TX power-off).
2. **In Mission Planner (`Setup → Mandatory Hardware → FailSafe`):** Select **`Enabled always RTL`** (`FS_THR_ENABLE = 1`) and set **`FS Pwm = 975`**.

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
