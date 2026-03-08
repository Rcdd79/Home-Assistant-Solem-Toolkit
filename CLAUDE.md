# CLAUDE.md — Home Assistant Solem Toolkit

This file provides guidance for AI assistants working in this repository.

## Project Overview

This is a **Home Assistant custom integration** (HACS-compatible) for controlling **Solem Watering Bluetooth Low Energy (BLE) Controllers**, specifically tested with the BL-IP model.

The integration is a pure **service toolkit**: it exposes Home Assistant services that callers invoke directly, passing the device MAC address each time. There is no UI, no config flow, and no entity registration.

- **Domain:** `solem_toolkit`
- **Version:** 1.0.0
- **License:** MIT
- **Codeowner:** @hcraveiro
- **HACS category:** Integration

---

## Repository Structure

```
Home-Assistant-Solem-Toolkit/
├── CLAUDE.md                              # This file
├── README.md                              # User-facing documentation
├── LICENSE                                # MIT License
├── hacs.json                              # HACS configuration (render_readme: true)
└── custom_components/
    └── solem_toolkit/
        ├── __init__.py                    # Integration entry point; registers services
        ├── const.py                       # Defines DOMAIN = "solem_toolkit"
        ├── manifest.json                  # HA manifest (version, dependencies, codeowners)
        ├── services.py                    # All 8 async service handler functions
        └── services.yaml                  # Service schema definitions (fields + examples)
```

There are no subdirectories beyond the above, no tests directory, and no build system.

---

## Key Files

### `custom_components/solem_toolkit/__init__.py`
Entry point called by Home Assistant on startup. Calls `async_setup_services(hass)` to register all services and returns `True`.

### `custom_components/solem_toolkit/const.py`
Single constant: `DOMAIN = "solem_toolkit"`. Import from here whenever the domain string is needed.

### `custom_components/solem_toolkit/services.py`
Contains all BLE communication logic. Each service is an `async def async_<service_name>(call: ServiceCall)` function. The module-level `async_setup_services(hass)` function registers all handlers via `hass.services.async_register`.

### `custom_components/solem_toolkit/services.yaml`
Declares the schema for each service (field names, descriptions, examples). Home Assistant uses this to render the Developer Tools UI. Keep this in sync with any changes to service parameters in `services.py`.

### `custom_components/solem_toolkit/manifest.json`
Home Assistant integration manifest. Contains `version`, `requirements`, and `codeowners`. Update `version` when releasing.

---

## Services Reference

All services require the `device_mac` field (MAC address string, e.g. `"00:11:22:33:44:55"`).

| Service name | Extra fields | Description |
|---|---|---|
| `list_characteristics` | — | Logs all BLE services and characteristics for debugging |
| `turn_off_permanent` | — | Permanently disables the sprinkler |
| `turn_off_x_days` | `days` (int) | Disables the sprinkler for N days |
| `turn_on` | — | Enables the sprinkler |
| `sprinkle_station_x_for_y_minutes` | `station` (int, 1-based), `minutes` (int) | Runs a specific station for N minutes |
| `sprinkle_all_stations_for_y_minutes` | `minutes` (int) | Runs all stations for N minutes |
| `run_program_x` | `program` (int) | Executes a stored program by ID |
| `stop_manual_sprinkle` | — | Stops any currently running manual watering |

---

## BLE Communication Protocol

Understanding the binary protocol is essential when modifying or adding services.

**Characteristic UUID:** `108b0002-eab5-bc09-d0ea-0b8f467ce8ee`

**Command structure** — 7-byte big-endian packet:
```python
struct.pack(">HBBBH", 0x3105, <cmd_byte>, <param1>, <param2>, <param3_16bit>)
```

| Field | Type | Notes |
|---|---|---|
| `0x3105` | uint16 BE | Fixed preamble for all commands |
| cmd_byte | uint8 | Identifies the operation (see table below) |
| param1 | uint8 | Typically station number or `0x00` |
| param2 | uint8 | Typically day count or program ID or `0x00`/`0xff` |
| param3 | uint16 BE | Duration in seconds (`minutes * 60`) or `0x0000` |

