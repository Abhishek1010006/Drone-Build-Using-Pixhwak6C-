# 03 — ESC Calibration, Motor Testing & Arming Setup

[← Previous: 02 — Firmware & Configuration](./02_Firmware_and_Configuration.md) | [Table of Contents](./README.md) | [Next: 04 — Thrust & Payload Analysis →](./Thrust_and_Payload_Analysis.md)

This guide covers verifying **Servo Output** signals, calibrating the **Readytosky 40A ESCs** (over USB or wireless Telemetry), running props-off **Motor Test** to verify **EMAX MT2213 935KV** Quad-X order & spin directions, configuring **Channel 5 Arm/Disarm (`RC5_OPTION = 153`)** with **`RC_PROTOCOLS = 6`** in **User Params**, interpreting **LED colors** at every powered stage, and resolving bench errors.

> **CRITICAL SAFETY WARNING:** **REMOVE ALL PROPELLERS** from all 4 motors before connecting a LiPo battery for ESC calibration, Motor Test, or bench arming checks.

![Official ArduPilot Remove Propellers Banner](./images/calibration/cal_10_remove_props_warning.png)
*Image Ref:* `./images/calibration/cal_10_remove_props_warning.png` — [ArduPilot ESC Calibration Safety Warning](https://ardupilot.org/copter/docs/esc-calibration.html)

---

## Step 1: Verify Servo Output & ESC Protocol (`MOT_PWM_TYPE = 0`)

> **LED Behavior While Powered:** **`PWR`** green on `I/O` & `FMU`; **`ACT`** blinking blue; external RGB LED **Flashing Blue** (disarmed, no GPS indoors).

1. Connect to Mission Planner (USB `115200` baud or Telemetry `57600` baud) with **all propellers removed**.
2. Open **CONFIG → Full Parameter List** and verify:
   - **`MOT_PWM_TYPE = 0`** *(Normal PWM — required because `I/O PWM OUT` Main 1–4 does not output DShot by default)*.
   - **`ESC_CALIBRATION = 0`** *(Normal flight mode — never leave at `2` or `3`)*.
   - **`BRD_SAFETY_DEFLT = 0`** *(when using a standalone GPS without a physical safety button)*.
3. Open **Setup → Mandatory Hardware → Servo Output** and verify:
   - Channels **1, 2, 3, 4** are mapped to **`Motor1`**, **`Motor2`**, **`Motor3`**, **`Motor4`**.
   - Live disarmed output bars sit cleanly at **`1000` µs**.

![Real Mission Planner Servo Output 1000us](./images/calibration/cal_08_servo_output_1000us.png)
*Image Ref:* `./images/calibration/cal_08_servo_output_1000us.png` (Actual Mission Planner 1.3.82 Servo Output capture on ArduCopter V4.7.3)

---

## Step 2: Semi-Automatic ESC Calibration (USB or Wireless Telemetry)

> **LED Behavior While Powered:** On LiPo power-up with `ESC_CALIBRATION = 3`, Pixhawk's main RGB LED flashes **Red / Blue / Yellow** together while sending `2000` µs → `1000` µs endpoints; after final reboot, RGB returns to **Flashing Blue** (or **Flashing Green** outdoors).

Perform this once so all four **Readytosky 40A ESCs** learn the Pixhawk 6C's exact `1000–2000` µs throttle endpoints.

1. Confirm **all propellers are removed**.
2. With Mission Planner connected (via **Telemetry `57600` baud** with LiPo plugged in, or via **USB**):
   - Go to **Setup → Mandatory Hardware → ESC Calibration**.
   - Confirm **ESC Type** is **`Normal`** (`MOT_PWM_TYPE = 0`).
   - Click the green **Calibrate ESCs** button (this sets `ESC_CALIBRATION = 3` for the next power cycle).
3. **Power-Cycle the LiPo Battery:**
   - Unplug the LiPo battery (and USB if connected) and wait **5 seconds**. *(Your wireless telemetry link will drop temporarily—this is normal.)*
   - Plug the LiPo battery back in.
   - Watch the Pixhawk main LED flash **Red / Blue / Yellow** together:
     - If you have a physical safety switch, press and hold it until solid red.
     - With `BRD_SAFETY_DEFLT = 0`, the Pixhawk automatically sends max throttle (`2000` µs) then drops to min throttle (`1000` µs).
   - Listen for the ESC **high-throttle beep** followed immediately by the **low-throttle arming chime**.
4. **Final Reboot:**
   - Unplug the LiPo battery for 5 seconds, then plug it back in normally.
   - Wait for Telemetry to reconnect and confirm all 4 motors stay silent (`ESC_CALIBRATION` automatically resets to `0`).

![Real Mission Planner ESC Calibration Screen](./images/calibration/cal_09_esc_calibration_mp.png)
*Image Ref:* `./images/calibration/cal_09_esc_calibration_mp.png` (Actual Mission Planner 1.3.82 ESC Calibration capture; official guide: [ArduPilot ESC Calibration](https://ardupilot.org/copter/docs/esc-calibration.html))

---

## Step 3: Bench Motor Test & Quad-X Spin Direction Check

> **LED Behavior While Powered:** **Flashing Blue** (motors remain disarmed while Mission Planner spins one motor at a time via MAVLink).

> **Important Distinction (Numbers vs. Letters):** ArduCopter uses **numbers (1–4)** for physical `I/O PWM OUT` pins, and **letters (A–D)** in Mission Planner's **Motor Test**—which always steps **clockwise around the frame starting from Front-Right**. Because `Main 1–4` are wired diagonally (`1=FR`, `2=RL`, `3=FL`, `4=RR`), the test buttons map as shown below.

1. Ensure **all propellers are removed** and the **LiPo battery is connected** (USB power alone cannot spin brushless motors).
2. Scroll down the left sidebar to **Setup → Optional Hardware → Motor Test**.
3. Set **Throttle % = `5%` to `8%`** and **Duration = `2` seconds**.
4. Click **Test motor A**, **B**, **C**, and **D** one at a time and verify both **physical location** and **spin direction**:

| Motor Test Button | Pixhawk Output Pin | Quad-X Position | Required Spin Direction |
| :--- | :--- | :--- | :--- |
| **Test motor A** | `I/O PWM OUT` **Main 1** | **Front-Right** | **Counter-Clockwise (CCW)** |
| **Test motor B** | `I/O PWM OUT` **Main 4** | **Rear-Right** | **Clockwise (CW)** |
| **Test motor C** | `I/O PWM OUT` **Main 2** | **Rear-Left** | **Counter-Clockwise (CCW)** |
| **Test motor D** | `I/O PWM OUT` **Main 3** | **Front-Left** | **Clockwise (CW)** |

5. **Reversing a Wrong-Direction Motor:** Unplug the LiPo battery, swap **any two** of the three phase wires between that EMAX MT2213 935KV motor and its Readytosky 40A ESC, and re-test.

| Mission Planner Motor Test Screen | Official Quad-X Motor Order (1–4 & A–D) | Propeller Spin Direction Reference |
| :---: | :---: | :---: |
| ![Mission Planner Motor Test Buttons](./images/calibration/cal_10_motor_test_mp.png) | ![Official ArduPilot Quad-X Motor Order Diagram](./images/calibration/cal_10_quad_x_motor_order.svg) | ![Official CW and CCW Propeller Direction](./images/calibration/cal_10_prop_spin_direction.png) |
| *Image Ref:* `./images/calibration/cal_10_motor_test_mp.png` — [ArduPilot Motor Test](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) | *Image Ref:* `./images/calibration/cal_10_quad_x_motor_order.svg` — [ArduPilot Quad-X Layout](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) | *Image Ref:* `./images/calibration/cal_10_prop_spin_direction.png` — [ArduPilot Prop Direction](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) |

---

## Step 4: Arming Setup (`RC_PROTOCOLS = 6`, Channel 5 Arm/Disarm in `User Params`) & Failsafe Bench Test

### A. Configuring `RC_PROTOCOLS = 6`, Channel 6 Flight Modes & Channel 5 Arm/Disarm (`User Params → Modify`)
Before arming via your FlySky switch, move **Flight Modes** to **Channel 6 (`FLTMODE_CH = 6`)**, add **`RC5_OPTION`** inside **`CONFIG → User Params`**, and map **`ArmDisarm` (`153`)** to **Channel 5 (`SwA`)**:

1. **On FlySky FS-i6 / FS-i6X Transmitter:**
   - Open `Menu → Functions setup → Aux. channels`:
     - Assign **`Channel 5 = SwA`** *(2-position Arm/Disarm switch)*.
     - Assign **`Channel 6 = SwC`** *(3-position Flight Mode switch)*.
2. **Move Flight Modes to Channel 6 & Set `RC_PROTOCOLS = 6` (`CONFIG → Full Parameter List`):**
   - Open **CONFIG → Full Parameter List** and set:
     - **`RC_PROTOCOLS = 6`** (`Bit 1 [2 = PPM] + Bit 2 [4 = IBUS] = 6`) for FlySky PPM/i-BUS.
     - **`FLTMODE_CH = 6`** (moves Flight Modes off Channel 5 onto **Channel 6 / `SwC`**).
     - **`ARMING_CHECK = 1`**, **`FS_THR_ENABLE = 1`**, **`FS_THR_VALUE = 975`**.
   - Click **Write Params**, then confirm in **CONFIG → Flight Modes** that `Current PWM` responds on channel **`6`** when flipping `SwC`.
3. **Add `RC5_OPTION` via `CONFIG → User Params → Modify`:**
   - Open **CONFIG → User Params** (by default, only `RC6_OPTION`–`RC14_OPTION` are shown).
   - Click the green **`Modify`** button at the top.
   - In the **`Enter Param Names`** box, prepend **`RC5_OPTION,`** to the list (`RC5_OPTION,RC6_OPTION,RC7_OPTION,...`) and click **OK**.
4. **Assign `ArmDisarm` (`153`) to Channel 5:**
   - Set the newly added **`RC5_OPTION`** dropdown to **`ArmDisarm`** (`153`), and keep **`RC6_OPTION`** on **`Do Nothing`** (`0`).
   - Write/save parameters and **reboot** the Pixhawk 6C.
5. **Verify Switch PWM Range (`Setup → Mandatory Hardware → Radio Calibration`):**
   - Flip **`SwA` (Channel 5)** Down and verify **Radio 5** exceeds **`1800` µs** (`~2000` µs); flip Up to confirm **`~1000` µs**.

| 1. `CONFIG → Full Parameter List` (`FLTMODE_CH = 6`, `RC_PROTOCOLS = 6`) | 2. `CONFIG → Flight Modes` (`SwC` on Channel 6) | 3. `CONFIG → User Params` (Click `Modify` → Add `RC5_OPTION`) |
| :---: | :---: | :---: |
| ![Mission Planner Full Parameter List](./images/calibration/cal_07_full_parameter_list_mp.png) | ![Mission Planner CONFIG Flight Modes Screen](./images/calibration/cal_07_config_flight_modes_ch_mp.png) | ![Mission Planner User Params Modify Button](./images/calibration/cal_07_user_params_modify_mp.jpg) |
| *Image Ref:* `./images/calibration/cal_07_full_parameter_list_mp.png` — [ArduPilot MP Config](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html) | *Image Ref:* `./images/calibration/cal_07_config_flight_modes_ch_mp.png` — [ArduPilot MP Config](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html) | *Image Ref:* `./images/calibration/cal_07_user_params_modify_mp.jpg` (Mission Planner `CONFIG → User Params` capture) |

| 4. Verify Channel 5 High (`> 1800` µs) | 5. `DATA` HUD (`DISARMED` / `ARMED` & `Messages` Tab) |
| :---: | :---: |
| ![Mission Planner Aux Switch High Check](./images/calibration/cal_07_aux_switch_check_mp.png) | ![Mission Planner DATA HUD and Messages Tab](./images/calibration/cal_11_hud_disarmed_messages_mp.png) |
| *Image Ref:* `./images/calibration/cal_07_aux_switch_check_mp.png` — [ArduPilot Auxiliary Functions](https://ardupilot.org/copter/docs/common-auxiliary-functions.html) | *Image Ref:* `./images/calibration/cal_11_hud_disarmed_messages_mp.png` — [ArduPilot Flight Data Screen](https://ardupilot.org/planner/docs/mission-planner-flight-data.html) |

### B. LED State & Pre-Arm Verification (Props Off)

| Stage / Action | Expected LED Color | Visual | HUD / Behavior |
| :--- | :--- | :---: | :--- |
| **Pre-Arm Blocked** | **Double-Flashing Yellow** | ![PreArm Fail LED](./images/leds/rgb_prearmfail.gif) | Open `DATA → Messages` to fix `PreArm:` blocker |
| **Ready (Indoors, No GPS)** | **Flashing Blue** | ![Flashing Blue LED](./images/leds/rgb_bad_gps.gif) | Ready to arm in `Stabilize` / `AltHold` |
| **Ready (Outdoors, 3D Fix)** | **Flashing Green** | ![Flashing Green LED](./images/leds/rgb_good_gps.gif) | Ready to arm in all modes incl. `Loiter` / `RTL` |
| **ARMED (Indoors, No GPS)** | **Solid Blue** | ![Solid Blue Armed](./images/leds/rgb_armed_nogps.gif) | HUD displays **`ARMED`**; motors spin at idle |
| **ARMED (Outdoors, 3D Fix)** | **Solid Green** | ![Solid Green Armed](./images/leds/rgb_armed.gif) | HUD displays **`ARMED`**; ready for takeoff |
| **Radio Failsafe Triggered** | **Single-Flashing Yellow** | ![Control Failsafe LED](./images/leds/rgb_controlfs.gif) | HUD flashes **`Radio Failsafe`** when TX is turned off |

### C. Bench Arming & Failsafe Test Steps (Props Off)
1. **Pre-Arm Checklist (`DATA → Messages` shows zero `PreArm:` errors):**
   - FlySky transmitter ON, **Throttle stick at `0%` (bottom)**, **`SwC` (CH6) in `Stabilize`** (indoors without GPS lock; `Loiter` requires a 3D GPS fix).
   - **`SwA` (CH5) in Disarmed (Up, `~1000` µs)** position.
2. **Arm / Disarm via Channel 5 (`SwA`):**
   - With Throttle at `0%`, flip **`SwA` (CH5) Down** (`~2000` µs) → LED turns **Solid Blue** (indoors) or **Solid Green** (outdoors), HUD displays **`ARMED`**, and all 4 motors spin gently at idle (`MOT_SPIN_ARM`).
   - Flip **`SwA` Up** (`~1000` µs) to **DISARM** immediately.
   - *(Backup Stick Arming: Hold Throttle **Bottom-Right** for 3–4 s to arm; **Bottom-Left** to disarm.)*
3. **Failsafe Bench Test:**
   - Arm in `Stabilize` at idle, then switch **OFF** the FlySky transmitter.
   - Confirm LED flashes **Yellow**, Mission Planner HUD flashes **`Radio Failsafe`**, and Channel 3 drops below `975` µs.

---

## Troubleshooting & Testing / Arming Issues Faced

### Issue 1: `Command was denied by the autopilot` During Motor Test

![Real Error Screenshot - Motor Test Command Denied](./images/troubleshooting/err_02_command_denied_motor_test.png)
*Image Ref:* `./images/troubleshooting/err_02_command_denied_motor_test.png` (Actual Mission Planner error capture)

- **Symptom:** Even after completing calibrations, clicking **Test motor A** throws `Command was denied by the autopilot`.
- **Root Cause:** ArduCopter blocks motor commands when either:
  1. The hardware safety switch lock is active (`BRD_SAFETY_DEFLT = 1` with no physical safety button pressed), OR
  2. Throttle failsafe (`FS_THR_ENABLE = 1`) / RC pre-arm check is triggered because no receiver is connected yet.
- **Fix:**
  1. Open **DATA → Messages** to read the exact `PreArm:` rejection reason.
  2. In **CONFIG → Full Parameter List**, set `BRD_SAFETY_DEFLT = 0`.
  3. If bench-testing **before** connecting your FlySky receiver, temporarily set `FS_THR_ENABLE = 0` and `ARMING_CHECK = 0`, click **Write Params**, and reboot. *(Always restore `FS_THR_ENABLE = 1` and `ARMING_CHECK = 1` once your receiver is bound!)*

### Issue 2: Motors Beep Continuously & Abnormally When Battery Connected
- **Symptom:** As soon as the LiPo is plugged in and motor outputs unlock, all 4 motors emit continuous rapid error beeps even though `Servo Output` shows `1000` µs.
- **Root Cause:**
  1. `MOT_PWM_TYPE` was set to a DShot mode (`4`, `5`, or `6`), which `I/O PWM OUT (Main 1–4)` cannot output without `BRD_IO_DSHOT`.
  2. ESC signal plugs were inserted upside down on the Holybro PWM Breakout Board.
  3. `ESC_CALIBRATION` was stuck at `2` or `3`, or the ESCs had not learned the `1000–2000` µs range.
- **Fix:**
  1. Confirm ESC plugs sit in **`PWM OUT 1–4`** matching `S`, `+`, `-` polarity.
  2. Set `MOT_PWM_TYPE = 0` and `ESC_CALIBRATION = 0` in **Full Parameter List**, write params, and reboot.
  3. Run **Step 2 (Semi-Automatic ESC Calibration)** above.

### Issue 3: Drone Refuses to Arm When Flipping Channel 5 (`SwA`)
- **Symptom:** Flipping `SwA` (CH5) does not arm the drone (LED double-flashes **Yellow**).
- **Root Cause:** Active `PreArm:` blocker—most commonly trying to arm in `Loiter` indoors without a 3D GPS fix, Throttle stick not at `0%`, `RC_PROTOCOLS` not set to `6` (or `1`), or `RC5_OPTION` not saved as `153`.
- **Fix:**
  1. Check **DATA → Messages** for the exact `PreArm:` message.
  2. Switch `SwC` (CH6) to **`Stabilize`** for indoor props-off arming tests.
  3. Confirm Throttle stick is at absolute minimum, `RC_PROTOCOLS = 6`, `RC5_OPTION = 153`, and Radio 5 exceeds `1800` µs when flipped ON.

---

[← Previous: 02 — Firmware & Configuration](./02_Firmware_and_Configuration.md) | [Table of Contents](./README.md) | [Next: 04 — Thrust & Payload Analysis →](./Thrust_and_Payload_Analysis.md)
