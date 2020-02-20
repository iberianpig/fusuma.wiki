# PopOS Default Gnome

Pinch : Maximize / Minimize

4 Finger Swipe Left/Right : Snap Left / Right

3 Finger Swipe Up/Down : Show/Hide Desktop

```
swipe:
  4:
    up:
      command: 'xdotool key Super+Down'
    down:
      command: 'xdotool key Super+Up'
    left:
      command: 'xdotool key Ctrl+Super+Left'
    right:
      command: 'xdotool key Ctrl+Super+Right'

  3:
    up:
      command: 'xdotool key Super+s'
    down:
      command: 'xdotool key Super+d'

pinch:
  in:
    command: 'xdotool key Ctrl+Super+Up'
    threshold: 0.75
  out:
     command: 'xdotool key ctrl+Super+Down'
     threshold: 0.75

threshold:
  swipe: 1
  pinch: 1

interval:
  swipe: 1
  pinch: 1
```