```
swipe:
  3:
    left:
      command: "xdotool key alt+Shift+Tab" 
    right:
      command: "xdotool key alt+Tab" 
    up:
      window:
        maximized: toggle
    down:
      command: "xcdotool key super+h" #hide
    
  4:
    left:
      command: "xdotool key ctrl+alt+Up" # Switch to prev
      keypress:
        LEFTSHIFT: 
          window: 'prev' # nove window to prev
        LEFTCTRL:
          command: 'xdotool key super+Left' # Move window to left side
    right:
      command: "xdotool key ctrl+alt+Down" # Switch to next
      keypress:
        LEFTSHIFT: 
          window: 'next' # Move window to next
        LEFTCTRL:
          command: 'xdotool key super+Right'  # Move window to right side
    up:
      command: "xdotool key super"
    down:
      command: "xdotool key super" 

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
```
install the following
https://github.com/iberianpig/fusuma-plugin-wmctrl
https://github.com/iberianpig/fusuma-plugin-keypress
  