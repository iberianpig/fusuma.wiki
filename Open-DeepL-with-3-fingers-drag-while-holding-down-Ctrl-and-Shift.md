```yaml
swipe:
  3:
    begin:
      command: xdotool mousedown 1
    update:
      command: xdotool mousemove_relative -- $move_x, $move_y
      interval: 0.01
      accel: 2
    end:
      command: xdotool mouseup 1
      keypress:
        LEFTSHIFT+LEFTCTRL: &deepl
          command: |
            xdotool mouseup 1
            test -n "$(xsel -p)" && echo $(xsel -p)  | ruby -r 'erb' -ne 'puts ERB::Util.url_encode $_.chomp'  | xargs -I{} google-chrome  --incognito --app=deepl.com https://www.deepl.com/translator#en/ja/{}
          interval: 5
        LEFTCTRL+LEFTSHIFT:
          <<: *deepl
```