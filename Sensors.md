## Description
Sensor resources read and report data from an associated 1-wire-based device.

## Methods

| Method | Param | Return Type | Description |
| - | - | - | - |
| `getSensorTypes` | _n/a_ | Promise | Fetches a list of all available Sensor types/properties. |
| `getSensorInstances` | _n/a_ | Promise | Fetches a list of all configurable 1-wire sensors that CraftBeerPi detects. |
| `getSensors` | _n/a_ | Promise | Fetches a list of all available Sensor resources. |
| `createSensor` | Sensor | Promise | Creates a Sensor with the given values. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a Sensor.  |

## Sensor Resource

This is the collection of settings that represent a Sensor resource. Below is the best estimation of what a Sensor's settings do, in some instances their uses are opaque even to Swill.

| Property | Type | Value Range | Description |
| - | - | - | - |
| `config` | Object | _n/a_ | An object of configurable properties based on the [sensor type](#types). |
| `hide` | Number | `0\|1` | Hide the sensor on the dashboard. |
| `id` | Number | Not Editable | The unique identifier for the Sensor. |
| `instance` | Object | `{ unit: \[C\|F\], value: Temperature }` | Reports the sensor data, converted into the chosen temperature unit. |
| `mode` | String | `A` | ??? |
| `name` | String | `*` | The label for the Sensor. |
| `type` | String | `ONE_WIRE_SENSOR \| DummyTempSensor` | The type of sensor. |

For information on basic usage of resource instances, go to [Interacting with Resources](./Resources#interacting-with-resources).

## Types

_Note: the full type objects returned from the SDK contain more configuration than is visible in the following table._

| Type | Config Properties | Description |
| - | - | - |
| ONE_WIRE_SENSOR | `{ offset: *, off: sensor_name: * }` |  | The basic sensor type, with a configurable offset and a 1-wire sensor address. |
| DummyTempSensor | `{ temp: [0-] }` |  | A dummy 1-wire sensor that reports the configured temperature. |

## Events

You can subscribe to all Sensor events using the `onUpdate` function.

Possible Sensor events:
- `UPDATE_SENSOR`
- `SENSOR_UPDATE` (an unfortunate CBPi irregularity)
- `DELETE_SENSOR`

For more information on how to receive and act on these events, go to [Receiving Updates to Instances of Resources](./Resources#receiving-updates-to-instances-of-resources).
