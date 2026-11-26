# ECE/MAE 148 GPS Laps with the Point One USB-C Smart Antenna

This README documents the setup, test procedure, and findings from using the Point One USB-C Smart Antenna to record GPS data during ECE/MAE 148 laps.

## Software setup

### Step 1. Grant USB device permissions

On the Raspberry Pi, the `dialout` group grants access to USB serial devices such as `/dev/ttyUSB0`. The GPS driver may report `Permission denied` if the account running it lacks access to the port.

Run these commands in the Pi terminal. Replace `pi` with your login name if it differs. The new group membership takes effect after reboot.

```bash
sudo adduser pi dialout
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

Your GPS should now be ready to use. You may close `ntrip-client` for now using `ctrl+c` while you configure DonkeyCar.

## DonkeyCar setup

We will create a DonkeyCar application using the follow-path template — a specialized template built for GPS waypoint navigation — and configure it with the correct serial ports, motor settings, and controller button mappings.

### Step 1. Create the car directory

```bash
# Create the GPS car directory using the follow-path template
donkey createcar --template-path follow-path --path ~/gpscar
```

### Step 2. Edit myconfig.py 

The `myconfig.py` file overrides DonkeyCar's default settings. Open it and add or uncomment the following blocks. Each setting includes an inline comment explaining why that value was chosen.

### A - GPS Settings
```python
# GPS_SERIAL: The port the PointOneNav uses to stream NMEA GGA data to DonkeyCar.
# This must be the OPPOSITE port from --device-port used in the runner (Terminal 1).
# Example: if the runner uses /dev/ttyUSB1, set this to /dev/ttyUSB0.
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
# Increase in small increments (0.55, 0.60…) only after several stable autonomous runs.
# 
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

Your DonkeyCar is now configured for the GPS laps.

## Driving & Recording a Path

DonkeyCar's path-following system is built on recorded GPS waypoints, not a pre-defined map. You physically drive the car around the loop once to teach it the route. As you drive, the car samples its GPS position at regular intervals and saves each position as a waypoint. During autonomous playback, the car steers toward each waypoint in sequence to reproduce the driven path.
