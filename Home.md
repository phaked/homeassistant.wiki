# Sleep timer app
[[/images/timer.png]]

***

## About
This app allows you to generate and control a sleep timer for Home Assistant entities.
You can control the timer using a Lovelace UI entities card. Check out the examples folder.

## Requirements
* Home Assistant 0.113.1 (tested)
* Home Assistant 4.0.3 (tested)

## Installation
Copy example/sleep_timer/sleep_timer.yaml to your Home Assistant config directory.

Copy examples/sleep_timer/sleep_timer.py to your appdaemonn/apps directory.

Append the lines in examples/sleep_timer/apps.yaml to the appdaemon/apps.yaml.

Replace the entities switch.bedroom_media_switch and light.bedroom_light with the entities that should be turned off.

```yaml
  shutdown_entities:
    - switch.bedroom_media_switch
    - light.bedroom_light

```

Add the the sleep timer package to the Home Assistant configuration.yaml
```yaml

homeassistant:
  packages:
    sleep_timer: !include sleep_timer.yaml

```

Restart Home Assistant.

Open the Lovelace UI and add a Manual card. 

Copy the lines of examples/sleep_timer/sleep_timer_card.yaml to the web editor and save the card.

## Troubleshooting
Check the Home Assistant and AppDaemon logs for error and info messages.