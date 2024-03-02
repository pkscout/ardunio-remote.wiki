# Finding The Scan Codes
There is a sensor in the remote device called `Key Press` that will always show the last key pressed (at device start it is set to `None`).  You can press remote keys and see the result there.  Long key presses (those that are held longer than the threshold you set in `LONG_PRESS_THRESHOLD`), are sent with `-L` at the end of it (so `46-L` instead of `46`).  That's how Home Assistant can tell the difference between a long and a short press.

# Home Assistant Automation
To get Home Assistant to do something, you need to setup an automation that is triggered by the key press sensor.  Below is an example.  The other important thing to note is that the automation is setup in `queued` mode to allow for the possibility that a remote press will come in before the automation is done executing. In that case `queued` mode will hold that press until the automation is done and then run the automation again.

```
alias: Living Room Remote
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.remote_lr_key_press
condition: []
action:
  - choose:
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '1' }}"
        sequence:
          - service: script.uc_general_power
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '1-L' }}"
        sequence:
          - service: script.uc_change_activity_to_tv
            metadata: {}
            data: {}
          - service: script.uc_general_power
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '103' }}"
        sequence:
          - service: script.uc_general_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '103-L' }}"
        sequence:
          - service: script.uc_general_channel_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '108' }}"
        sequence:
          - service: script.uc_general_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '108-L' }}"
        sequence:
          - service: script.uc_general_channel_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '105' }}"
        sequence:
          - service: script.uc_general_left
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '106' }}"
        sequence:
          - service: script.uc_general_right
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '28' }}"
        sequence:
          - service: script.uc_general_select
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '158' }}"
        sequence:
          - service: script.uc_general_back
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '13' }}"
        sequence:
          - service: script.uc_bravia_volume_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '13-L' }}"
        sequence:
          - service: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '12' }}"
        sequence:
          - service: script.uc_bravia_volume_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '12-L' }}"
        sequence:
          - service: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '164' }}"
        sequence:
          - service: script.uc_general_playpause
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '128' }}"
        sequence:
          - service: script.uc_general_stop
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '46' }}"
        sequence:
          - service: script.uc_general_menu
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '46-L' }}"
        sequence:
          - service: script.uc_change_activity
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == '23' }}"
        sequence:
          - service: script.uc_general_info
            metadata: {}
            data: {}
mode: queued
max: 10
```