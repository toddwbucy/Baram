# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Baram is a Linux fan control utility for datacenter GPUs (like Tesla P40) in consumer ATX cases. It monitors GPU temperature/power via NVML and controls motherboard fan headers via the Linux hwmon interface.

**Target users:** Garage lab hackers running used datacenter GPUs in ATX cases. Not enterprise software - users may need to tweak the code for their setup.

## Commands

### Running the Application
```bash
# List available hwmon devices (useful for finding your fan controller)
sudo python3 baram.py --list-hwmon

# Test which fan a PWM channel controls (ramps fan up and down)
sudo python3 baram.py --test-fan
sudo python3 baram.py --test-fan --hwmon-device hwmon2 --pwm-channel 2

# Run with auto-detection
sudo python3 baram.py

# Run with specific hwmon device
sudo python3 baram.py --hwmon-device hwmon2 --pwm-channel 1
```

### Testing
```bash
python3 -m pytest test_baram.py -v

# Run a single test
python3 -m pytest test_baram.py::TestBaramPWMCalculation::test_interpolation
```

### Dependencies
```bash
pip install pynvml
```

## Architecture

Single-file Python application (`baram.py`) with these main classes:

- **`Config`**: Dataclass with fan curve, hwmon device, PWM settings, etc.
- **`HwmonDetector`**: Discovers hwmon devices with PWM support; auto-detects motherboard fan controllers
- **`FanController`**: Reads/writes to sysfs hwmon interface (`/sys/class/hwmon/hwmonN/pwmN`)
- **`GPUMonitor`**: Wraps pynvml for GPU temperature and power readings
- **`DataLogger`**: Writes CSV telemetry to `/var/log/baram/baram.csv`
- **`Baram`**: Main controller running the control loop

### Control Flow
1. Load config from `/etc/baram/baram.conf` (CLI args override)
2. Auto-detect or use specified hwmon device
3. Initialize NVML for GPU monitoring
4. Set fan to manual PWM mode
5. Control loop: read GPU temp/power → interpolate fan curve → write PWM → log
6. On shutdown (SIGTERM/SIGINT), restore automatic fan control

### Fan Curve
Configurable via config file. Format: `fan_curve = 30:0, 40:30, 50:60, 60:90, 70:120, 80:255`

Linear interpolation between points. Power spike detection raises minimum PWM when GPU wattage exceeds threshold for consecutive readings.

## Configuration

Config file: `/etc/baram/baram.conf` (INI format). CLI args override config file.

Key settings:
- `fan_curve`: Temperature:PWM pairs (e.g., `40:30, 60:100, 80:255`)
- `min_pwm_value`: Floor value - fan never goes below this
- `hwmon_device`/`pwm_channel`: Which fan to control
- `wattage_threshold`/`wattage_spike_count`: Power spike detection

## Multi-GPU Note

This tool controls one GPU. For multiple GPUs, run separate instances with different configs - standard Linux approach.
