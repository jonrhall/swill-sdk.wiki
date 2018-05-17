## Description
Actors resources are heaters, pumps, power outlets--anything that you might want to assign a power percentage, an on/off state to, and control via your RaspberryPi's GPIO pins.

## Methods
| Method | Param | Return Type | Description |
| - | - | - | - |
| `getActorTypes` | _n/a_ | Promise | Fetches a list of all available actor types/properties. |
| `getActors` | _n/a_ | Promise | Fetches a list of all available actors. |
| `createActor` | Actor | Promise | Creates an actor with the given values. |
| `onUpdate` | Function | Unsubscribe function | A way to register for updates to any of the instances of a given resource.  |
| `setTimer` | (actor, seconds) | Promise | Toggles the `timer` state on a given actor for a given number of seconds. |

## Object Description

This is Swill's best estimation of what an Actor's settings do. They largely are the same settings as the ones CraftBeerPi returns, and in some instances their uses are opaque to even Swill. 

| Property | Type | Value Range | Description |
| - | - | - | - |
| `config` | Object | _n/a_ | An object of configurable properties based on the [actor type](#actor-types). |
| `hide` | Number | `0\|1` | Hide the actor on the dashboard. |
| `id` | Number | Not Editable | The unique identifier for the actor. |
| `instance` | Number | Not Editable | ??? |
| `name` | String | `*` | The label for the actor. |
| `power` | Number | `[1-100]` | A power percentage for the actor. |
| `state` | Number | `0\|1` | The on/off state for the actor. 0 is off, 1 is on. |
| `timer` | Timestamp | e.g. `1526364819` | If this parameter is set, CraftBeerPi will keep the actor state `1` (on) until the time runs past the timestamp |
| `type` | String | `Dummy\|GPIOPWM\|GPIOSimple\|RelayBoard` | The type of actor. |

### Setting State

As with any resource, the Actor object is able to be changed by using the `setState` function on any Actor instance. Below is an example of what it might look like to set the on/off state of an Actor:

```javascript
// Returns a list of actors
const actors = await sdk.resources.actors.getActors(); 
// Returns an updated actor object with the updated 'state' property set to 1
const updatedActor = await actors[0].setState({ state: 1 });  
```

For more information on basic usage of resource instances, go to [Interacting with Resources](./Resources#interacting-with-resources).

## Types

_Note: the full type objects returned from the SDK contain more configuration than is visible in the following table._

| Type | Config Properties | Description |
| - | - | - |
| Dummy | None | A dummy actor type, for example purposes. |
| GPIOPWM | `{ frequency: Number, gpio: [0-27] }` | GPIO control with added PWM modulation. |
| GPIOSimple | `{ gpio: [0-27] }` | Simple GPIO control. |
| RelayBoard | `{ gpio: [0-27] }` | Relay board control via GPIO. |

## Events

You can subscribe to actor events using the `onUpdate` function. Your registered function will be called with the following data as a tuple: (event_name, updated_actor). The `onUpdate` function itself returns a function that allows the caller to unsubscribe/deregister the listener at some point in the future.

Possible Actor events:
- `UPDATE_ACTOR`
- `SWITCH_ACTOR`
- `DELETE_ACTOR`

**Example event handler**
```javascript
const unsubcribe = sdk.resources.actors.onUpdate((event_name, updated_actor) => 
  console.log(`${event_name}: ${JSON.stringify(updated_actor)}`));
// When the actor is turned on/off, or any other action that triggers an update, this log occurs:
// UPDATE_ACTOR: { ... }
unsubcribe (); // No more events
```