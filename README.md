# ECE/MAE 148 GPS Laps with the Point One USB-C Smart Antenna

This README documents the setup, test procedure, and findings from using the Point One USB-C Smart Antenna to record GPS data during ECE/MAE 148 laps.

## Findings

Lap-test observations and measurements are pending. Record the main takeaway here once the test notes are available.

## Test setup

| Item | Configuration |
| --- | --- |
| GNSS receiver | Point One USB-C Smart Antenna |
| Host and operating system | To be recorded |
| Logging software and settings | To be recorded |
| Correction service or source, if used | To be recorded |
| Antenna mounting and placement | To be recorded |
| Course and test conditions | To be recorded |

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

## Lap test procedure

Document how the antenna was connected, how GPS logging was started and stopped, and what criteria were used to mark the start and end of each lap. Record the number of laps and any changes to the setup between runs.

## Results

Use one row per lap or run. Include the reported fix status if it was logged, and link each run to its source log or plot when available.

| Lap or run | Fix status | Observation | Supporting data |
| --- | --- | --- | --- |
| Pending | — | — | — |

## Limitations and troubleshooting

Document any setup issues, gaps in the logs, and conditions that affected the results. If position accuracy was evaluated, describe the reference used for comparison.
