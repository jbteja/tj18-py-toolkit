# Modbus RTU Master

Python CLI for controlling supported Rhino BLDC motor controllers over Modbus RTU serial communication.

The script loads controller profiles and register definitions from `config.yaml`, opens a serial connection with PyModbus, and executes read or write operations for the selected device.

## Supported controllers

| Device profile | Controller | Slave ID range |
| --- | --- | --- |
| `rmcs-3001` | Rhino RMCS-3001-V2 3-phase BLDC motor controller | 1-247 |
| `rmcs-6611` | Rhino RMCS-6611 24-48 V DC, 750 W BLDC motor driver | 1-247 |

## 🔧 Hardware Reference

| RMCS-3001 | RMCS-6611 |
| --- | --- |
| <img src="docs/RMCS-3001.jpg" alt="RMCS-3001 controller" width="500"> | <img src="docs/RMCS-6611.jpg" alt="RMCS-6611 controller" width="500"> |

## Requirements

- Python 3.12 or newer
- A serial interface supported by the operating system
- The project's Python dependencies:

  - `pymodbus>=3.0.0`
  - `pyserial>=3.5`
  - `pyyaml>=6.0.3`

This repository uses `uv` to manage the project environment. From the repository root, sync the dependencies declared in `pyproject.toml`:

```sh
uv sync
```

If you prefer not to use `uv`, install the dependencies with `pip`:

```sh
python -m pip install pymodbus pyserial pyyaml
```

## Running the CLI

Run the script from the repository root or from this directory:

```sh
python app.py rmcs-3001 --port COM3
python app.py rmcs-6611 --port COM3
```

On Linux or macOS, use the corresponding device path:

```bash
python app.py rmcs-3001 --port /dev/ttyUSB0
python app.py rmcs-6611 --port /dev/ttyUSB0
```

The same `-p`, `-i`, and `-v` connection options are available for both device subcommands:

| Option | Description | Default |
| --- | --- | --- |
| `-p`, `--port` | Serial port. Required. | None |
| `-i`, `--slave-id` | Modbus slave/device ID, from 1 to 247. | `1` |
| `-v`, `--verbose` | Read values before/after writes where supported, or dump readable status when no operation is requested. | Disabled |

Show the global or device-specific help:

```sh
python app.py --help
app.py rmcs-3001 --help
app.py rmcs-6611 --help
```

## RMCS-3001 usage

The RMCS-3001 profile supports operating modes, motion control, target speed or PWM, movement limits, verbose status reads, and slave-ID changes.

| Option | Values | Description |
| --- | --- | --- |
| `-m`, `--mode` | `0-4`, default `0` | `0`: Analog Open; `1`: Digital Closed; `2`: Digital Open; `3`: Analog Closed; `4`: Analog Closed Minimum Speed |
| `-a`, `--action` | `0-2` | `0`: Disable; `1`: Enable; `2`: Brake |
| `-d`, `--direction` | `0-1` | `0`: Clockwise; `1`: Counter-clockwise |
| `-s`, `--speed` | Integer | Frequency in Hz for mode 1, or PWM for modes 2 and 3 |
| `-l`, `--limit` | `-32767` to `32767` | Movement limit; supported by mode 1 |
| `-n`, `--new-id` | `1-247` | Write a new Modbus slave address to the controller |

Examples:

```sh
# Enable the motor in digital closed-loop mode and set 100 Hz
python app.py rmcs-3001 -p COM3 -i 1 -m 1 -a 1 -d 0 -s 100

# Set PWM to 1000 in digital open-loop mode
python app.py rmcs-3001 -p COM3 -m 2 -a 1 -s 1000

# Set a movement limit in mode 1 and read before/after values
python app.py rmcs-3001 -p COM3 -m 1 -l 500 -v

# Read the controller status registers
python app.py rmcs-3001 -p COM3 -v

# Change the current slave ID from 1 to 5
python app.py rmcs-3001 -p COM3 -i 1 -n 5
```

