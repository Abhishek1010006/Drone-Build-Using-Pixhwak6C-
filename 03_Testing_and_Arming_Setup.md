# 03 — ESC Calibration, Motor Testing & Arming Setup

[← Previous: 02 — Firmware & Configuration](./02_Firmware_and_Configuration.md) | [Table of Contents](./README.md) | [Next: 04 — Thrust & Payload Analysis →](./Thrust_and_Payload_Analysis.md) | **Guide 3 of 3**

This guide covers verifying **Servo Output** signals, calibrating the **Readytosky 40A ESCs** (over USB or wireless Telemetry), running props-off **Motor Test** to verify **EMAX MT2213 935KV** Quad-X order & spin directions, configuring safe **Arming / Disarming**, and resolving motor/ESC errors encountered during bench testing.

> **CRITICAL SAFETY WARNING:** **REMOVE ALL PROPELLERS** from all 4 motors before connecting a LiPo battery for ESC calibration, Motor Test, or bench arming checks.

![Official ArduPilot Remove Propellers Banner](./images/calibration/cal_10_remove_props_warning.png)
*Image Ref:* `./images/calibration/cal_10_remove_props_warning.png` — [ArduPilot ESC Calibration Safety Warning](https://ardupilot.org/copter/docs/esc-calibration.html)

---

## Step 1: Verify Servo Output & ESC Protocol (`MOT_PWM_TYPE = 0`)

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

Perform this once so all four **Readytosky 40A ESCs** learn the Pixhawk 6C's exact `1000–2000` µs throttle endpoints.

1. Confirm **all propellers are removed**.
2. With Mission Planner connected (via **Telemetry `57600` baud** with LiPo plugged in, or via **USB**):
   - Go to **Setup → Mandatory Hardware → ESC Calibration**.
   - Confirm **ESC Type** is **`Normal`** (`MOT_PWM_TYPE = 0`).
   - Click the green **Calibrate ESCs** button (this sets `ESC_CALIBRATION = 3` for the next power cycle).
3. **Power-Cycle the LiPo Battery:**
   - Unplug the LiPo battery (and USB if connected) and wait **5 seconds**. *(Your wireless telemetry link will drop temporarily—this is normal.)*
   - Plug the LiPo battery back in.
   - Watch the Pixhawk main LED flash **red / blue / yellow** together:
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

> **Important Distinction (Numbers vs. Letters):** ArduCopter uses **numbers (1–4)** for physical `I/O PWM OUT` pins, and **letters (A–D)** in Mission Planner's **Motor Test**—which always steps **clockwise around the frame starting from Front-Right**. Because `Main 1–4` are wired diagonally (`1=FR`, `2=RL`, `3=FL`, `4=RR`), the test buttons map as shown below!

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

## Step 4: Arming, Disarming & Failsafe Bench Validation (Props Off)

Before mounting propellers outdoors, restore all safety checks and validate arming and failsafe behavior on the bench **with propellers removed**:

1. **Restore Safety Checks (`CONFIG → Full Parameter List`):**
   - Set **`ARMING_CHECK = 1`** (All pre-arm checks enabled).
   - Set **`FS_THR_ENABLE = 1`** and **`FS_THR_VALUE = 975`**.
   - Confirm **`RC6_OPTION = 153`** (*ArmDisarm* on FlySky `SwA`).
   - Click **Write Params** and reboot.
2. **Pre-Arm Checklist (`DATA → Messages` must show zero `PreArm:` errors):**
   - FlySky transmitter powered ON, **Throttle stick at 0% (bottom)**, **`SwC` in `Stabilize`** (indoor bench test without GPS lock; `Loiter` requires a 3D GPS fix).
   - **`SwA` (CH6) in Disarmed (Up) position**.
3. **Arming Methods:**
   - **Toggle Switch Arming (Recommended):** With Throttle at 0%, flip **`SwA` (CH6) Down** (`~2000` µs) → Mission Planner HUD displays **`ARMED`** and all 4 motors spin gently at idle (`MOT_SPIN_ARM`). Flip **`SwA` Up** (`~1000` µs) to **DISARM** immediately.
   - **Stick Arming (Backup):** Hold Throttle stick **Bottom-Right** for 3–4 seconds to arm; hold **Bottom-Left** to disarm.
4. **Failsafe Bench Test (Props Off):**
   - Arm in `Stabilize` at idle, then switch **OFF** the FlySky transmitter.
   - Confirm Mission Planner HUD flashes **`Radio Failsafe`** and Channel 3 drops below `975` µs.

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
  2. ESC signal plugs were inserted upside down (Signal on Ground pin).
  3. `ESC_CALIBRATION` was stuck at `2` or `3`, or the ESCs had not learned the `1000–2000` µs range.
- **Fix:**
  1. Confirm ESC plugs sit in **`I/O PWM OUT` Main 1–4** with proper Signal / `+5V` / `GND` polarity.
  2. Set `MOT_PWM_TYPE = 0` and `ESC_CALIBRATION = 0` in **Full Parameter List**, write params, and reboot.
  3. Run **Step 2 (Semi-Automatic ESC Calibration)** above.

### Issue 3: Drone Refuses to Arm When Flipping `SwA`
- **Symptom:** Flipping `SwA` (CH6) does not arm the drone.
- **Root Cause:** Active `PreArm:` blocker (most commonly trying to arm in `Loiter` indoors without a 3D GPS fix, Throttle stick not at 0%, or `RC6_OPTION` not saved as `153`).
- **Fix:**
  1. Check **DATA → Messages** for the exact `PreArm:` message.
  2. Switch `SwC` (CH5) to **`Stabilize`** for indoor props-off arming tests.
  3. Confirm Throttle stick is at absolute minimum and `RC6_OPTION = 153`.

---

[← Previous: 02 — Firmware & Configuration](./02_Firmware_and_Configuration.md) | [Table of Contents](./README.md) | [Next: 04 — Thrust & Payload Analysis →](./Thrust_and_Payload_Analysis.md)
