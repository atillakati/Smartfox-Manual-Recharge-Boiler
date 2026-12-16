# Smartfox manual Recharge Boiler
Boiler Heating Element Control (manual recharge), a simple HA automation solution to manually recharge the Smartfox boiler element.

The Smartfox control is annoying with its opaque documentation and unreliable functionality. Since I never want to be in a situation again where there's no hot water for showering, I built an automation in HA that ensures you can have hot showers every day. Especially during the dark lull (winter)...

**Version:** 1.4.0
**Date:** 2026-12-16

This automation supplements PV surplus heating within a weekly schedule, up to the configured amount of energy per heating day.

### Features

- **Time control:** Via a Home Assistant schedule. 
- **Dynamic kWh top-up:** Uses measured energy and remaining time to calculate the target power in whole percent.
- **Optional mid-tank sensor:** A valid reading of 45 °C or higher blocks new starts for both scheduled top-up and minimum-temperature heating. Once heating starts, reaching 45 °C does not stop it or prevent it from resuming after a temperature pause.
- **Temperature limit:** Applies to both kWh top-up and minimum-temperature heating. The power limit starts tapering 5 °C below the configured boiler cutoff, pauses at 0 % in manual mode 2 °C below the cutoff, and allows heating to resume at or below 3 °C below the cutoff. With the default cutoff of 58 °C, these thresholds are 53 °C, 56 °C, and 55 °C respectively. A warm boiler can finish the scheduled window below its kWh target.
- **Minimum temperature:** Independent of the schedule and kWh target, requests 50 % when the temperature drops below the minimum, until minimum temperature + 3 K is reached. A value of 0 disables this feature.
- **Off mode:** Top-up and minimum-temperature heating are blocked when the boiler is switched off. 
- **Priority:** Off mode takes precedence over minimum temperature, which takes precedence over kWh top-up.
- **Operating mode:** Manual during top-up, then back to PV automatic mode.
  

### Installation

You can add the blueprint in HA via *Settings → Automations & Scenes → Blueprints → Import* Blueprint using this URL. 
  
You also can use the 'Import Blueprint' button below:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fatillakati%2FSmartfox-Manual-Recharge-Boiler%2Fblob%2Fmain%2Fsmartfox_boiler_dynamische_nachladung.yaml)

In the automation, select a dedicated **Number** helper under **Helfer – Letzte manuelle Soll-Leistung**. Create it with minimum **0**, maximum **100**, and step **1**. Leave `initial` unset if you configure the helper in YAML so that Home Assistant restores the last power setting after a restart. While manual heating is active, a stored value of 0 keeps the pause in effect until the restart temperature is reached.

Select a boiler temperature sensor that reports in °C and enter the device's cutoff under **Maximale Kesseltemperatur**. When upgrading from 1.3.0, review this new setting. It replaces the three individually configured thresholds.

Under **Mid-Kesseltemperatur (optional)**, select a sensor that measures the temperature in the middle of the tank in °C. Leave the field empty to keep the previous behavior. The automation checks the reading on its usual triggers, including every five minutes. If the reading is missing or invalid, the automation behaves as if the field were empty.

### Notes

You will need an existing modbus connection to the SmartFox controller.
```yaml
# modbus tcp connection to Smartfox controller
modbus:
 - type: tcp
   name: "smartfox_modbus"
   host: <your smartfox IP>
   port: 502

   switches:
    - name: smartfox_verbrauchsregler_mode
      unique_id: smartfox_verbrauchsregler_mode
      address: 42560
      write_type: holdings
      command_on: 2
      command_off: 0
      verify:
        input_type: holding
        state_on: 2
        state_off: [0,1]
```

A second `input_boolean` helper is required for the 3 K minimum-temperature hysteresis. Invalid readings from the main boiler sensor or invalid settings end active manual top-up and return control to PV automatic mode. The device's own temperature limit always takes precedence. A device-side safety/fallback mechanism is recommended in case of a Home Assistant or Modbus outage.

### Changelog

- **1.4.0:** The optional mid-tank sensor blocks new starts at 45 °C or above. Missing or invalid readings are ignored.
- **1.3.0:** Temperature-based power limit and 0 % pause with hysteresis.
- **1.2.0:** Boiler off-mode interlock and mode sensor input.
- **1.1.0:** Optional minimum temperature with 3 K hysteresis, additional temperature sensor and state helper.
- **1.0.0:** Schedule, dynamic kWh top-up, Modbus control.
