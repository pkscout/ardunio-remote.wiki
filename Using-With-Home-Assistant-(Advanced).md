# Using as a Universal Remote
Home Assistant is able to control a lot of different devices, and in my case all my AV gear can be controlled with HA integrations.  It is possible to get/build an IR blaster/learner for HA, so you could extend this to things that aren't directly supported by HA.  In my case I have two (sort of three) "setups" I need to control:

- Kodi Media Center running on an OSMC Vero V
- AppleTV
- Bravia TV (this is the sort of - I really only need to power it on, switch inputs, and control the volume. But sometimes I need to get to the settings for the TV too).

#Using State
The key to using this as a universal remote is to have a way of setting a state for the remote and then using that to tell HA what action to take.  To do that I created a text input helper and then some scripts to change the state as needed.  For example, here's the script that changes to the AppleTV.  It changes the state of the input helper, switches the HDMI input, and wakes up the AppleTV.
```
alias: UC Change Activity to AppleTV
sequence:
  - if:
      - condition: device
        type: is_off
        device_id: c68b5776c0d3bddb72475d3340f2c822
        entity_id: 222e56368eef0909f29b1d5ee3d3e271
        domain: remote
    then:
      - stop: tv off
  - service: input_text.set_value
    target:
      entity_id: input_text.uc_activity
    data:
      value: appletv
  - service: script.uc_bravia_hdmi4
    data: {}
  - service: script.uc_appletv_wake
    data: {}
mode: single
icon: mdi:remote
```
# Mapping Remote Keys
Every remote key is mapped to a script that figures out what to do based on the state of the input helper.  So here's the `Down` key:
```
alias: UC General Down
sequence:
  - if:
      - condition: device
        type: is_off
        device_id: c68b5776c0d3bddb72475d3340f2c822
        entity_id: 222e56368eef0909f29b1d5ee3d3e271
        domain: remote
    then:
      - stop: tv off
  - choose:
      - conditions:
          - condition: state
            entity_id: input_text.uc_activity
            state: kodi
        sequence:
          - service: script.uc_kodi_down
            data: {}
      - conditions:
          - condition: state
            entity_id: input_text.uc_activity
            state: appletv
        sequence:
          - service: script.uc_appletv_down
            data: {}
      - conditions:
          - condition: state
            entity_id: input_text.uc_activity
            state: bravia
        sequence:
          - service: script.uc_bravia_down
            data: {}
mode: single
icon: mdi:remote
```
# Actually Doing Something
As you can see, this is a bit of a rabbit hole.  This script in turn calls another script based on the state.  **That** script is the one that actually does something.
```
alias: UC AppleTV Down
sequence:
  - service: remote.send_command
    data:
      num_repeats: 1
      delay_secs: 0.4
      hold_secs: 0
      command: down
    target:
      entity_id: remote.appletv_4k
mode: single
icon: mdi:remote
```
# Toggling State
Because I really only have two activities and am trying to use a 13 button remote, rather than dedicating buttons (or long presses) to switch to an activity, I have a long press on the menu button toggle between the AppleTV and the Vero V.  If you have a bunch of activities, you might need to find a remote with some spare buttons.
```
alias: UC Change Activity
sequence:
  - if:
      - condition: state
        entity_id: input_text.uc_activity
        state: kodi
    then:
      - service: script.uc_change_activity_to_appletv
        metadata: {}
        data: {}
    else:
      - service: script.uc_change_activity_to_kodi
        data: {}
mode: single
```
I have the Bravia controls set behind a long press on the home button, but I almost never need it.  The "kodi" and "appletv" states use the Bravia volume controls, and the activity scripts use the Bravia input controls.  So I never have to use the "bravia" state much.  As an added bonus, the Sony ATMOS sound bar I have is controlled via HDMI-CEC, so it turns on when the TV turns on, turns off when the TV turns off, and accepts volume commands from the Bravia.  Which is good, as the soundbar only has IR control natively.