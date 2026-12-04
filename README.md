# Chiltrix CX50-2 Home Assistant Integration & Optimization Suite

A community-built Home Assistant configuration for monitoring, analyzing, and optimizing **Chiltrix air-to-water heat pumps** (specifically the **CX50-2**) over **Modbus TCP**, alongside real-time thermal energy, COP, defrost tracking, and hydronic energy-balance dashboards.

> **Goal:** Provide a clean, reproducible reference implementation for Home Assistant users—and encourage the **Chiltrix engineering team** to offer official Home Assistant support and documented Modbus register specifications.

## Repository Contents
- `modbus.yaml` — Core Modbus TCP sensor & register polling (supply/return temps, outdoor ambient, compressor Hz, water flow, pump duty, operating mode, and fault codes).
- `packages/cx50_param_controls.yaml` — Input helpers and automations for safe parameter tuning.
- `packages/heat_pump_defrost_monitor.yaml` & `heat_pump_failure_alert.yaml` — Defrost cycle tracking and automated fault alerts.
- `sensors/template/` — Real-time thermal output (kW/BTU), instantaneous & rolling COP, house heat-loss coefficient (UA), cycle efficiency, and session logs.
- `dashboards/` — Lovelace YAML dashboards for **Energy Balance**, **Modbus Diagnostics**, and **Defrost Analysis**.

## Quick Start
1. Connect your Chiltrix RS-485 bus (`A+` / `B-`) to an RS-485-to-Ethernet Modbus TCP gateway (9600 baud, 8N1).
2. Update the placeholder host IP (`192.168.1.100`) and port (`502`) in `modbus.yaml`.
3. Copy `modbus.yaml`, `packages/`, and `sensors/template/` into your Home Assistant `/config` directory, check YAML configuration, and reload.
