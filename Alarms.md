# Alarms

## Unit Alarms

### `TIMELY` Alarms

Timely alarms should be looked at, but as their name implies are not as urgent as the others.
* `Reactor Lost`: In isolation this generally isn't a big deal (probably a timeout, or something got turned off), but it could be bad, so it's up to operator discretion. If the reactor was at high damage, then `Containment Breach` will be tripped as well, which is a `CRITICAL` alarm
* `Reactor High Temp`: Reactor temperature at or exceeded 1150K
* `RPS Transient`: An RPS trip has occurred that was not due to manual operator SCRAM or a timeout
* `RCS Transient`: RCS transient conditions have been met (see below)

#### `RCS Transient` Conditions

An RCS transient is caused by any of the following per the [Annunciator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels)
* Reactor coolant level low
* Boiler water level low
* Turbine over speed
* Reactor coolant related RPS trip (coolant low, excess heated coolant)
* RCS flow low
* Max water return feed
* If "flow stability delay" has elapsed (15 seconds since last burn rate change), then
  * Boil rate mismatch
  * Coolant feed mismatch
  * Steam feed mismatch

### `URGENT` Alarms
### `EMERGENCY` Alarms
### `CRITICAL` Alarms

## Alarm Panel

<img width="301" alt="image" src="https://user-images.githubusercontent.com/2926271/221391025-4ee79c61-6a32-47c8-bcb9-0b31f7f710b7.png">