**Known command bytes:**

| cmd_byte | Operation |
|---|---|
| `0xc0` | Turn off (permanent: param2=`0x00`; days: param2=days count) |
| `0xa0` | Turn on |
| `0x11` | Sprinkle all stations (param3 = duration in seconds) |
| `0x12` | Sprinkle specific station (param1 = station, param3 = duration in seconds) |
| `0x14` | Run program (param2 = program ID) |
| `0x15` | Stop manual sprinkle (param2 = `0xff`) |

**Commit command** — must be sent after every control command:
```python
struct.pack(">BB", 0x3b, 0x00)
```

**Typical service flow:**
1. Connect with `async with BleakClient(device_mac, timeout=20.0) as client:`
2. Check `client.is_connected`
3. Build command with `struct.pack`
4. `await client.write_gatt_char(characteristic_uuid, command)`
5. Build and send commit command
6. Log success or error

---

## Code Conventions

- **Async-first:** All service handlers are `async def`. Never use blocking calls inside them.
- **Logging:** Use `_LOGGER = logging.getLogger(__name__)` at module level. Use `_LOGGER.debug` for operational steps, `_LOGGER.info` for characteristic listings, `_LOGGER.error` for connection failures.
- **Naming:** Service handler functions follow the pattern `async_<service_name>`. Registration helper is `async_setup_services`.
- **Imports:** `DOMAIN` is always imported from `.const`. BLE client from `bleak`. HA types from `homeassistant.core`.
- **Bitmask safety:** When packing integer parameters into fixed-width fields, always mask: `station & 0xFF`, `days & 0xFF`, `(minutes * 60) & 0xFFFF`.
- **No config entries:** This integration uses the legacy `async_setup(hass, config)` path (not `async_setup_entry`). Do not introduce config flow without redesigning the integration.

---

## Development Workflow

### Installation for testing
1. Copy `custom_components/solem_toolkit/` into your Home Assistant `config/custom_components/` directory.
2. Add `solem_toolkit:` to `configuration.yaml`.
3. Restart Home Assistant.
4. Call services from Developer Tools > Services.

### Adding a new service
1. Implement `async def async_<new_service>(call: ServiceCall)` in `services.py` following the existing pattern.
2. Register it in `async_setup_services` at the bottom of `services.py`.
3. Add its schema entry to `services.yaml`.
4. Update `README.md` Services section.
5. Bump `version` in `manifest.json`.

### Debugging BLE issues
- Call `list_characteristics` service first to verify the device is reachable and inspect its characteristic UUIDs.
- Enable debug logging in Home Assistant by adding to `configuration.yaml`:
  ```yaml
  logger:
    default: warning
    logs:
      custom_components.solem_toolkit: debug
  ```

### No automated tests
There is currently no test suite. Manual testing against a physical BL-IP device is the verification method. If adding tests, use `pytest-homeassistant-custom-component` and mock `BleakClient`.

---

## Dependencies

Declared in `manifest.json` and installed automatically by Home Assistant:

| Package | Minimum version | Purpose |
|---|---|---|
| `bleak` | `>=0.22.3` | BLE communication (connect, write GATT characteristics) |
| `dbus_fast` | `>=2.33.0` | DBus backend for Bluetooth on Linux |

Do not pin exact versions — Home Assistant manages the environment.

---

## Release Process

1. Update `version` in `manifest.json`.
2. Commit and tag the release on `master`/`main`.
3. HACS will detect the new GitHub release automatically.

---

## Important Constraints

- **No persistent state:** MAC addresses are passed per-call; the integration stores nothing between calls.
- **Single characteristic:** All commands go to the same GATT characteristic UUID. Do not change this UUID unless verified against a real device.
- **Byte order:** All multi-byte values are **big-endian** (`>`). Do not switch to little-endian.
- **Commit required:** Every control command must be followed by the `0x3b 0x00` commit packet or the device will not act on the command.
- **Timeout:** BLE connection timeout is 20 seconds. Do not lower this; BLE discovery can be slow.
