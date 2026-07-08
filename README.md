# PyQt IoT Dashboard UI

**Public portfolio showcase by Trương Phúc Thịnh**

This repository documents a desktop IoT dashboard prototype built with Qt Designer, PyQt, and Matplotlib.

> The private `.ui` and Python implementation files are intentionally excluded. This repo contains architecture, UI model, and pseudocode only.

## Project Goal

Build a desktop dashboard that can monitor simulated environment values, render realtime charts, and control simple devices from a graphical interface.

## Features

- Qt Designer-based UI concept.
- Device controls for lamp, fan, and TV.
- Simulated temperature, humidity, and light readings.
- Digital number displays for metrics.
- Embedded Matplotlib chart.
- Timer-driven realtime update flow.

## Runtime Overview

```mermaid
flowchart TD
    Start["Open PyQt MainWindow"] --> Timer["QTimer every 1s"]
    Timer --> Data["Generate or receive sensor data"]
    Data --> LCD["Update numeric displays"]
    Data --> History["Append history arrays"]
    History --> Chart["Redraw Matplotlib chart"]
    User["Button click"] --> Device["Toggle device state"]
    Device --> Style["Update button text/style"]
```

## Documentation

- [UI Architecture](docs/UI_ARCHITECTURE.md)
- [Runtime Flow](docs/RUNTIME_FLOW.md)
- [Widget Map](examples/widget-map.example.json)
- [Application Pseudocode](examples/application-pseudocode.md)

## Possible Extensions

- Replace simulated values with serial, MQTT, or Firebase data.
- Persist device state across sessions.
- Package as a Windows executable.
- Add alert thresholds and history export.
- Use a cleaner model-view separation for larger dashboards.
