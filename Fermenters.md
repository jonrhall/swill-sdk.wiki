## Description
Fermenter resources are collections of 1 heating [Actor](./Actor), 1 cooling [Actor](./Actor) and a [Sensor](./Sensor). The applied logic turns the actors on or off based on the sensor values.

## Methods

| Method | Param | Return Type | Description |
| - | - | - | - |
| `getFermenterTypes` | _n/a_ | Promise | Fetches a list of all available Fermenter types/properties. |
| `getFermenters` | _n/a_ | Promise | Fetches a list of all available Fermenter resources. |
| `createFermenter` | Fermenter | Promise | Creates an Fermenter with the given values. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a Fermenter.  |

## Fermenter Resource

This is the collection of settings that represent a Fermenter resource. Below is the best estimation of what a Fermenter's settings do, in some instances their uses are opaque even to Swill.

| Property | Type | Value Range | Description |
| - | - | - | - |
| `brewname` | String | `*` | The name of the brew currently associated with the Fermenter. |
| `config` | Object | _n/a_ | An object of configurable properties based on the [fermenter type](#types). |
| `cooler` | Number | `0\|1` | Unique ID of an [Actor](./Actor) tied to a cooling element. |
| `heater` | Number | `0\|1` | Unique ID of an [Actor](./Actor) tied to a heating element. |
| `id` | Number | Not Editable | The unique identifier for the Fermenter. |
| `logic` | String | `Hysteresis` | The type of logic applied to the Fermenter's 2 [Sensors](./Sensors) and [Actor](./Actor). |
| `name` | String | `*` | The label for the Fermenter. |
| `sensor` | Number | Sensor ID | The unique identifier for a [Sensor](./Sensors). |
| `sensor2` | Number | Sensor ID | The unique identifier for a second [Sensor](./Sensors). |
| `sensor3` | Number | Sensor ID | The unique identifier for a third [Sensor](./Sensors). |
| `state` | Boolean | `true\|false` | The on/off state for the Fermenter. `true` is on, `false` is off. |
| `steps` | Array | _n/a_ | The ordered list of [Fermentation Steps](#fermentation-steps). |
| `target_temp` | Number | Valid temperature | The target temperature used by the Fermenter's logic to toggle an [Actor](./Actor). |

For information on basic usage of resource instances, go to [Interacting with Resources](./Resources#interacting-with-resources).

## Types

_Note: the full type objects returned from the SDK contain more configuration than is visible in the following table._

| Type | Config Properties | Description |
| - | - | - |
| Hysteresis | `{ on: [0-], off: [0-] }` |  | Turns the actor on based on a configured set temp and `on`/`off` offsets. |

## Fermentation Steps

Steps resources located as a list in the `steps` property of the Fermenter resource is slightly different than the [Steps](./Steps) top-level resource that gets associated with [Kettles](./Kettle). Some properties' usage is unknown to Swill at this time.

Below is a description of each of the properties of this slightly different type of Step resource:

| Property | Type | Value Range | Description |
| - | - | - | - |
| `days` | Number | `[0-]` | The number of days to run the Step. |
| `direction` | null | `null` | ??? |
| `end` | null | `null` | ??? |
| `id` | Number | Fermenter ID | The unique identifier for the Fermenter. |
| `minutes` | Number | `[0-]` | The number of minutes to run the Step. |
| `name` | String | `*` | The label for the Step. |
| `order` | String | `*` | The order to run the Step in. |
| `start` | null | `null` | ??? |
| `state` | String | `I` | ??? |
| `temp` | Number | Valid temperature | The target temperature for the fermentation step. |
| `timer_start` | null | `null` | ??? |

## Events

You can subscribe to all Fermenter events using the `onUpdate` function.

Possible Fermenter events:
- `UPDATE_FERMENTER`
- `UPDATE_FERMENTER_BREWNAME`
- `UPDATE_FERMENTER_TARGET_TEMP`
- `DELETE_FERMENTER`

For more information on how to receive and act on these events, go to [Receiving Updates to Instances of Resources](./Resources#receiving-updates-to-instances-of-resources).
