# Sleep timer app
[[/images/timer.png]]

***

## About
This app allows you to generate and control a sleep timer for Home Assistant entities.
You can control the timer using a Lovelace UI entities card. Check out the examples folder.

## Requirements
Home Assistant 0.113.1 (might also work with earlier and later versions)
Home Assistant 4.0.3 (might also work with earlier and later versions)

## Installation


Add the the sleep timer package to the configuration.yaml
```yaml

homeassistant:
  packages:
    sleep_timer: !include sleep_timer.yaml

```