## Description
Kettle resources are collections of an [Actor](./Actor) and a [Sensor](./Sensor). The applied logic turns the actor on or off based on the sensor values.

## Methods

| Method | Param | Return Type | Description |
| - | - | - | - |
| `getKettleTypes` | _n/a_ | Promise | Fetches a list of all available Kettle types/properties. |
| `getKettles` | _n/a_ | Promise | Fetches a list of all available Kettle resources. |
| `createKettle` | Kettle | Promise | Creates an Kettle with the given values. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a Kettle.  |

## Kettle Resource

This is the collection of settings that represent a Kettle resource. Below is the best estimation of what a Kettle's settings do, in some instances their uses are opaque even to Swill.

| Property | Type | Value Range | Description |
| - | - | - | - |
| `agitator` | Number | _n/a_ | Unique ID of an [Actor](./Actor) that's tied to something like a pump. |
| `automatic` | null | `null` | ??? |
| `config` | Object | _n/a_ | An object of configurable properties based on the [kettle type](#kettle-types). |
| `heater` | Number | `0\|1` | Unique ID of an [Actor](./Actor) tied to a heating element. |
| `id` | Number | Not Editable | The unique identifier for the Kettle. |
| `instance` | Number | Not Editable | ??? |
| `logic` | String | `Hysteresis` | The type of logic applied to the kettle's [Sensor](./Sensor) and [Actor](./Actor). |
| `name` | String | `*` | The label for the Kettle. |
| `sensor` | Number | Sensor ID | The unique identifier for a [Sensor](./Sensor). |
| `state` | Boolean | `true\|false` | The on/off state for the Kettle. `true` is on, `false` is off. |
| `target_temp` | Number | Valid temperature | The target temperature used by the Kettle's logic to toggle an [Actor](./Actor). |

For information on basic usage of resource instances, go to [Interacting with Resources](./Resources#interacting-with-resources).

## Types

_Note: the full type objects returned from the SDK contain more configuration than is visible in the following table._

| Type | Config Properties | Description |
| - | - | - |
| Hysteresis | `{ on: [0-], off: [0-] }` |  | Turns the actor on based on a configured set temp and `on`/`off` offsets. |

## Events

You can subscribe to all Kettle events using the `onUpdate` function.

Possible Kettle events:
- `UPDATE_KETTLE`
- `UPDATE_KETTLE_TARGET_TEMP`
- `DELETE_KETTLE`

For more information on how to receive and act on these events, go to [Receiving Updates to Instances of Resources](./Resources#receiving-updates-to-instances-of-resources).
