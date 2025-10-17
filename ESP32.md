ESP32 Stepper Controller — Usage Guide

This document explains how to use `esp32.py` (the `ESP32Stepper` class) from the Rpi5Client project. It covers the API, common examples, error modes, testing guidance, and troubleshooting.

## Overview

`esp32.py` provides a small, high-level controller for an ESP32-based stepper controller over a USB serial port. It exposes methods to connect/disconnect, enable/disable the motor, move relative or absolute, change speed and microsteps, choose movement modes, read status, and wait for motion to finish.

Primary class

- `ESP32Stepper(port: str = "/dev/ttyUSB0", baudrate: int = 115200, timeout: float = 2.0)`
  - `port`: serial device path or name
  - `baudrate`: serial speed
  - `timeout`: read/write timeout in seconds

## Connecting and context manager

The recommended pattern is to use the class as a context manager so resources are cleaned up automatically:

```python
from esp32 import ESP32Stepper

with ESP32Stepper(port="/dev/ttyUSB0", baudrate=115200) as stepper:
    # stepper is connected and ready
    ok = stepper.enable()
    if ok:
        print("Enabled")
    else:
        print("Enable command failed")
# exiting the `with` block disconnects the serial port and attempts a safe stop
```

Alternatively, call `connect()` / `disconnect()` manually:

```python
stepper = ESP32Stepper(port="/dev/ttyUSB0")
if stepper.connect():
    try:
        stepper.enable()
        stepper.move_steps(1000)
        stepper.wait_until_idle()
    finally:
        stepper.disconnect()
else:
    print("Could not connect to ESP32")
```

## Commands (return values and errors)

All high-level command methods return `True` on success and `False` on failure (for example, when the serial transport is not available or the device responded with an unexpected reply). They raise Python exceptions only for parameter validation errors.

- `enable() -> bool` — enable the motor
- `disable() -> bool` — disable the motor
- `stop() -> bool` — immediate stop
- `home() -> bool` — perform homing
- `move_steps(steps: int) -> bool` — relative move by `steps` (can be negative)
- `goto(position: int) -> bool` — move to absolute `position`
- `set_speed_us(microseconds: int) -> bool` — set per-step microsecond timing (valid range 100-10000). Raises `ValueError` if out of range.
- `set_microsteps(microsteps: int) -> bool` — set microstepping to one of (1,2,4,8,16,32,64,256). Raises `ValueError` for invalid values.
- `set_mode(mode: str) -> bool` — set movement mode; valid values: `STEALTH`, `INTERPOLATED`, `CONTINUOUS` (case-insensitive). Raises `ValueError` if invalid.
- `status() -> Optional[dict]` — request device status. Returns a dict with parsed keys on success (e.g., `Moving`, `Enabled`, `Position`, `Target`, `Speed`, `Microsteps`, `Mode`) or `None` on unexpected replies or parsing errors.
- `wait_until_idle(interval: float = 0.1, timeout: float = 60.0) -> bool` — polls `status()` until `Moving` is `False` or `timeout` expires. Returns `True` if idle, `False` on timeout.

Parameter-validation exceptions to expect:
- `set_speed_us` raises `ValueError` for values outside 100-10000.
- `set_microsteps` raises `ValueError` for unsupported microstep values.
- `set_mode` raises `ValueError` for unsupported mode strings.

Non-exception failure mode:
- Most commands (enable/disable/move/etc.) return `False` instead of raising when the serial port is not open or the device response is missing/unexpected.

## Status response format

The ESP32 firmware responds to a `STATUS` command with a single-line string starting with `STATUS:` followed by comma-separated `key=value` pairs. Example:

```
STATUS:Moving=false, Enabled=true, Position=123, Target=150, Speed=1000, Microsteps=16, Mode=STEALTH
```

`status()` returns a dict with sensible Python types:
- boolean fields: `true`/`false` -> `True`/`False`
- integer fields: `Position`, `Target`, `Speed`, `Microsteps` -> `int`
- other fields remain strings

If parsing fails (for example a non-integer in an integer field), `status()` returns `None`.

## Testing

This repository contains a focused test suite that mocks the serial port and runs all logic without hardware.

- Tests live in `tests/test_esp32.py` and are run via the test runner: `run_esp32_tests.py`.
- The runner writes:
  - `test_report_esp32.txt` — human readable run log
  - `test_report_esp32.json` — JSON summary with per-test details

Run the tests from the `Rpi5Client` folder:

```bash
python3 run_esp32_tests.py
```

If a test fails, prefer fixing `esp32.py` (the implementation) rather than modifying tests, unless the test is demonstrably incorrect.

## Troubleshooting

- If `connect()` fails:
  - Check that `port` is correct and the device is attached.
  - Verify permissions for the serial port (you may need to be in the `dialout` group or run with appropriate permissions).
  - Confirm the firmware on the ESP32 uses the expected `STATUS` handshake.

- If commands silently return `False`:
  - The driver expects the device to reply with lines starting with `OK:`. If the device replies differently, the command will be considered a failure.

- For hardware debugging, consider using a serial terminal (e.g., `screen` or `picocom`) to observe raw responses.

## Example: scripted move

```python
from esp32 import ESP32Stepper

stepper = ESP32Stepper(port="/dev/ttyUSB0")
if not stepper.connect():
    raise RuntimeError("Failed to connect to ESP32")

try:
    if not stepper.enable():
        raise RuntimeError("Enable failed")

    if not stepper.set_speed_us(500):
        raise RuntimeError("Set speed failed")

    if not stepper.move_steps(2000):
        raise RuntimeError("Move failed")

    # Wait until finished
    if not stepper.wait_until_idle():
        raise RuntimeError("Move didn't finish in time")
finally:
    stepper.disconnect()
```

## Contributing improvements

- If you add new commands or change response formats, update the tests under `tests/test_esp32.py` to reflect the new expected behavior.
- Keep tests deterministic: the repository's tests mock the serial layer to avoid flakiness.

---

If you'd like, I can also add a short example script into the repo (e.g., `examples/move_demo.py`) that demonstrates a simple move using a physical ESP32 attached to `/dev/ttyUSB0`. Let me know if you want that and which device path you use.
