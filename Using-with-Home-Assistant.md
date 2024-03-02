# Finding The Scan Codes
There is a sensor in the remote device called `Key Press` that will always show the last key pressed (at device start it is set to `None`).  You can press remote keys and see the result there.  Long key presses (those that are held longer than the threshold you set in `LONG_PRESS_THRESHOLD`), are sent with `-L` at the end of it (so `46-L` instead of `46`).  That's how Home Assistant can tell the difference between a long and a short press.

# Home Assistant Automation
To get Home Assistant to do something, you need to setup an automation that is triggered by the key press sensor.  Below is an example (this is the complete setup for my Vero 4K+ remote).  The other important thing to note is that the automation is setup in `queued` mode to allow for the possibility that a remote press will come in before the automation is done executing. In that case `queued` mode will hold that press until the automation is done and then run the automation again.

```
alias: Living Room Remote RP2040
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.living_room_remote_key_press
condition: []
action:
  - choose:
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '41' }}"
        sequence:
          - service: script.uc_general_power
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '41-L' }}"
        sequence:
          - service: script.uc_change_activity_to_tv
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '82' }}"
        sequence:
          - service: script.uc_general_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '82-L' }}"
        sequence:
          - service: script.uc_general_channel_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '81' }}"
        sequence:
          - service: script.uc_general_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '81-L' }}"
        sequence:
          - service: script.uc_general_channel_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '80' }}"
        sequence:
          - service: script.uc_general_left
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '79' }}"
        sequence:
          - service: script.uc_general_right
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '40' }}"
        sequence:
          - service: script.uc_general_select
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '36' }}"
        sequence:
          - service: script.uc_general_back
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '46' }}"
        sequence:
          - service: script.uc_bravia_volume_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '46-L' }}"
        sequence:
          - service: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '45' }}"
        sequence:
          - service: script.uc_bravia_volume_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '45-L' }}"
        sequence:
          - service: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '205' }}"
        sequence:
          - service: script.uc_general_playpause
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '38' }}"
        sequence:
          - service: script.uc_general_stop
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '6' }}"
        sequence:
          - service: script.uc_general_menu
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '6-L' }}"
        sequence:
          - service: script.uc_change_activity
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '12' }}"
        sequence:
          - service: script.uc_general_info
            metadata: {}
            data: {}
mode: queued
max: 10
```