# Baram: GPU Fan Controller for Datacenter GPUs in ATX Cases

> **⚠️ GARAGE LAB NOTICE**
>
> This is **not production software**. Baram is a hack for running used datacenter GPUs (Tesla P40, etc.) in consumer ATX cases with DIY cooling solutions.
>
> **Target audience:** Garage lab hackers who bought a $200 Tesla P40 on eBay, threw it in an old gaming motherboard, and need to cool it with case fans + a [3D printed fan shroud](https://www.ebay.com/itm/155965387407).
>
> **Expect to:** Read the code, tweak settings for your setup, and maybe fix things. This is single-file Python you can hack on, not enterprise software. This is a good starting point not the final solution to your cooling problem.

---

A Linux utility for managing fans on datacenter GPUs mounted in ATX cases. Named after the Korean word for wind (바람).

## Overview

Baram monitors GPU temperature and power via NVML and controls motherboard fan headers via the Linux hwmon interface. It's designed for NVIDIA datacenter GPUs repurposed in consumer ATX cases with aftermarket cooling.

### Key Features

- **Configurable Fan Curve**: Define your own temp→PWM mapping in the config file
- **Automatic hwmon Detection**: Finds compatible fan control interfaces
- **Fan Test Mode**: `--test-fan` ramps fans to help identify which header you're controlling
- **Power Spike Detection**: Proactive cooling boost when GPU power spikes
- **Single File**: One Python file you can read and hack on
- **CSV Logging**: Telemetry logging for tuning your setup

## Inspiration

Why does this project exits? I found a cheap Nvidia P40 on ebay and all I had was an old AM4 gammer system to test it out on. So I threw it in the spare 8x slot and figured out a way to cool it while keeping the noise at a reasonable level.

The solution: Purchas a 3d printed mount for a couple of 15k brushless fans thus simulating the forced air cooling that datacenter GPUs are built for. The primary motivation for creating the script was to reduce the roar of the fans to some tollerable level when the GPU was not active.

fan shroud link: https://www.ebay.com/itm/285553499460?_skw=Nvidia+Tesla+40mm+Fan+Kit&itmmeta=01KFVHWVGEJ0HTX72EH18TTS7Z&hash=item427c509d44:g:UEIAAOSwWAhlbNic&itmprp=enc%3AAQALAAAA8O7PUuNWmJ%2B%2BUShgI9tQz%2Fo7n1Xw71nlBLwWmaTwShgV7PGPlY9ykCIlxYiK9zbicqLSEPJ40OGO6KwQ7qBTsPy6ztvV55asA%2FFsecI0XwJ%2Fj7SR69iqjKa6CHVGgis5u9jNfrVcDD7VkAcfrDB32gpMbEX0Q8a9kFYgi0s1Av4rT9gps1J8iRF6VZ1Oh00nhNDGKPOCNbg57wga%2BGNGyae4cEaHGV%2BnTYuExZWSNq3Naka1EgMEbwaapFPPALzU5kffw8ywT7kzDmod4CuAPtKLjhkUy%2BbmRntr9BfBFPtc1hv4J9Qqq3mflxZ1WwHF1g%3D%3D%7Ctkp%3ABFBMsrjz8f5m

## Requirements

- Python 3.8+
- NVIDIA GPU with driver installed
- Linux with hwmon support (most motherboards)
- Root privileges (for hwmon access)

### Python Dependencies

```bash
pip install pynvml
```

## Installation

### Quick Start

```bash
# Clone the repository
git clone https://github.com/r3d91ll/Baram.git
cd Baram

# Install dependencies
pip install pynvml

# List available hwmon devices
sudo python3 baram.py --list-hwmon

# Test which fan a PWM channel controls (ramps fan up and down)
sudo python3 baram.py --test-fan --hwmon-device hwmon2 --pwm-channel 1

# Run with auto-detection
sudo python3 baram.py
```

### System Installation

```bash
# Install to /opt/baram
sudo mkdir -p /opt/baram /etc/baram /var/log/baram
sudo cp baram.py /opt/baram/
sudo cp baram.conf /etc/baram/

# Install systemd service
sudo cp baram.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now baram
```

## Usage

### Command Line

```bash
# Show help
python3 baram.py --help

# List available hwmon devices and PWM channels
sudo python3 baram.py --list-hwmon

# Test which fan responds to a PWM channel (ramps up and down)
sudo python3 baram.py --test-fan
sudo python3 baram.py --test-fan --hwmon-device hwmon2 --pwm-channel 2

# Run with defaults (auto-detect hwmon)
sudo python3 baram.py

# Specify GPU index and hwmon device
sudo python3 baram.py --gpu-index 0 --hwmon-device hwmon2 --pwm-channel 1
```

### Command Line Options

| Option | Description | Default |
|--------|-------------|---------|
| `--config` | Path to configuration file | `/etc/baram/baram.conf` |
| `--gpu-index` | GPU index to monitor (0-based) | `0` |
| `--hwmon-device` | Hwmon device path/name (empty = auto) | Auto-detect |
| `--pwm-channel` | PWM channel number (1-based) | `1` |
| `--min-pwm-value` | Floor PWM value - fan never goes below this | `20` |
| `--list-hwmon` | List available hwmon devices and exit | - |
| `--test-fan` | Test mode: ramp fan up/down to identify it | - |

### Configuration File

Copy `baram.conf` to `/etc/baram/baram.conf` and edit as needed. Command line arguments override configuration file settings.

See `baram.conf` for all available options with detailed comments.

### Systemd Service

```bash
# Start the service
sudo systemctl start baram

# Check status
sudo systemctl status baram

# View logs
sudo journalctl -u baram -f

# Enable at boot
sudo systemctl enable baram
```

## How It Works

### Configurable Fan Curve

Define your fan curve in `baram.conf`:

```ini
# Format: temp1:pwm1, temp2:pwm2, ...
# PWM values: 0-255 (0=off, 255=full speed)
fan_curve = 30:0, 40:30, 50:60, 60:90, 70:120, 80:255
```

Baram linearly interpolates between points. The default curve:

| GPU Temp | PWM Value |
|----------|-----------|
| ≤30°C | 0 (off) |
| 40°C | 30 |
| 50°C | 60 |
| 60°C | 90 |
| 70°C | 120 |
| ≥80°C | 255 (full) |

Tweak to your needs - quieter curves, more aggressive cooling, whatever works for your setup.

### Power Spike Detection

When GPU power exceeds `wattage_threshold` for consecutive readings, Baram proactively boosts the minimum fan speed before temperature rises. Useful for workloads that spike suddenly.

## Hardware Setup

### Tested Configuration

- **Motherboard**: ASUS ROG Strix B550-XE Gaming (AMD chipset)
- **GPU**: NVIDIA Tesla P40 24GB
- **Fan Shroud**: [3D Printed Fan Shroud](https://www.ebay.com/itm/155965387407)
- **Fans**: ARCTIC S4028-15K (40x40x28mm, 1400-15000 RPM, PWM)

### Finding Your hwmon Device

```bash
# List all hwmon devices
ls -la /sys/class/hwmon/

# Check device names
for d in /sys/class/hwmon/hwmon*; do echo "$d: $(cat $d/name 2>/dev/null)"; done

# Or use Baram's built-in detection
sudo python baram.py --list-hwmon
```

Common motherboard sensor chips:
- **Nuvoton**: nct6775, nct6776, nct6779, nct6791-nct6798
- **ITE**: it8720, it8721, it8728, it8771, it8772
- **Winbond**: w83627, w83667, w83795
- **ASUS**: asus_wmi_sensors, asus-ec-sensors

## Logging

Baram creates two log files in `/var/log/baram/`:

- `baram.log` - Application logs (startup, errors, debug info)
- `baram.csv` - Telemetry data (timestamp, temp, RPM, PWM, power)

## Troubleshooting

### Permission Denied

Hwmon files require root access:
```bash
sudo python baram.py
```

### No hwmon Device Found

1. Check if your motherboard's sensor driver is loaded:
   ```bash
   lsmod | grep -E "nct6775|it87|w83627"
   ```

2. Try loading the driver manually:
   ```bash
   sudo modprobe nct6775  # or it87, etc.
   ```

3. Add to `/etc/modules` for persistence

### Wrong Fan Responding

Use `--test-fan` to identify which fan responds to which PWM channel:
```bash
# Test default detected device
sudo python3 baram.py --test-fan

# Test a specific channel
sudo python3 baram.py --test-fan --hwmon-device hwmon3 --pwm-channel 2
```

Then specify the correct device/channel when running:
```bash
sudo python3 baram.py --hwmon-device hwmon3 --pwm-channel 2
```

## GPU Load Testing

For testing cooling performance under load:
- [gpu-burn](https://github.com/wilicc/gpu-burn) - GPU stress test

## Compatibility

### Verified Working

- ASUS ROG Strix B550-XE Gaming (AMD, nct6775)

### Should Work

- Most motherboards with Linux hwmon support
- Any NVIDIA GPU supported by NVML

### Known Limitations

- **Single GPU**: Controls one GPU per instance. Multi-GPU? Run multiple instances with different configs.
- hwmon paths (`/sys/class/hwmon/hwmonN`) can change between boots
- Some motherboards require specific kernel modules
- Virtual machines may not expose hwmon interfaces

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

This project is licensed under the GPL-3.0 License - see the [LICENSE](LICENSE) file for details.
