## Description
The Config resource is responsible for basic CraftBeerPi system configuration--things like your brewery name, temperature units, webserver port, etc.

This is the only resource that behaves fundamentally different than all the others in the sense that it does not represent a list of the Config resource type, but rather, a collection of configurations that Swill exposes via the Config resource object.

## Methods
| Method | Param | Return Type | Description |
| - | - | - | - |
| `getConfig` | _n/a_ | Promise | Fetches a list of all available configuration properties CraftBeerPi exposes. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a given resource.  |

## Property Descriptions

This is Swill's best estimation of what each configurable property does.

| Property | Type | Value Range | Description |
| - | - | - | - |
| `actor_cols` | Number | `[1-12]` | The width of an actor widget on the brewing dashboard. |
| `brew_name | Text | `*` | The name of the current brew. |
| `brewery_name` | Text | `*` | The name of the brewery. |
| `buzzer` | Number | `[0-27]` | The buzzer GPIO pin. |
| `buzzer_beep_level` | Text | `HIGH\|LOW` | The beeping level for the buzzer. |
| `donation_notification` | Text | `YES\|NO` | Whether or not to enable the repeated donation notification. |
| `kettle_cols` | Number | `[1-10]` | The width of the kettle widget on brewing dashboard. |
| `port` | Number | `[0-9999]` | The port to serve the HTTP and Websocket servers on. |
| `sensor_cols` | Number | `[1-10]` | The width of a sensor widget on the brewing dashboard. |
| `setup` | Text | `YES\|NO` | Show the setup dialog. |
| `step_boil` | Text | `BoilStep\|ChilStep\|MashInStep\|MashStep\|PumpStep` | Default boil step type. |
| `step_boil_kettle` | Number | `KettleId` | Default boil tun, specified by the id of the kettle. |
| `step_chil` | Text | `BoilStep\|ChilStep\|MashInStep\|MashStep\|PumpStep` | Default chill step type. |
| `step_mash` | Text | `BoilStep\|ChilStep\|MashInStep\|MashStep\|PumpStep` | Default mash step type. |
| `step_mash_kettle` | Number | `KettleId` | Default mash tun, specified by the id of the kettle. |
| `step_mashin` | Text | `BoilStep\|ChilStep\|MashInStep\|MashStep\|PumpStep` | Default mash in step type. |
| `unit` | Text | `C\|F` | Type of temperature unit to use. |

### Updating Config Values

Each configuration property is able to be changed by using the `setValue` function provided on each Property object. Below is an example of what it might look like to update the brewery name:

```javascript
// Returns a list of configurable properties
const config = await sdk.resources.config.getConfig(); 
// Returns {description: "Your brewery name", name: "brewery_name", options: null, type: "text", value: "MyTestBrewery4", …}
const updatedProperty = await config.brewery_name.setValue('MyTestBrewery4');
```

## Events

You can subscribe to configuration updates using the `onUpdate` function. Your registered function will be called with the following data as a tuple: (event_name, updated_property). The `onUpdate` function itself returns a function that allows the caller to unsubscribe/deregister the listener at some point in the future.

Possible configuration events:
- `UPDATE_CONFIG`

**Example event handler**
```javascript
const unsubcribe = sdk.resources.config.onUpdate((event_name, updated_property) => 
  console.log(`${event_name}: ${JSON.stringify(updated_property)}`));
// When the brew name is changed, or any other action that triggers an update, this log occurs:
// UPDATE_CONFIG: { ... }
unsubcribe (); // No more events
```