Changing `--new-id` exits after the ID write. The tool deliberately does not automatically reconnect using the new ID.

### RMCS-3001 register map

| Name | Address | Access | Configured range | Description |
| --- | ---: | --- | --- | --- |
| `device_id` | `0x00` | RW | `1-247` | Modbus slave address stored to EEPROM |
| `control_mode` | `0x02` | RW | 16-bit packet | Upper byte is mode `0-4`; lower byte contains enable, brake, and direction |
| `pwm` | `0x04` | RW | `0-4800` | PWM for digital open, analog closed, and analog minimum-speed modes |
| `frequency` | `0x06` | RW | `0-400` | Frequency in Hz for digital closed-loop mode |
| `speed_feedback` | `0x08` | R | `0-65535` | Current motor speed feedback in Hz |
| `current_feedback` | `0x0A` | R | `0-65535` | Current feedback value |
| `movement_limit` | `0x0C` | RW | `-32767` to `32767` | Movement limit for digital closed-loop mode |

## RMCS-6611 usage

The RMCS-6611 profile can enable or disable RS-485 control, stop or drive the motor, set speed, and read feedback.

| Option | Values | Description |
| --- | --- | --- |
| `-e`, `--enable-modbus` | `1-2` | `1`: Enable RS-485 control; `2`: Disable RS-485 control |
| `-a`, `--action` | `0-3` | `0`: Stop/disable; `1`: Forward; `2`: Reverse; `3`: Brake |
| `-s`, `--speed` | `0-6000` | Target motor speed in RPM |
| `-r`, `--read` | Flag | Read speed, current, and voltage feedback |

Examples:

```sh
# Enable RS-485 control
python app.py rmcs-6611 -p COM3 -e 1

# Drive forward at 1200 RPM
python app.py rmcs-6611 -p COM3 -e 1 -a 1 -s 1200

# Read all supported feedback registers
python app.py rmcs-6611 -p COM3 -r

# Stop the motor
python app.py rmcs-6611 -p COM3 -a 0
```

### RMCS-6611 register map

| Name | Address | Access | Configured range | Description |
| --- | ---: | --- | --- | --- |
| `enable_modbus` | `0xB6` | RW | `1-2` | `1`: Enable RS-485 control; `2`: Disable RS-485 control |
| `control_motor` | `0x66` | RW | `0-3` | `0`: Stop; `1`: Forward; `2`: Reverse; `3`: Brake |
| `set_speed` | `0x56` | RW | `0-6000` | Target motor speed in RPM |
| `speed_feedback` | `0x5F` | R | `0-6000` | Actual motor speed in RPM |
| `current_feedback` | `0xC6` | R | `0-50` raw | Raw feedback is divided by 10 for display as amps |
| `voltage_feedback` | `0xC8` | R | `0-500` raw | Raw feedback is divided by 10 for display as volts |

Addresses shown above are the register addresses used directly by the CLI.

## Behavior and safety notes

- The script validates that the requested serial port can be opened before connecting.
- Read operations retry holding-register reads three times with a 0.25-second delay between attempts.
- The script prefers the active PyModbus signature and supports `device_id`, `slave`, or `unit` keyword names. It falls back to `slave` for older-compatible behavior.
- Signed 16-bit values are converted by `parse_signed_value` when a register range has a negative lower bound.
- RMCS-3001 writes a movement limit as an unsigned 16-bit representation, and restores it as a signed integer when reading if the configured range includes negative values.
- RMCS-6611 feedback scaling: current and voltage register values are divided by 10 for display.
- The RMCS-3001 `--speed` option warns when outside the configured PWM or frequency range but does not reject the write.
- No operation or only `--verbose` behavior is not a write for the RMCS-6611; `-v` dumps readable registers when no write/read action is requested.
- Modbus writes can change motor behavior. Verify voltage, wiring, limits, emergency stop arrangements, slave ID, and operating mode before starting a motor.
