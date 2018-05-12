## Description
Actors resources are heaters, pumps, power outlets--anything that you might want to assign a power percentage, an on/off state to, and control via your RaspberryPi's GPIO pins.

## Actors Methods
| Method | Param | Return Type | Description |
| - | - | - | - |
| `getActorTypes` | _n/a_ | Promise | Fetches a list of all available actor types/properties. |
| `getActors` | _n/a_ | Promise | Fetches a list of all available actors. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a given resource.  |

## Actor Object Description

This is Swill's best estimation of what an Actor's settings do. They largely are the same settings as the ones CraftBeerPi returns, and in some instances their uses are opaque to even Swill. 

| Property | Type | Value Range | Description |
| - | - | - | - |
| `config` | Object | _n/a_ | An object of configurable properties based on the actor type. |
| `hide` | Number | `0\|1` | Hide the actor on the dashboard. |
| `id` | Number | Not Editable | The unique identifier for the actor. |
| `instance` | Number | Not Editable | ??? |
| `name` | String | `*` | The label for the actor. |
| `power` | Number | `[1-100]` | A power percentage for the actor. |
| `state` | Number | `0\|1` | The on/off state for the actor. 0 is off, 1 is on. |
| `type` | String | `Dummy\|GPIOPWM\|GPIOSimple\|RelayBoard` | The type of actor. |

## Actor Types

_Note: the full type objects returned from the SDK contain more configuration than is visible in the following table._

| Type | Config Properties | Description |
| - | - | - |
| Dummy | None | A dummy actor type, for example purposes. |
| GPIOPWM | `{ frequency: Number, gpio: [0-27] }` | GPIO control with added PWM modulation. |
| GPIOSimple | `{ gpio: [0-27] }` | Simple GPIO control. |
| RelayBoard | `{ gpio: [0-27] }` | Relay board control via GPIO. |