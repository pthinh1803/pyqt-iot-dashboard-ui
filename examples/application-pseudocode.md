# Application Pseudocode

```text
create application
create main window
load generated UI

initialize device states to off
connect each button to its toggle handler

create chart figure
embed chart canvas into chart container

start timer:
  every second:
    produce sensor values
    update numeric displays
    append history
    trim history to latest N points
    redraw chart

show window
run event loop
```
