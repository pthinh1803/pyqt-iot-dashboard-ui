# UI Architecture

## Main Window Areas

| Area | Purpose |
| --- | --- |
| Header | Project title and author information |
| Device Control Group | Buttons for lamp, fan, and TV |
| Sensor Group | Numeric displays for temperature, humidity, and light |
| Chart Group | Embedded Matplotlib chart container |

## Design Approach

- Use Qt Designer for layout composition.
- Convert UI definition into a Python UI class for runtime use.
- Keep behavior in the main application class.
- Use a timer to drive simulated realtime updates.

## Separation Of Concerns

```mermaid
flowchart LR
    UIFile["Qt Designer UI"] --> Generated["Generated UI class"]
    Generated --> MainWindow["MainWindow behavior"]
    MainWindow --> Devices["Device state"]
    MainWindow --> Chart["Chart rendering"]
    MainWindow --> Sensors["Sensor values"]
```
