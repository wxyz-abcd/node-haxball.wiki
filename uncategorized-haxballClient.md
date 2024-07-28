# HaxballClient

The keys for this object can be grouped in three categories:

## 1. Properties

- `storage: Storage`: An object that stores information about the current player preferences. ([[documentation|storage]])

- `noPluginMechanism: boolean`: If `true`, renderer and plugin mechanism will not work. Should only be used for optimal performance. You have to define `Room._onXXXXXX` callbacks by yourself.

- `config: RoomConfig | null`: The `RoomConfig` object that contains all the main callbacks of this room. Default value is `null`. Note that the api will generate an empty config if you do not provide one. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/roomConfigs/method2">examples/roomConfigs/method2</a> folder for example RoomConfigs to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/roomConfigTemplate_method2.js">src/roomConfigTemplate_method2.js</a> for a template RoomConfig that contains all callbacks. ([[documentation|classes/roomConfig]])

- `renderer: Renderer | null`: The `Renderer` object that will render the game. The object should be derived from the provided `Renderer` class. Default value is `null`. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/renderers">examples/renderers</a> folder for example Renderers to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/rendererTemplate.js">src/rendererTemplate.js</a> for a template Renderer that contains all callbacks. ([[documentation|classes/renderer]])

- `plugins: Plugin[]`: An array of `Plugin` objects to be used. the objects should be derived from the provided `Plugin` class. Default value is `[]`. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/plugins">examples/plugins</a> folder for example Plugins to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/pluginTemplate.js">src/pluginTemplate.js</a> for a template Plugin that contains all callbacks. ([[documentation|classes/plugin]])

- `libraries: Library[]`: An array of `Library` objects to be used. The objects should be derived from the provided `Library` class. Default value is `[]`. Look at <a href="https://github.com/wxyz-abcd/node-haxball/tree/main/examples/libraries">examples/libraries</a> folder for example Library's to use here, or <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/src/libraryTemplate.js">src/libraryTemplate.js</a> for a template Library that contains all callbacks. ([[documentation|classes/library]])

- `version: int`: Haxball's version number. Other clients cannot join this room if their version number is different than this number. Default value is `9`.

- `kickTimeout: int`: When we kick the ball, it causes us to release kick button by default. This API changes it so that it causes a timeout that makes us automatically press kick button again. We may assign a negative value to disable this feature. Default value is `-1`.

- `proxyAgent`: Any http(s)/socks5 proxy agent that may be applied to the websocket connections. Does not work in browsers. Default value is `null`.

- `identityToken`: A token that represents a user data in a database of a custom proxy/backend server. Defaults to `null`.

- `room: Room`: Do not modify this value. This value is `null` until joinRoom or createRoom operation is successful. After that, a pointer to the created/joined room object is auto-assigned to this variable. ([[documentation|interfaces/room]])

## 2. Callbacks

* <details>
  <summary><u>preInit(room: Room): void</u></summary>

  Called just after the `room` object is created, and before the initialization of the addons. This is where you can initialize/add your custom GUI functions to the room object to be used inside the addons.

  <u>**Parameters:**</u>

  - `room: Room`: The room object that was just created. ([[documentation|interfaces/room]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onSuccess(room: Room): void</u></summary>

  Called when joining or creating a room was successful.

  <u>**Parameters:**</u>

  - `room: Room`: The room that succeeded in being created/joined. ([[documentation|interfaces/room]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onFailure(error: HBError): void</u></summary>

  Called when Joining a room failed.

  <u>**Parameters:**</u>

  - `error: HBError`: The error that caused the failure. ([[documentation|interfaces/errors]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onLeave(msg: HBError): void</u></summary>

  Triggered while leaving the room.

  <u>**Parameters:**</u>

  - `msg: HBError`: The reason of leaving the room. ([[documentation|interfaces/errors]])

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onConnectionStateChange(state: ConnectionState, sdp: string|undefined): void</u></summary>

  Triggered when the connection's state changed.

  <u>**Parameters:**</u>

  - `state: ConnectionState`: The new connection state. ([[documentation|constants/connectionState]])
  - `sdp: string|undefined`: The session description value for webrtc connection. (only exists if `state` is `ConnectingToPeer` or `AwaitingState`.)

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onReverseConnection(): void</u></summary>

  Triggered while starting to try the reverse connection method while joining a room.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onRequestRecaptcha(): void</u></summary>

  Triggered when recaptcha is requested from the backend server while joining or creating a room.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

## 3. Event Triggers

* <details>
  <summary><u>cancel(): void</u></summary>

  This function cancels the process of joining a room. Does nothing if not currently trying to join a room. 

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>useRecaptchaToken(token: string): void</u></summary>

  Should be used to send the recaptcha token after `onRequestRecaptcha` callback is called. Currently only working while creating a room.
  Workaround: In order to send the token to try and join a recaptcha-protected room, clean up old resources and use `Room.join` with the new token.

  <u>**Parameters:**</u>

  - `token: string`: The recaptcha token.

  <u>**Return value:**</u> void.
</details>
