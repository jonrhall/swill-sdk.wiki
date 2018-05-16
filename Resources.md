## Top-Level Resources

There are several resources that Swill SDK manages. Below are the details of those resources and links to pages where you can learn how to interact with them.

| Property | Wiki | Description |
| - | - | - |
| `actors` | [Actors](./Actors) | Heating elements, pumps, etc.  |
| `config` | [Config](./Config) | CraftBeerPi system configuration (temperature unit, brewery name, port, etc.).  |
| `fermenters` | [Fermenters](./Fermenters) | Each Fermenter references a Sensor and applies an algorithm to turn an Actor on or off. |
| `kettles` | [Kettles](./Kettles) | Each Kettle references a Sensor and applies an algorithm to turn an Actor on or off.  |
| `sensors` | [Sensors](./Sensors) | A sensor/probe that reports its temperature.  |
| `steps` | [Steps](./Steps) | The steps that you want CraftBeerPi to follow.  |

## Interacting with Resources

Each top-level resource has three methods that can be called*:

| Method | Param | Return Type | Description |
| - | - | - | - |
| `get<<ResourceNameSingular>>Types` | _n/a_ | Promise | Gets a list of all the possible types available. |
| `get<<ResourceNamePlural>>` | _n/a_ | Promise | Gets all of the instances of a given resource. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a given resource.  |

For more information on the specific functions tied to each resource, visit the respective wiki page of the resource you're interested in.

_* Except the Config resource. Config is special, as it handles all system-level configuration for CraftBeerPi itself. [More info here.](./Config)_

### Changing a resource
Each instance of a resource returned from the API contains a `setState` method that allows the user to interact with and change the state of the resource's current configuration. `setState` is asynchronous and eventually returns an updated object with the properties you successfully submitted, assuming they were editable in the first place..

**A code sample, setting a new state on a resource:**
```javascript
const actors = await sdk.resources.getActors();

// Change an actor's power level.
const newActor = await actors[0].setState({power: 50});

newActor === actors[0] // true -- the setState method updates its actor instance and also returns the updated actor instance.
```