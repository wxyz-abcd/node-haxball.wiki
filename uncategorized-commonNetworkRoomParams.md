# CommonNetworkRoomParams

The keys for this object can be grouped in two categories:

## 1. Properties

- `storage: Storage`: An object that stores information about the current player preferences. ([[documentation|storage]])

- `noPluginMechanism: boolean`: If `true`, renderer and plugin mechanism will not work. Should only be used for optimal performance. You have to define `Room._onXXXXXX` callbacks by yourself.

- `config: RoomConfig | null`: The `RoomConfig` object that contains all the main callbacks of this room. Default value is `null`. Note that the api will generate an empty config if you do not provide one. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/roomConfigs/method2">examples/roomConfigs/method2</a> folder for example RoomConfigs to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/roomConfigTemplate_method2.js">src/roomConfigTemplate_method2.js</a> for a template RoomConfig that contains all callbacks. ([[documentation|classes/roomConfig]])

- `renderer: Renderer | null`: The `Renderer` object that will render the game. The object should be derived from the provided `Renderer` class. Default value is `null`. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/renderers">examples/renderers</a> folder for example Renderers to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/rendererTemplate.js">src/rendererTemplate.js</a> for a template Renderer that contains all callbacks. ([[documentation|classes/renderer]])

- `plugins: Plugin[]`: An array of `Plugin` objects to be used. the objects should be derived from the provided `Plugin` class. Default value is `[]`. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/plugins">examples/plugins</a> folder for example Plugins to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/pluginTemplate.js">src/pluginTemplate.js</a> for a template Plugin that contains all callbacks. ([[documentation|classes/plugin]])

- `libraries: Library[]`: An array of `Library` objects to be used. The objects should be derived from the provided `Library` class. Default value is `[]`. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/libraries">examples/libraries</a> folder for example Library's to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/libraryTemplate.js">src/libraryTemplate.js</a> for a template Library that contains all callbacks. ([[documentation|classes/library]])

- `version: int`: Haxball's version number. Other clients cannot join this room if their version number is different than this number. Default value is `9`.

- `proxyAgent`: Any http(s)/socks5 proxy agent that may be applied to the websocket connections. Does not work in browsers. Default value is `null`.

- `identityToken`: A token that represents a user data in a database of a custom proxy/backend server. Defaults to `null`.

- `debugDesync`: For a host room, can be `true`. For a client room, can be a callback function with parameters `hostRoomState` and `clientRoomState`. (Look at https://github.com/wxyz-abcd/node-haxball/tree/main/examples/other/compareStates.js for the default implementation of desync checking.) This callback is called whenever a desync occurs if the host room's `debugDesync` value is also `true`. Defaults to `null`.

## 2. Callbacks

* <details>
  <summary><u>preInit(room: Room): void</u></summary>

  Called just after the `room` object is created, and before the initialization of the addons. This is where you can initialize/add your custom GUI functions to the room object to be used inside the addons.

  <u>**Parameters:**</u>

  - `room: Room`: The room object that was just created. ([[documentation|interfaces/room]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onOpen(room: Room): void</u></summary>

  Called when joining or creating a room was successful.

  <u>**Parameters:**</u>

  - `room: Room`: The room that succeeded in being created/joined. ([[documentation|interfaces/room]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onClose(error: HBError): void</u></summary>

  Called when joining/creating a room failed, room.leave() was called, or the room was closed.

  <u>**Parameters:**</u>

  - `error: HBError`: The error that caused the failure. Will be `null` if `room.leave()` was called. ([[documentation|interfaces/errors]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onConnInfo(state: ConnectionState, extraInfo: string|undefined): void</u></summary>

  Triggered when the connection's state changed, or started trying the reverse connection method while joining a room.

  <u>**Parameters:**</u>

  - `state: ConnectionState`: The new connection state. ([[documentation|constants/connectionState]])
  - `extraInfo: string|HBError|undefined`: Extra information depending on the connection state:
    - if `state` is `ConnectingToPeer` or `AwaitingState`: The session description value for webrtc connection.
    - if `state` is `ConnectionFailed`: The error object that may contain information about why the connection failed.
    - otherwise: `undefined`.

  <u>**Return value:**</u> void.
</details>
