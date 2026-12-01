# ECE/MAE 148 GPS Laps with the Point One USB-C Smart Antenna

Updated class documentation for ECE/MAE 148 GPS laps using the Point One USB-C Smart Antenna GPS module.

## Software setup

### Step 1. Grant USB device permissions

On the Raspberry Pi, the `dialout` group grants access to USB serial devices such as `/dev/ttyUSB0`. The GPS driver may report `Permission denied` if the account running it lacks access to the port.

Run these commands in the Pi terminal. Replace `pi` with your login name if it differs. The new group membership takes effect after reboot.

```bash
sudo usermod -aG dialout "$USER"
sudo reboot now
```

### Step 2. Build the NTRIP client

The NTRIP client reads NMEA GGA sentences from the antenna over USB serial, sends them to the configured NTRIP caster, and forwards incoming RTCM corrections back to the antenna. [Point One NTRIP example](https://github.com/PointOneNav/ntrip-example)

Install the compiler, `make`, and Git.

```bash
sudo apt update
sudo apt install -y build-essential git
```

Clone and build the client.

```bash
cd ~ # Make sure you're in the home directory
git clone https://github.com/PointOneNav/ntrip-example.git
cd ntrip-example
make
```

Verify that the build produced the executable `ntrip_client` in the current directory.

```bash
ls -l ./ntrip_client
```

### Step 3. Configure the NTRIP client

With the antenna connected, list the USB serial device links and their targets.

```bash
ls -l /dev/serial/by-id/
```

The antenna often appears as `/dev/ttyUSB0`. If the LiDAR or another USB serial device is connected, the antenna may get a different number. Unplug and reconnect the antenna, running the command again each time to identify the entry that disappears and reappears. Use that entry’s `/dev/serial/by-id/` path or its current `/dev/ttyUSB*` target for `serial_port`.

From the `ntrip-example` directory, open `config.json`.

```bash
nano config.json
```

Use the following template and set `serial_port` to the path you identified. Once the class RTK service is determined, replace the placeholder host, mountpoint, username, and password with the values supplied by the service. Update `ntrip_port` if the service uses a different port.

For now, you can try the old Polaris RTK class credentials. If those do not work, a quick fix is signing up for a [free PointOne 14-day trial](https://app.pointonenav.com/trial).  

```json
{
    "ntrip_host": "YOUR_NTRIP_HOST",
    "ntrip_port": 2101,
    "ntrip_mountpoint": "YOUR_MOUNTPOINT",
    "ntrip_user": "YOUR_USERNAME",
    "ntrip_password": "YOUR_PASSWORD",
    "serial_port": "/dev/ttyUSB0",
    "serial_baud": 115200,
    "tcp_port": 5000,
    "gga_interval_sec": 10
}
```

### Step 4. Run and verify

From the `ntrip-example` directory, start the client.

```bash
./ntrip_client config.json
```

Check the client output for `Serial port opened` and `NTRIP connected successfully!`. With the client still running, open a second Pi terminal to view the continuous NMEA stream. Use the port set in `tcp_port` if it differs from `5000`.

```bash
nc localhost 5000
```

Look for `$GNGGA` sentences in the stream. The table shows selected fields from an example with fix quality `5`, which indicates RTK Float. A fix quality of `4` indicates RTK Fixed.

| Value | Field | Meaning |
| --- | --- | --- |
| `$GNGGA` | Sentence ID | GNSS fix data |
| `212418.000` | Time (UTC) | 21:24:18.000 |
| `3745.250501,N` | Latitude | 37° 45.250501′ N → 37.754175° |
| `12224.942773,W` | Longitude | 122° 24.942773′ W → −122.415713° |
| `5` | Fix quality | `0` = no fix, `1` = GPS, `2` = DGPS, `4` = RTK Fixed, `5` = RTK Float |
| `21` | Satellites | Satellites in use |
| `0.83` | HDOP | Horizontal dilution of precision |
| `-23.157,M` | Geoid separation | Difference between the WGS 84 ellipsoid and mean sea level, in meters |
| `1.0` | Age of corrections | Seconds since the last RTCM correction |
| `1056` | Station ID | Reference station ID |
| `*51` | Checksum | Sentence integrity check |

Your GPS should now be ready to use. You may close `ntrip_client` for now using `ctrl+c` while you configure DonkeyCar.

## DonkeyCar setup

We will create a DonkeyCar application using the follow-path template — a specialized template built for GPS waypoint navigation — and configure it with the correct serial ports, motor settings, and controller button mappings.

### Step 1. Create the car directory

```bash
# Create the GPS car directory using the follow-path template
source ~/env/bin/activate
donkey createcar --template=path_follow --path=~/gpscar
cd ~/gpscar
```

### Step 2. Edit myconfig.py 

The `myconfig.py` file overrides DonkeyCar's default settings. Open it and add or uncomment the following blocks. Each setting includes an inline comment explaining why that value was chosen.

### A - GPS Settings
```python
# Use the NTRIP client's local NMEA forwarding port so it can own the USB serial port.
# Set to None when using the receiver's serial output directly.
GPS_TCP_PORT = 5000
GPS_SERIAL = "/dev/ttyUSB0"

# Baud rate for the PointOneNav. Do NOT change this value —
# 115200 is the fixed output rate configured by config_tool.py in §3.
GPS_SERIAL_BAUDRATE = 115200

# Prints GPS coordinate data to the console — useful for debugging.
# Set to False once everything is working to reduce terminal noise.
GPS_DEBUG = True

# Master switch — must be True or DonkeyCar ignores all GPS settings.
HAVE_GPS = True

# Only needed for file-based GPS replay. Leave as None for live GPS operation.
GPS_NMEA_PATH = None
```

### B - VESC Motor Settings
```python
# Selects the VESC motor controller driver.
DRIVE_TRAIN_TYPE = "VESC"

# Caps throttle at 25% of the VESC's maximum to prevent crashes during testing.
# Increase in small increments (0.3, 0.35…) only after several stable autonomous runs.
VESC_MAX_SPEED_PERCENT = 0.25

# The USB-serial port the VESC enumerates as. Usually ttyACM0, sometimes ttyACM1.
VESC_SERIAL_PORT = "/dev/ttyACM0"
VESC_BAUDRATE = 115200

# Steering scale: maps the [-1, 1] steering command to the actual servo PWM range.
# 0.5 means only the middle half of the servo's travel is used, reducing overcorrection.
VESC_STEERING_SCALE = 0.5

# Steering offset: 0.5 corresponds to the mechanical center of the servo.
# Adjust by ±0.02 increments if the car consistently drifts on a straight path.
VESC_STEERING_OFFSET = 0.5
```

### C - Joystick / Controller Settings
```python
# Enable the joystick as the primary control input (required for recording laps).
USE_JOYSTICK_AS_DEFAULT = True

# Limits manual throttle to 50%. Keep this in sync with VESC_MAX_SPEED_PERCENT.
JOYSTICK_MAX_THROTTLE = 0.5

# Controller type. Change to 'xbox', 'F710', or 'custom' for other gamepads.
CONTROLLER_TYPE = 'F710'

# Linux input device file for the controller.
# Run: ls /dev/input/js* to confirm the correct device number.
JOYSTICK_DEVICE_FILE = "/dev/input/js0"
```

### D - Button Mappings
```python
# R1: Write the currently recorded waypoints to a CSV file on disk.
SAVE_PATH_BTN = "R1"

# X: Load the saved path from disk into memory — press this before autonomous playback.
LOAD_PATH_BTN = "X"

# B: Set the car's current GPS position as the local coordinate origin (0, 0).
# Press this BEFORE recording a new path and again before each autonomous run.
RESET_ORIGIN_BTN = "B"

# Y: Clear all waypoints from memory without saving — useful for discarding a bad run.
ERASE_PATH_BTN = "Y"

# L1: Toggle waypoint recording on/off. Press once to start, again to stop.
TOGGLE_RECORDING_BTN = "L1"

# PID adjustment buttons — set to None to disable runtime PID changes via controller.
INC_PID_D_BTN = None
DEC_PID_D_BTN = None
INC_PID_P_BTN = None
DEC_PID_P_BTN = None
```

### E - Camera Type
```python
# MOCK disables the camera pipeline entirely. GPS laps do not require a camera.
# Using MOCK prevents startup errors if no camera is physically attached to the Pi.
CAMERA_TYPE = "MOCK"
```

Before recording or autonomously following a path, verify that the GPS receiver consistently reports RTK Fixed (GGA fix quality 4) or RTK Float (GGA fix quality 5) and outputs valid RMC messages. If the fix state changes during autonomous operation, immediately return to manual control and stop the vehicle. 

Your GGA fix quality determines the accuracy of your GPS' position fix. Ideally, your GPS should have RTK correction (fix quality 4 or 5) at all times during the GPS laps. 

| Fix State | Solution Type | Accuracy | 
| --- | --- | --- |
| 0 | Fix Not Available | No position fix, GNSS receiver is unable to determine a valid position. |
| 1 | SPS (Standard Positioning Service) | Basic GNSS position fix using only satellite signals, accuracy typically several meters.|
| 2 | DGPS (Differential GNSS) | Uses correction data from a reference station, improving accuracy to within 0.5–1 meter. |
| 4 | RTK Fixed (Real-Time Kinematic, Integer Fix) | High-precision fix with resolved integer ambiguities, accuracy within centimeters. |
| 5 | RTK Float | Partial ambiguity resolution, resulting in decimeter-level accuracy. |
| 6 | Dead Reckoning | Uses inertial or other sensor data when GNSS signals are unavailable, accuracy varies depending on duration and sensor precision. |

## Driving & Recording a Path

DonkeyCar's path-following system is built on recorded GPS waypoints, not a pre-defined map. You physically drive the car around the loop once to teach it the route. As you drive, the car samples its GPS position at regular intervals and saves each position as a waypoint. During autonomous playback, the car steers toward each waypoint in sequence to reproduce the driven path.

This procedure assumes the `follow-path` app is configured in `~/gpscar` and receiving valid fixes. The buttons below use the course controller mapping.

### Launch DonkeyCar

Start the NTRIP client again in Terminal 1 if you stopped it during DonkeyCar setup. Leave it running while you drive. In Terminal 2, activate the DonkeyCar environment and launch the app.

```bash
source ~/env/bin/activate
cd ~/gpscar
python manage.py drive
```

### Record the lap

1. Place the car at the point where playback should start and finish. This location will be the local origin `(0, 0)`.
2. Press **Y** (`ERASE_PATH_BTN`) to clear the old waypoints from memory. Then press **B** (`RESET_ORIGIN_BTN`) to set the origin at the car’s current position.
3. Press **L1** (`TOGGLE_RECORDING_BTN`) and check the DonkeyCar terminal for confirmation that recording started.
4. Drive the full loop at a steady, moderate speed so waypoints are spaced evenly. Stop at the starting point to close the loop.
5. Press **L1** again to stop recording. Press **R1** (`SAVE_PATH_BTN`) to save the waypoints to `path.csv`.

### Check the saved path

Check that the file exists and contains waypoints. Preview the first few rows and count them.

```bash
ls -lh ~/gpscar/path.csv
head -n 5 ~/gpscar/path.csv
wc -l ~/gpscar/path.csv
```

The course guide gives 200–600 waypoints as a rough reference for a 100 m loop at the default sample rate. If a loop of that length produces fewer than 50 waypoints, check the GPS fix and confirm that DonkeyCar entered recording mode. Restart DonkeyCar and record the loop again if needed.

## Autonomous Path Playback

DonkeyCar loads the saved waypoints and uses a PID controller to steer along the recorded path. Before switching to autopilot, confirm DonkeyCar is receiving valid fixes and the NTRIP client is still running. Keep the course clear of pedestrians and hold the controller so you can cut throttle immediately.

1. Return the car to the exact point used as the origin during recording. A small starting offset can shift the car’s path through the first turn.
2. Press **B** (`RESET_ORIGIN_BTN`) to set the current position as `(0, 0)` before loading the path.
3. Press **X** (`LOAD_PATH_BTN`) to load `path.csv`. Check the DonkeyCar terminal for the waypoint count.
4. Stand clear and switch to autopilot with the configured mode button, typically **Start**. The car may begin moving immediately. Stay ready to take over.

### Monitor mode changes

If DonkeyCar writes to `~/gpscar/logs/donkey.log`, use another SSH session to watch for mode changes such as `auto_pilot mode`.

```bash
tail -f ~/gpscar/logs/donkey.log | grep -Ei 'mode|autopilot|pilot'
```

## PID Tuning Guide

Adjust the steering gains in `~/gpscar/myconfig.py` one at a time. Use the same recorded path and throttle setting across runs so you can compare the effect of each change.

| Gain | Effect | Too low | Too high |
| --- | --- | --- | --- |
| `PID_P` (proportional) | Steers in proportion to the current lateral error | Slow corrections or missed turns | Repeated overshoot and weaving |
| `PID_D` (derivative) | Responds to changes in lateral error to damp overshoot | Weaving persists | Steering can become twitchy or respond too slowly |
| `PID_I` (integral) | Accumulates error to correct a persistent offset | The car continues to drift to one side | Slow oscillations build over time |

### Tune the gains

1. **Start with P.** Set `PID_D = 0.0` and `PID_I = 0.0`. Start at `PID_P = 0.1` and raise it by `0.05` per run until the car follows the path and begins to weave. Use that P value as a reference for tuning D.
2. **Add D.** Hold P steady and raise D from zero in steps of `0.1` until the steering settles. The course guide suggests starting with D at roughly two to five times P.
3. **Add I if the car still drifts.** If the car consistently favors one side on a straight after tuning P and D, try `PID_I = 0.01`. Leave I at zero if there is no persistent offset.
4. **Retest after changing speed.** Once the car tracks smoothly at the throttle limit set in DonkeyCar setup, the course guide suggests increasing `VESC_MAX_SPEED_PERCENT` by `0.05` at a time. If steering becomes unstable, try reducing P slightly and retuning D at the new speed.

```python
# Suggested starting values for a Warren Mall loop at 50% throttle
PID_P = 0.15
PID_D = 0.6
PID_I = 0.0
```

## Troubleshooting

### GPS, NTRIP, and serial input

| Issue | Recommended solution |
| --- | --- |
| Serial permission denied | Run `groups` and confirm that the account running `ntrip_client` belongs to `dialout`. |
| Serial device not found | Run `ls -l /dev/serial/by-id/` with the antenna plugged in. Set `serial_port` in `config.json` to the antenna’s device path. |
| NTRIP authentication failure | Verify `ntrip_user`, `ntrip_password`, and `ntrip_mountpoint` against the values from your correction provider. |
| No GGA output | Confirm the receiver is configured to emit NMEA GGA over USB and that `serial_baud` in `config.json` matches the receiver. Check the stream with `nc localhost 5000`, using your configured `tcp_port`. |
| GGA fix quality stays at `1` (standalone GPS) | Check the `ntrip_client` output for caster connection errors and confirm RTCM corrections are reaching the receiver. 
| GGA fix quality stays at `5` (RTK Float) | Move the antenna to a spot with a clear view of the sky and check that RTCM corrections are arriving steadily. Allow the receiver time to reach RTK Fixed (`4`). |
| Local TCP connection refused | Make sure `ntrip_client` is running and that the local port you are connecting to matches `tcp_port` in `config.json`. |
| DonkeyCar receives no coordinates | Check that `GPS_SERIAL` in `~/gpscar/myconfig.py` points to the intended NMEA input. DonkeyCar 5.2.0 reads positions from `$GNRMC` or `$GPRMC` sentences. Check the stream for these sentences with status `A` (valid).

### DonkeyCar and path recording

| Issue | Recommended solution |
| --- | --- |
| `python manage.py drive` exits immediately | Read the traceback and confirm the DonkeyCar environment is active. Check `HAVE_GPS`, `DRIVE_TRAIN_TYPE`, and the spelling of the other settings in `~/gpscar/myconfig.py`. |
| The path CSV is empty or missing after recording | Confirm DonkeyCar started recording and received valid coordinates during the lap. Press **R1** after stopping recording, then check the file specified by `PATH_FILENAME` in the DonkeyCar configuration. |
| The car starts off the recorded path | Return to the original starting point. Press **B** to reset the origin, then **X** to load the path. Confirm the waypoint count before engaging autopilot. |
| The VESC does not respond | Check VESC power and run `ls /dev/ttyACM*` to verify the device path configured in `VESC_SERIAL_PORT`. |
| Controller buttons do not work | Check `CONTROLLER_TYPE`, `JOYSTICK_DEVICE_FILE`, and the button mappings. Run `ls /dev/input/js*` to identify the joystick device and test it with `jstest /dev/input/js0`, substituting the actual device path. |

### PID and steering

| Issue | Recommended solution |
| --- | --- |
| The car weaves back and forth | Retest at the same throttle setting. Check whether `PID_P` is too high or `PID_D` is too low. Change one gain per run. |
| The car responds slowly or misses turns | Check whether `PID_P` is too low or `PID_D` is too high. Compare runs on the same path at the same speed. |
| The car consistently drifts to one side on a straight | Check wheel alignment and steering centering. Adjust `VESC_STEERING_OFFSET` in steps of about `0.02`. If the drift persists after tuning P and D, try a small `PID_I` value. |
