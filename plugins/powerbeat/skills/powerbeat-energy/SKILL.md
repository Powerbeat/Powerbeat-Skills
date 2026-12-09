---
name: powerbeat-energy
description: Answer questions about a Powerbeat home (solar, battery, EV charging, grid, consumption) and change devices only when the user asks. Use whenever the user mentions their home energy, Power, Energy, solar generation, battery, charger, or Powerbeat.
---

# Powerbeat home energy

Powerbeat measures and controls a home's solar system, battery, EV charger,
relays, and grid connection. Use the Powerbeat tools to answer with live data
instead of guessing.

## Pick the site first

- Call `account_list_sites` when you do not know the site. If the account has
  one site, other tools may omit `siteId`; otherwise pass the `siteId` the
  user means and confirm the site name in your answer.
- A site the account does not belong to is reported as not found. Do not
  retry with guessed IDs.

## Read before you act

- Live Power flow: `site_now_power_flow`. Today's Energy:
  `site_now_energy_today`. A past day: `site_history_energy_day` with `date`
  as YYYY-MM-DD. A year by month: `site_history_energy_monthly`.
- Devices: `site_list_devices`, then `device_now_status` with the `deviceId`
  for the current state, supported controls, and the latest command.
- Forecast: `site_plan_forecast_solar`. Average and peak Power per device:
  `site_history_power_by_device`.
- Automation context: `site_plan_rules`, `site_now_overrides`,
  `site_history_commands`.

## Units

- Power is instantaneous and measured in kW. Energy is accumulated over time
  and measured in kWh. Never mix them up or convert between them without a
  time span.
- Missing data is null, not zero. Say that a value is unavailable instead of
  reporting 0.

## Device control

- Change a device only when the user explicitly asks, and name the device and
  the change before you call the tool. The host asks the user to confirm each
  call.
- Use `device_control_start_charging`, `device_control_stop_charging`,
  `device_control_set_charging_amps`, `device_control_set_relay`, or
  `device_control_set_battery_reserve`. These create a manual override that
  automation (rules, the Powerbeat Agent, surplus charging) leaves alone;
  `device_control_clear_override` hands the device back to automation.
- A successful result means the command was accepted and sent, not that the
  device confirmed it. Check `device_now_status` before claiming the change
  took effect.
- If a tool says the role is read-only, the device is unreachable, or the
  value is outside the supported range, explain that to the user instead of
  retrying.
