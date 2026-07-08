# Runtime Flow

## Startup

1. Create the Qt application.
2. Instantiate the main window.
3. Load generated UI elements.
4. Connect button click events.
5. Create a Matplotlib figure and embed it in the chart container.
6. Start a timer for periodic sensor updates.

## Timer Update

Every timer tick:

- Generate or receive sensor values.
- Update numeric displays.
- Append values to chart history arrays.
- Trim history to a fixed window.
- Clear and redraw chart.

## Device Toggle

Each device button toggles an internal boolean state and updates visible button text/style.
