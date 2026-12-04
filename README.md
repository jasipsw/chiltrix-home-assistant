# Chiltrix CX50-2 Home Assistant Integration & Optimization Suite

My Home Assistant configuration for monitoring, analyzing, and optimizing **Chiltrix air-to-water heat pumps** (specifically the **CX50-2**) over **Modbus TCP**, alongside real-time thermal energy, COP, defrost tracking, and hydronic energy-balance dashboards.

> **Goal:** Provide a clean, reproducible reference implementation for Home Assistant users to use as a starting point for their own implementations—and encourage the Home Assistant support and documented Modbus register specifications.

## Repository Contents
- `modbus.yaml` — Core Modbus TCP sensor & register polling (supply/return temps, outdoor ambient, compressor Hz, water flow, pump duty, operating mode, and fault registers).
- `secrets.yaml.example` — The device addresses `modbus.yaml` expects in your `secrets.yaml`.
- `packages/cx50_faults.yaml` & `custom_templates/cx50_faults.jinja` — Decodes the CX50 fault registers into named error codes, with a phone alert (see [Fault codes](#fault-codes-c83c86)).
- `packages/cx50_param_controls.yaml` — Input helpers and automations for safe parameter tuning.
- `packages/heat_pump_defrost_monitor.yaml` & `heat_pump_failure_alert.yaml` — Defrost cycle tracking and automated fault alerts.
- `sensors/template/` — Real-time thermal output (kW/BTU), instantaneous & rolling COP, house heat-loss coefficient (UA), cycle efficiency, and session logs.
- `dashboards/` — Lovelace YAML dashboards for **Energy Balance**, **Modbus Diagnostics**, and **Defrost Analysis**.

## Quick Start
1. Connect your Chiltrix RS-485 bus (`A+` / `B-`) to an RS-485-to-Ethernet Modbus TCP gateway (9600 baud, 8N1).
2. Copy the entries from `secrets.yaml.example` into your `secrets.yaml` and set the IP addresses of your own Modbus TCP gateway(s). `modbus.yaml` reads them with `!secret`, so the file itself needs no edits. Remove the two relay-board hubs from `modbus.yaml` if you don't have them.
3. Copy `modbus.yaml`, `packages/`, `custom_templates/`, and `sensors/template/` into your Home Assistant `/config` directory. Packages must be enabled (`homeassistant: packages: !include_dir_named packages`).
4. Check the configuration and restart Home Assistant.

## Fault codes (C83–C86)
The CX50 reports active errors in four 16-bit status registers, **C83–C86** (Modbus holding registers 283–286), with one bit per error code:

| Register | Bits hold |
|:--|:--|
| C83 | E1–E15 (bit *n* = E*n*; bit 0 unused) |
| C84 | E16, P1–P11, F1–F4 |
| C85 | F5–F13, P13, P14, E17, P12, P15 |
| C86 | F14, F15, P12 (heat recovery valve), P17–P19, F16, P9 (HMI communication) |

For example, C83 = `1024` (bit 10) is **E10, DHW temp sensor error**, and C86 = `1` (bit 0) is **F14, EC fan 1 fault**. Code names follow the error code list in the Chiltrix CX65 IOM, which uses the same controller. The layout was confirmed against faults logged on a CX50-2 with controller interface `HMI-P432-US-V1.9.6-W`; check it again if you run a different firmware/HMI release.

`packages/cx50_faults.yaml` provides:
- **`sensor.cx50_active_faults`** — number of active faults, with a `faults` list and a readable `summary` attribute.
- **`sensor.cx50_fault_codes`** — short codes only (e.g. `E10, F14`), blank when there is no fault. Useful as the `error_entity` of the [heat pump flow card](https://github.com/jasipsw/heat-pump-flow-card), which shows its error label whenever that entity is non-empty.
- **`automation.cx50_fault_alert`** — notification and logbook entry when a new code appears, and a logbook entry when it clears. It uses `notify.notify`; change it to your phone's notify service.

Faults can be brief and clear on their own, so the fault registers are polled every 30 s and keep long-term statistics, which preserves a record of short events.
