## Initialization
Swill SDK accepts a config object with the following properties:

| Property | Default Value | Description |
| - | - | - |
| `httpAddress` | `http://localhost:5000` | The HTTP address of the CBPi server to communicate with. |
| `httpInterval` | `5000` | The interval with which to retrieve data from the CBPi server. |
| `socketAddress` | `http://localhost:5000` | The WebSocket/Socket.IO address of the CBPi server. |

**Sample code:**
```javascript
const sdk = SwillSDK({
  httpAddress: 'http://localhost:5000',
  httpInterval: 5000,
  socketAddress: 'http://localhost:5000'
});
```

## SDK Properties
The initialization function will return a SDK object with the following exports:

| Property | Wiki | Description |
| - | - | - |
| `httpClient` | [HTTP Client](www.google.com) | The HTTP client that the SDK uses to communicate with CraftBeerPi. |
| `resources` | [Resources](www.google.com) | A resources object, containing all of the base-level resources that CraftBeerPi operates with (kettles, actors, etc.) |
| `socketClient` | [Socket Client](www.google.com) | A websocket client, wrapping the CraftBeerPi events interface. |
