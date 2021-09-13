I personally think this would maximize productivity when coding

```
swipe:
  3:
    left:
      command: "xdotool key alt+Shift+Tab" 
    right:
      command: "xdotool key alt+Tab" 
    up:
      command: "xdotool key super"
    down:
      command: "xdotool key super" 
    
  4:
    left:
      command: "xdotool key ctrl+alt+Down" # Switch to next workspace
      keypress:
        LEFTSHIFT: 
          window: 'next' # Move window to next workspace
        LEFTMETA:
          command: 'xdotool key --clearmodifiers super+ctrl+Left' # Move window to left side
    right:
      command: "xdotool key ctrl+alt+Up" # Switch to previous workspace
      keypress:
        LEFTSHIFT: 
          window: 'prev' # Move window to previous workspace
        LEFTMETA:
          command: 'xdotool key --clearmodifiers super+ctrl+Right'  # Move window to right side
    up:
      command: 'xdotool key Control_L+F10' # Workspace overview
      keypress:
        LEFTMETA:
          window:
            maximized: 'toggle' # Toggle Maximize/Unmaximize Window
    down:
      command: 'xdotool key Shift_L+Alt_L+Tab' #aaaaa
      keypress:
        LEFTMETA:
          window: 'close' # Close window
pinch:
  in:
    command: "xdotool keydown ctrl click 4 keyup ctrl" # Zoom in
  out:
    command: "xdotool keydown ctrl click 5 keyup ctrl" # Zoom out
plugin:
  inputs:
    libinput_command_input:
      show-keycodes: true
interval:
  pinch: 0.5
#required packages: keyPress, workspace..
```

