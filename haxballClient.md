# HaxballClient

The keys for this object can be grouped in three categories:

## 1. Properties

### 1.1. `storage: Storage`

An object that stores information about the current player preferences. ([[documentation|storage]])

### 1.2. `noPluginMechanism: boolean`

if `true`, renderer and plugin mechanism will not work. Should only be used for optimal performance. You have to define `Room._onXXXXXX` callbacks by yourself.

### 1.3. `useDefaultChatCommandMechanism: boolean`

If `false`, you will have to write `onBeforeOperationReceived` and `onAfterOperationReceived` callbacks by yourself. By default, `onBeforeOperationReceived` is a function that determines whether a chat message is a command or not by looking at the chat message's first character(should be '!'); and `onAfterOperationReceived` is a function that blocks these command messages from being sent to the clients. All plugins can run their own `onOperationReceived` after this `onBeforeOperationReceived` function call, and all of them can block/modify all messages before the messages reach to `onAfterOperationReceived`.

### 1.4. `config: RoomConfig | null`

The `RoomConfig` object that contains all the main callbacks of this room. Default value is `null`. Note that the api will generate an empty config if you do not provide one. Look at examples/roomConfigs/method2 folder for example RoomConfigs to use here, or src/roomConfigTemplate_method2.js for a template RoomConfig that contains all callbacks. ([[documentation|roomConfig]])

### 1.5. `renderer: Renderer | null`

The `Renderer` object that will render the game. The object should be derived from the provided `Renderer` class. Default value is `null`. Look at examples/renderers folder for example RoomConfigs to use here, or src/rendererTemplate.js for a template Renderer that contains all callbacks. ([[documentation|renderer]])

### 1.6. `plugins: Array<Plugin>`

An array of `Plugin` objects to be used. the objects should be derived from the provided `Plugin` class. Default value is `[]`. Look at examples/plugins folder for example Plugins to use here, or src/pluginTemplate.js for a template Plugin that contains all callbacks. ([[documentation|plugin]])

### 1.7. `version: int`

Haxball's version number. Other clients cannot join this room if their version number is different than this number. Default value is `9`.

### 1.8. `kickTimeout: int`

When we kick the ball, it causes us to release kick button by default. This API changes it so that it causes a timeout that makes us automatically press kick button again. We may assign a negative value to disable this feature. Default value is `-1`.

### 1.9 `room: Room`

This value is `null` until joinRoom or createRoom operation is successful. After that, a pointer to the created/joined room object is auto-assigned to this variable. Do not modify this value. ([[documentation|room]])

## 2. Callbacks

### 2.1. `onSuccess(room: Room)`

Called when joining or creating a room was successful.

<u>**Parameters:**</u>

- `room: Room`: The room that succeeded in being created/joined. ([[documentation|room]])

### 2.2. `onFailure(error: HBError)`

Called when Joining a room failed.

<u>**Parameters:**</u>

- `error: HBError`: The error that caused the failure. ([[documentation|errors]])

### 2.3. `onLeave(msg: HBError)`

Triggered while leaving the room.

<u>**Parameters:**</u>

- `msg: HBError`: The reason of leaving the room. ([[documentation|errors]])

### 2.4. `onConnectionStateChange(state: ConnectionState)`

Triggered when the connection's state changed.

<u>**Parameters:**</u>

- `state: ConnectionState`: The new connection state. ([[documentation|connectionState]])

### 2.5. `onReverseConnection()`

Triggered while starting to try the reverse connection method while joining a room.

### 2.6. `onRequestRecaptcha()`

Triggered when recaptcha is requested from the backend server while joining or creating a room.

## 3. Event Triggers

### 3.1. `cancel()`

This function cancels the process of joining a room. Does nothing if not currently trying to join a room. 

### 3.2. `useRecaptchaToken(token: string)`

Should be used to send the recaptcha token after `onRequestRecaptcha` callback is called. Currently only working while creating a room. 
Workaround: In order to send the token to try and join a recaptcha-protected room, clean up old resources and use `Room.join` with the new token.

<u>**Parameters:**</u>

- `token: string`: The recaptcha token.
