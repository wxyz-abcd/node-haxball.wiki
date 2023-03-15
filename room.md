# Room

The class/object that currently hosts all room operations. Can only be instantiated by either `Room.join` or `Room.create`.

## 1. Static Functions

These functions are used to create/join a room or room-like object.

### 1.1. <u>`Room.create(createParams: object, commonParams: object): HaxballClient`</u>

Creates a room with given parameters.

<u>**Return value:**</u> A custom `HaxballClient` object. [[documentation|haxballClient]]

<u>**Parameters:**</u>

#### 1.1.1. createParams

An object that might have the following keys:

##### 1.1.1.1. `name: string`

Name of the room.

##### 1.1.1.2. `password: string | null`

A password string to protect the room, or `null` for no password.

##### 1.1.1.3. `token: string`

In order to create a room, we have to solve a recaptcha challenge and write the resulting token into this key. The recaptcha token can be originally obtained from `https://www.haxball.com/headlesstoken`. However, this url will be different while using a custom backend server.

##### 1.1.1.4. `noPlayer: boolean`

Determines whether a player object will be created for the room host or not.

##### 1.1.1.5. `geo: GeoLocation`

The geolocation value of the room about to be created. [[documentation|geoLocation]]

##### 1.1.1.6. `playerCount: int | null`

If set to an `int`, fixes the current player count to this specific value.

##### 1.1.1.7. `maxPlayerCount: int`

The maximum allowed player count in the room.

##### 1.1.1.8. `unlimitedPlayerCount: boolean`

If set to `true`, bypasses the player count checks, resulting in unlimited maximum player count. However, the default backend will not show the room in the room list if the player count exceeds 30.

##### 1.1.1.9. `fakePassword: boolean | null`

If set to `true` or `false`, the room will set its password-protected status to your value. Passing `null` disables this behaviour.

##### 1.1.1.10. `showInRoomList: boolean`

Whether to show this room in the room list or not.

##### 1.1.1.11. `onError: Function(error: HBError, clientConnectionObj: ClientConnection)`

Called when a exception is thrown by one of the client connections. clientConnectionObj is the connection object of the client that caused the exception. The connection will be closed just after this callback is executed.

#### 1.1.2. commonParams: object

Explained in section 1.2.2.

### 1.2. <u>`join(joinParams: object, commonParams: object): HaxballClient`</u>

Tries to join a room using the given parameters.

<u>**Return value:**</u> A custom `HaxballClient` object. [[documentation|haxballClient]]

<u>**Parameters:**</u>

#### 1.2.1. joinParams: object

##### 1.2.1.1. `id`

The id of the room to join. For example, if the room link is `https://www.haxball.com/play?c=31IBNI3w4F0`, the id of this room is `31IBNI3w4F0`.

##### 1.2.1.1. `password`

A password value to join the room if the room is password-protected.

##### 1.2.1.1. `token`

if the room is recaptcha-protected, you have to use a client token. Currently there is not any other clean way of generating this token for Haxball's original backend except using the NW.js token generator project, so you might want to look at it.

##### 1.2.1.1. `authObj`

An auth object that has to be initialized by `Utils.generateAuth()` or `Utils.authFromKey()` before being used here.

#### 1.2.2. commonParams: object

This parameter is common for both `Room.create` and `Room.join` functions. The keys for this object can be grouped in two categories:

##### 1.2.2.1. Properties

###### 1.2.2.1.1. `storage: Storage`

An object that stores information about the current player preferences. ([[documentation|storage]])

###### 1.2.2.1.2. `noPluginMechanism: boolean`

if `true`, renderer and plugin mechanism will not work. Should only be used for optimal performance. You have to define `Room._onXXXXXX` callbacks by yourself.

###### 1.2.2.1.3. `useDefaultChatCommandMechanism: boolean`

If `false`, you will have to write `onBeforeOperationReceived` and `onAfterOperationReceived` callbacks by yourself. By default, `onBeforeOperationReceived` is a function that determines whether a chat message is a command or not by looking at the chat message's first character(should be '!'); and `onAfterOperationReceived` is a function that blocks these command messages from being sent to the clients. All plugins can run their own `onOperationReceived` after this `onBeforeOperationReceived` function call, and all of them can block/modify all messages before the messages reach to `onAfterOperationReceived`.

###### 1.2.2.1.4. `config: RoomConfig | null`

The `RoomConfig` object that contains all the main callbacks of this room. Default value is `null`. Note that the api will generate an empty config if you do not provide one. Look at examples/roomConfigs/method2 folder for example RoomConfigs to use here, or src/roomConfigTemplate_method2.js for a template RoomConfig that contains all callbacks. ([[documentation|roomConfig]])

###### 1.2.2.1.5. `renderer: Renderer | null`

The `Renderer` object that will render the game. The object should be derived from the provided `Renderer` class. Default value is `null`. Look at examples/renderers folder for example RoomConfigs to use here, or src/rendererTemplate.js for a template Renderer that contains all callbacks. ([[documentation|renderer]])

###### 1.2.2.1.6. `plugins: Array<Plugin>`

An array of `Plugin` objects to be used. the objects should be derived from the provided `Plugin` class. Default value is `[]`. Look at examples/plugins folder for example Plugins to use here, or src/pluginTemplate.js for a template Plugin that contains all callbacks. ([[documentation|plugin]])

###### 1.2.2.1.7. `version: int`

Haxball's version number. Other clients cannot join this room if their version number is different than this number. Default value is `9`.

###### 1.2.2.1.8. `kickTimeout: int`

When we kick the ball, it causes us to release kick button by default. This API changes it so that it causes a timeout that makes us automatically press kick button again. We may assign a negative value to disable this feature. Default value is `-1`.

##### 1.2.2.2. Callbacks

###### 1.2.2.2.1. `onSuccess(room: Room)`

Called when joining or creating a room was successful.

<u>**Parameters:**</u>

- `room: Room`: The room that succeeded in being created/joined.

###### 1.2.2.2.2. `onFailure(error: HBError)`

Called when Joining a room failed.

<u>**Parameters:**</u>

- `error: HBError`: The error that caused the failure.

###### 1.2.2.2.3. `onLeave(msg: HBError)`

Triggered while leaving the room.

<u>**Parameters:**</u>

- `msg: HBError`: The reason of leaving the room.

###### 1.2.2.2.4. `onConnectionStateChange(state: ConnectionState)`

Triggered when the connection's state changed.

<u>**Parameters:**</u>

- `state: ConnectionState`: The new connection state.

###### 1.2.2.2.5. `onReverseConnection()`

Triggered while starting to try the reverse connection method while joining a room.

###### 1.2.2.2.6. `onRequestRecaptcha()`

Triggered when recaptcha is requested from the backend server while joining or creating a room.

### 1.3. <u>`sandbox(callbacks: object, options: object): SandboxRoom`</u>

Creates a sandbox room object.

<u>**Return value:**</u>

An instance of the SandboxRoom structure [[documentation|sandboxRoom]].

<u>**Parameters:**</u>

#### 1.3.1.1. `callbacks: object`

An object that may have all callbacks defined in sections `2`, `3.1`, `4` and `6` of our event callbacks [[documentation|commonEventCallbacks]]. In addition, it is possible to use a render callback that has the same signature as defined in section `3.3` of our `Renderer` [[documentation|renderer]].

#### 1.3.1.2. `options: object`

An object that may contain the following keys:

##### 1.3.1.2.1. `controlledPlayerId`

Id of the player to be controlled.

##### 1.3.1.2.2. `requestAnimationFrame`

Override function for `requestAnimationFrame`. (`null` = use library's default `requestAnimationFrame`.)

##### 1.3.1.2.3. `cancelAnimationFrame`

Override function for `cancelAnimationFrame`. (`null` = use library's default `cancelAnimationFrame`.)

##### 1.3.1.2.4. `fps_limit`

Any positive number that will be used as the fps limit. (`null` = no limit)

## 2. Properties

### 2.1. `isHost: boolean`

`true` for a host room, `false` for a client room.

### 2.2. `client: object`

A reference to an inner client object that the event callbacks before room was created are attached to. This object is used internally.

### 2.3. `currentPlayerId: int`

Current player's id.

### 2.4. `currentPlayer: Player`

The original current player object.

### 2.5. `sdp: text`

Current room's sdp value. (only for client rooms)

### 2.6. `kickTimeout: int`

Time between releasing and re-pressing the kick key. `kickTimeout`<=0 means that this feature is disabled. (in milliseconds, defaults to `-1`)

### 2.7. `renderer: Renderer`

Room's current renderer object. Might be null.

### 2.8. `plugins: Array<Plugin>`

Array of all available plugins. This is used internally to restore the order of plugins while a plugin is being activated/deactivated.

### 2.9. `activePlugins: Array<Plugin>`

Array of currently active plugins. This is used internally for callbacks.

### 2.10. `pluginsMap: object`

All available plugins mapped as `pluginsMap[plugin.name] = plugin`, for meaningful communication between plugins/renderers/roomConfigs inside our custom Plugin/Renderer/RoomConfig codes.

## 3. Functions

### 3.1. <u>`leave()`</u>

Releases all objects created by this Room object and leaves the room.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.2. <u>`setProperties(properties: object)`</u>

Sets the room's `properties`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.2.1. `properties: object`

An object with following keys:

#### 3.2.1.1. `name: string`

The new name of the current room.

#### 3.2.1.2. `password: string | null`

The new password of the current room, or `null` to clear the password.

#### 3.2.1.3. `geo: GeoLocation`

The new geolocation of the current room. [[documentation|geoLocation]]

#### 3.2.1.4. `playerCount: int`

An integer value to fix the player count of the current room to that number, or `null` to return to normal behaviour. Original Haxball backend has the current restriction about this value: 0 <= `playerCount` <= 30. If the room does not satisfy this, it is not shown in the room list.

#### 3.2.1.5. `maxPlayerCount: int`

The maximum player count value of the current room. Original Haxball backend has the current restriction about this value: 0 <= `maxPlayerCount` <= 30. If the room does not satisfy this, it is not shown in the room list.

#### 3.2.1.6. `fakePassword: boolean | null`

If set to `true` or `false`, the room will set its password-protected status to your value. Passing `null` disables this behaviour.

### 3.3. <u>`setRecaptcha(on: boolean)`</u>

Enables or disables recaptcha-solving to join this room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.3.1. `on: boolean`

### 3.4. <u>`setKickRateLimit(min: int, rate: int, burst: int)`</u>

Sets the kick rate limit of the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.4.1. `min: int`
#### 3.4.2. `rate: int`
#### 3.4.3. `burst: int`

### 3.5. <u>`setHandicap(handicap: int)`</u>

Sets the current player's `handicap` value in msecs.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.5.1. `handicap: int`

### 3.6. <u>`setExtrapolation(extrapolation: int)`</u>

Sets the current player's `extrapolation` value in msecs.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.6.1. `extrapolation: int`

### 3.7. <u>`clearBans()`</u>

Clears all bans. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.8. <u>`setAvatar(avatar: string)`</u>

Sets the current player's client `avatar` value.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.8.1. `avatar: string`

### 3.9. <u>`setPlayerAvatar(id: int, value: string, headless: boolean)`</u>

Sets the avatar to `avatar` for the player whose id is `id`. `headless` is a boolean to determine whether the headless or client avatar is being set. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.9.1. `id: int`
#### 3.9.2. `value: string`
#### 3.9.3. `headless: boolean`

### 3.10. <u>`setChatIndicatorActive(active: boolean)`</u>

Sets the current player's chat indicator status.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.10.1. `active: boolean`

### 3.11. <u>`setTeamColors(teamId: int, angle: int, ...colors: string)`</u>

Sets the team colors for the team whose id is `teamId`. 

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.11.1. `teamId: int`

can either be `1`(red) or `2`(blue), 

#### 3.11.2. `angle: int`

should be between `-180` and `180`, 

#### 3.11.3. `...colors: string`

maximum 4 parseable(hex-rgb) color parameters.

### 3.12. <u>`setUnlimitedPlayerCount(on: boolean)`</u>

When a player joins the room, the engine is first checking whether the current player count>=room's maximum player count value. This function enables or disables this check. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.12.1. `on: boolean`

### 3.13. <u>`setFakePassword(fakePwd: boolean | null)`</u>

If `fakePwd` is `true` or `false`, the room will set its password-protected status to the passed `fakePwd` value. Passing `null` returns to default behaviour. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.13.1. `fakePwd: boolean | null`

### 3.14. <u>`sendChat(msg: string, targetId: int | null)`</u>

Sends a chat message with the content `msg` to the player whose id is `targetId`. If `targetId` is `null`, the message is sent to everyone. `targetId` is host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.14.1. `msg: string`
#### 3.14.2. `targetId: int | null`

### 3.15. <u>`sendAnnouncement(msg: string, targetId: int | null, color: int, style: int, sound: int)`</u>

Sends an announcement message with the content `msg` and the properties(`color`, `style`, `sound`) to the player whose id is `targetId`. If `targetId` is `null`, the announcement is sent to everyone. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.15.1. `msg: string`
#### 3.15.2. `targetId: int | null`
#### 3.15.3. `color: int`
#### 3.15.4. `style: int`
#### 3.15.5. `sound: int`

### 3.16. <u>`setDiscProperties(discId: int, properties: object)`</u>

Sets the properties of the disc whose id is `discId` to `properties`. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.16.1. `discId: int`
#### 3.16.2. `properties: object`

This object might have these keys:

##### 3.16.2.1. `x: number | undefined`
##### 3.16.2.2. `y: number | undefined`
##### 3.16.2.3. `xspeed: number | undefined`
##### 3.16.2.4. `yspeed: number | undefined`
##### 3.16.2.5. `xgravity: number | undefined`
##### 3.16.2.6. `ygravity: number | undefined`
##### 3.16.2.7. `radius: number | undefined`
##### 3.16.2.8. `bCoeff: number | undefined`
##### 3.16.2.9. `invMass: number | undefined`
##### 3.16.2.10. `damping: number | undefined`
##### 3.16.2.11. `color: int | undefined`
##### 3.16.2.12. `cMask: int | undefined`
##### 3.16.2.13. `cGroup: int | undefined`

### 3.17. <u>`setPlayerDiscProperties(playerId: int, properties: object)`</u>

Sets the properties of the disc of the player whose id is `playerId` to `properties`. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.17.1. `playerId: int`

#### 3.17.2. `properties: object`

This object might have these keys:

##### 3.17.2.1. `x: number | undefined`
##### 3.17.2.2. `y: number | undefined`
##### 3.17.2.3. `xspeed: number | undefined`
##### 3.17.2.4. `yspeed: number | undefined`
##### 3.17.2.5. `xgravity: number | undefined`
##### 3.17.2.6. `ygravity: number | undefined`
##### 3.17.2.7. `radius: number | undefined`
##### 3.17.2.8. `bCoeff: number | undefined`
##### 3.17.2.9. `invMass: number | undefined`
##### 3.17.2.10. `damping: number | undefined`
##### 3.17.2.11. `color: int | undefined`
##### 3.17.2.12. `cMask: int | undefined`
##### 3.17.2.13. `cGroup: int | undefined`

### 3.18. <u>`reorderPlayers(playerIdList: Array<int>, moveToTop: boolean)`</u>

Removes all of the players whose ids exist in the array `playerIdList`, and adds them back in the given order to the top or bottom of the player list depending on the `moveToTop` value. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.18.1. `playerIdList: Array<int>`
#### 3.18.2. `moveToTop: boolean`

### 3.19. <u>`sendCustomEvent(type: int, data: object)`</u>

Creates a `CustomEvent` event message with given `type` and `data` properties and sends it. The values `type` and `data` completely depend on your custom event's order and logic. Note that the message can only be received by the users of this modified client.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.19.1. `type: int`
#### 3.19.2. `data: object`

### 3.20. <u>`getKeyState()`</u>

Returns the current player's key state value.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.21. <u>`setKeyState(state: int)`</u>

Sets the current player's key state value to `state`. The default Haxball client only uses values in the range 0<=`state`<=31.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.21.1. `state: int`

### 3.22. <u>`startGame()`</u>

Starts the game, if the current player is admin.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.23. <u>`stopGame()`</u>

Stops the game, if the current player is admin.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.24. <u>`pauseGame()`</u>

Pauses or resumes the game, if the current player is admin.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.25. <u>`isGamePaused()`</u>

Returns `true` if game is paused.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.26. <u>`autoTeams()`</u>

Removes the last two players from spectators and adds them to consecutive teams. The first is always added to red, the second is always blue, etc. If there is only one player, it is added to a random team.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.27. <u>`lockTeams()`</u>

Locks or unlocks the ability for non-admin players to change teams while the game is not active.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.28. <u>`resetTeams()`</u>

Moves every player to spectators.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.29. <u>`randTeams()`</u>

Removes the last two players from spectators and adds them to consecutive teams. The first is added to a random team, the second is added to the rival of the first team, etc. If there is only one player, it is added to a random team.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.30. <u>`resetTeam(teamId: int)`</u>

Moves every player in the team whose id is `teamId` to spectators.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.30.1. `teamId: int`

### 3.31. <u>`setSync(value: boolean)`</u>

Sets the synchronized status of the current player to `value`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.31.1. `value: boolean`

### 3.32. <u>`setCurrentStadium(stadium: Stadium, onError: Function)`</u>

Sets the current stadium to `stadium`. `onError` callback is called if an error occurs.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.32.1. `stadium: Stadium`
#### 3.32.2. `onError: Function`

### 3.33. <u>`setTimeLimit(value: int)`</u>

Sets the time limit of the room to `value`. `value` should be >= `0`. `0` means unlimited.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.33.1. `value: int`

### 3.34. <u>`setScoreLimit(value: int)`</u>

Sets the score limit of the room to `value`. `value` should be >= `0`. `0` means unlimited.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.34.1. `value: int`

### 3.35. <u>`changeTeam(teamId: int)`</u>

Moves the current player to the team whose id is `teamId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.35.1. `teamId: int`

### 3.36. <u>`setPlayerTeam(playerId: int, teamId: int)`</u>

Moves the player whose id is `playerId` to the team whose id is `teamId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.36.1. `playerId: int`
#### 3.36.2. `teamId: int`

### 3.37. <u>`setPlayerAdmin(playerId: int, isAdmin: boolean)`</u>

Sets the admin status of the player whose id is `playerId` admin status to `isAdmin`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.37.1. `playerId: int`
#### 3.37.2. `isAdmin: boolean`

### 3.38. <u>`kickPlayer(playerId: int, reason: string, isBanning: boolean)`</u>

Kicks or bans the player whose id is `playerId` with reason `reason`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.38.1. `playerId: int`
#### 3.38.2. `reason: string`
#### 3.38.3. `isBanning: boolean`

### 3.39. <u>`getPlayerOriginal(id: int): OriginalPlayer`</u>

Returns the original Player object for the player whose id is `id`.

<u>**Return value:**</u> An original Player object.

<u>**Parameters:**</u>

#### 3.39.1. `id: int`

### 3.40. <u>`getPlayer(id: int): NewPlayer`</u>

Returns a new and structured player object based on the original player object for the player whose id is `id`.

<u>**Return value:**</u> A new and structured player object.

<u>**Parameters:**</u>

#### 3.40.1. `id: int`

### 3.41. <u>`getPlayersOriginal(): Array<OriginalPlayer>`</u>

Returns the room's original players array.

<u>**Return value:**</u> An array that consists of original Player objects.

<u>**Parameters:**</u> None

### 3.42. <u>`getPlayers(): Array<NewPlayer>`</u>

Returns a new and structured players array based on the original players array.

### 3.43. <u>`getBallOriginal(extrapolated: boolean = true): OriginalDisc`</u>

Returns the original ball disc.

<u>**Return value:**</u> An original Disc object.

<u>**Parameters:**</u>

#### 3.43.1. `extrapolated: boolean = true`

### 3.44. <u>`getBall(extrapolated: boolean = true): NewDisc`</u>

Returns a new and structured ball disc based on the original ball disc.

<u>**Return value:**</u> A new and structured disc object.

<u>**Parameters:**</u>

#### 3.44.1. `extrapolated: boolean = true`

### 3.45. <u>`getDiscsOriginal(extrapolated: boolean = true): Array<OriginalDisc>`</u>

Returns the original disc array for this room object.

<u>**Return value:**</u> An array that consists of original Disc objects.

<u>**Parameters:**</u>

#### 3.45.1. `extrapolated: boolean = true`

### 3.46. <u>`getDiscs(extrapolated: boolean = true): Array<NewDisc>`</u>

Returns a new and structured disc array based on the original disc array for this room object.

<u>**Return value:**</u> An array that consists of new and structured disc objects.

<u>**Parameters:**</u>

#### 3.46.1. `extrapolated: boolean = true`

### 3.47. <u>`getDiscOriginal(discId: int, extrapolated: boolean = true): OriginalDisc`</u>

Returns the original disc whose id is `discId`.

<u>**Return value:**</u> An original Disc object.

<u>**Parameters:**</u>

#### 3.47.1. `discId: int`
#### 3.47.2. `extrapolated: boolean = true`

### 3.48. <u>`getDisc(discId: int, extrapolated: boolean = true): NewDisc`</u>

Returns a new and structured disc based on the original disc whose id is `discId`.

<u>**Return value:**</u> A new and structured disc object.

<u>**Parameters:**</u>

#### 3.48.1. `discId: int`
#### 3.48.2. `extrapolated: boolean = true`

### 3.49. <u>`getPlayerDiscOriginal(playerId: int, extrapolated: boolean = true): OriginalDisc`</u>

Returns the original disc that belongs to the player whose id is `playerId`.

<u>**Return value:**</u> An original Disc object.

<u>**Parameters:**</u>

#### 3.49.1. `playerId: int`
#### 3.49.2. `extrapolated: boolean = true`

### 3.50. <u>`getPlayerDisc(playerId: int, extrapolated: boolean = true): NewDisc`</u>

Returns a new and structured disc based on the original disc that belongs to the player whose id is `playerId`.

<u>**Return value:**</u> A new and structured disc object.

<u>**Parameters:**</u>

#### 3.50.1. `playerId: int`
#### 3.50.2. `extrapolated: boolean = true`

### 3.51. <u>`getPlayerDiscOriginal_exp(playerId: int): OriginalDisc`</u>

Returns the original disc that belongs to the player whose id is `playerId`. Faster than `getPlayerDiscOriginal`, but experimental. Use at your own risk.

<u>**Return value:**</u> An original Disc object.

<u>**Parameters:**</u>

#### 3.51.1. `playerId: int`

### 3.52. <u>`getPlayerDisc_exp(playerId: int): NewDisc`</u>

Returns a new and structured disc based on the original disc that belongs to the player whose id is `playerId`. Faster than `getPlayerDisc`, but experimental. Use at your own risk.

<u>**Return value:**</u> A new and structured disc object.

<u>**Parameters:**</u>

#### 3.52.1. `playerId: int`

### 3.53. <u>`getRoomDataOriginal(): object`</u>

Returns the most important original objects that has the current room data. 

<u>**Return value:**</u> An object consisting of the following keys:

#### 3.53.1. `o: RoomState`

This is the original room state object for the current room.

#### 3.53.2. `p: GameState`

This is the original game/physical state object for the current room. It is `null` when the game is stopped.

#### 3.53.3. `ep: GameState`

This is the extrapolated game/physical state object for the current room. It is `null` when the game is stopped, and also at the beginning of the game.

#### 3.53.4. `q: HBRoom`

The internal room object that contains every original Haxball object inside the current room.

<u>**Parameters:**</u> None

### 3.54. <u>`getRoomData(extrapolated: boolean = true): object`</u>

Returns a new and structured room data object that has some of the current room data. The returning object is like a stadium json data, but with more keys. (Not explained for now.)

<u>**Return value:**</u> A new and structured room data object.

<u>**Parameters:**</u>

#### 3.54.1. `extrapolated: boolean = true`

### 3.55. <u>`getCurrentStadium(): Stadium`</u>

Returns the original stadium object that is currently active in the current room.

<u>**Return value:**</u> An original Stadium object.

<u>**Parameters:**</u>

### 3.56. <u>`stadiumChecksum(stadium: Stadium): string | null`</u>

Returns the checksum for the given stadium, or `null` for the default stadiums.

<u>**Return value:**</u> A checksum string or null.

<u>**Parameters:**</u>

#### 3.56.1. `stadium: Stadium`

### 3.57. <u>`setPluginActive(name: string, active: boolean)`</u>

Activate or deactivate the plugin whose name is `name`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.57.1. `name: string`
#### 3.57.2. `active: boolean`

### 3.58. <u>`startRecording(): boolean`</u>

Start recording replay. Recording should be stopped before calling this.

<u>**Return value:**</u> `true` if succeeded, `false` otherwise.

<u>**Parameters:**</u> None

### 3.59. <u>`stopRecording(): UInt8Array | null`</u>

Stop recording replay. Recording should be started before calling this.

<u>**Return value:**</u> `UInt8Array` data if succeeded, `null` otherwise.

<u>**Parameters:**</u> None

### 3.60. <u>`isRecording(): boolean`</u>

Returns whether the replay recorder is active or not.

<u>**Return value:**</u> `true` if replay recording is active; `false` otherwise.

<u>**Parameters:**</u> None

### 3.61. <u>`setConfig(roomConfig: RoomConfig)`</u>

Sets the `RoomConfig` object that contains all the main callbacks of this room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.61.1. `roomConfig: RoomConfig`

### 3.62. <u>`mixConfig(newRoomConfig: RoomConfig)`</u>

Adds all callbacks in `newRoomConfig` into the room's current RoomConfig object. If there is a callback with the same name, a new callback is created that calls both of them. (The current callback is called first.)

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.62.1. `newRoomConfig: RoomConfig`

### 3.63. <u>`updatePlugin(pluginIndex: int, newPluginObj: Plugin)`</u>

Replaces the `Plugin` at the specified `pluginIndex` with the `newPluginObj` plugin. The old plugin is deactivated and finalized and the new plugin is initialized. If the old plugin was active before, the new plugin is also activated. The names of the plugins must be the same.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.63.1. `pluginIndex: int`
#### 3.63.2. `newPluginObj: Plugin`

### 3.64. <u>`setRenderer(renderer: Renderer)`</u>

Sets the `Renderer` object that will render the game. If exists, the old renderer is finalized and the new renderer is initialized.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.64.1. `renderer: Renderer`

## 4. Sandbox Mode Functions

These functions are not supported by the original Haxball client. You would need to create `CustomEvent`s to use them within a synchronized(network) environment. For now, the game must NOT be stopped for these functions to work.

### 4.1. <u>`takeSnapshot(): RoomStateSnapshot`</u>

Returns a snapshot of the current game state. you can load this object directly into sandbox using its `useSnapshot(roomState)` function. Note that the values stored here are the currently active values, not the static and stored ones.

### 4.2. <u>`exportStadium(): object`</u>

Returns all current game objects in hbs/json format. Note that the values written here are the currently active values, not the static and stored ones.

### 4.3. <u>`createVertex(data: object): Vertex`</u>

Creates a vertex object in memory and returns it. 

<u>**Return value:**</u> an original Vertex object.

<u>**Parameters:**</u>

#### 4.3.1. `data: object`

An object with following keys:

#### 4.3.1.1. `x: number`
#### 4.3.1.2. `y: number` 
#### 4.3.1.3. `bCoef: number | null`
#### 4.3.1.4. `cMask: Array<string> | null`
#### 4.3.1.5. `cGroup: Array<string> | null`

### 4.4. <u>`createSegment(data: object): Segment`</u>

Creates a segment object in memory using vertex indices and returns it. The vertices must exist at the given indices in the `vertices` array of the current room.

<u>**Return value:**</u> An original Segment object.

<u>**Parameters:**</u>

#### 4.4.1. `data: object`

An object with following keys:

#### 4.4.1.1. `v0: number`
#### 4.4.1.2. `v1: number`
#### 4.4.1.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.4.1.4. `bias: number | null`
#### 4.4.1.5. `curve: number | null`
#### 4.4.1.6. `curveF: number | null`
#### 4.4.1.7. `vis: boolean | null`
#### 4.4.1.8. `bCoef: number | null`
#### 4.4.1.9. `cMask: Array<string> | null`
#### 4.4.1.10. `cGroup: Array<string> | null`

### 4.5. <u>`createSegmentFromObj(data: object): Segment`</u>

Creates a segment object in memory using vertex objects and returns it. 

<u>**Return value:**</u> An original Segment object.

<u>**Parameters:**</u>

#### 4.5.1. `data: object`

An object with following keys:

#### 4.5.1.1. `v0: Vertex`
#### 4.5.1.2. `v1: Vertex`
#### 4.5.1.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.5.1.4. `bias: number | null`
#### 4.5.1.5. `curve: number | null`
#### 4.5.1.6. `curveF: number | null`
#### 4.5.1.7. `vis: boolean | null`
#### 4.5.1.8. `bCoef: number | null`
#### 4.5.1.9. `cMask: Array<string> | null`
#### 4.5.1.10. `cGroup: Array<string> | null`

### 4.6. <u>`createGoal(data: object): Goal`</u>

Creates a goal object in memory and returns it.

<u>**Return value:**</u> An original Goal object.

<u>**Parameters:**</u>

#### 4.6.1. `data: object`

An object with following keys:

#### 4.6.1.1. `p0: [x: number, y: number]`
#### 4.6.1.2. `p1: [x: number, y: number]`
#### 4.6.1.3. `team: "red" | "blue"`

### 4.7. <u>`createPlane(data: object): Plane`</u>

Creates a plane object in memory and returns it.

<u>**Return value:**</u> An original Plane object.

<u>**Parameters:**</u>

#### 4.7.1. `data: object`

An object with following keys:

#### 4.7.1.1. `normal: [x: number, y: number]`
#### 4.7.1.2. `dist: number`
#### 4.7.1.3. `bCoef: number | null`
#### 4.7.1.4. `cMask: Array<string> | null`
#### 4.7.1.5. `cGroup: Array<string> | null`

### 4.8. <u>`createDisc(data: object): Disc`</u>

Creates a disc object in memory and returns it.

<u>**Return value:**</u> An original Disc object.

<u>**Parameters:**</u>

#### 4.8.1. `data: object`

An object with following keys:

#### 4.8.1.1. `pos: [x: number, y: number]`
#### 4.8.1.2. `speed: [x: number, y: number] | null`
#### 4.8.1.3. `gravity: [x: number, y: number] | null`
#### 4.8.1.4. `radius: number`
#### 4.8.1.5. `invMass: number | null`
#### 4.8.1.6. `damping: number | null`
#### 4.8.1.7. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.8.1.8. `bCoef: number | null`
#### 4.8.1.9. `cMask: Array<string> | null`
#### 4.8.1.10. `cGroup: Array<string> | null`

### 4.9. <u>`createJoint(data: object): Joint`</u>

Creates a joint object in memory using disc indices and returns it.

<u>**Return value:**</u> An original Joint object.

<u>**Parameters:**</u>

#### 4.9.1. `data: object`

An object with following keys:

#### 4.9.1.1. `d0: number`
#### 4.9.1.2. `d1: number`
#### 4.9.1.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.9.1.4. `strength: "rigid" | number | null`
#### 4.9.1.5. `length: number | [min: number, max: number] | null`

### 4.10. <u>`createJointFromObj(data: object): Joint`</u>

Creates a joint object in memory using disc objects and returns it.

<u>**Return value:**</u> An original Joint object.

<u>**Parameters:**</u>

#### 4.10.1. `data: object`

An object with following keys:

#### 4.10.1.1. `d0: Disc`
#### 4.10.1.2. `d1: Disc`
#### 4.10.1.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.10.1.4. `strength: "rigid" | number | null`
#### 4.10.1.5. `length: number | [min: number, max: number] | null`

### 4.11. <u>`addVertex(data: object)`</u>

Creates a vertex object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.11.1. `data: object`

An object with following keys:

#### 4.11.1.1. `x: number`
#### 4.11.1.2. `y: number` 
#### 4.11.1.3. `bCoef: number | null`
#### 4.11.1.4. `cMask: Array<string> | null`
#### 4.11.1.5. `cGroup: Array<string> | null`

### 4.12. <u>`addSegment(data: object)`</u>

Creates a segment object using vertex indices and adds it to the current stadium. The vertices must exist at the given indices in the `vertices` array of the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.12.1. `data: object`

An object with following keys:

#### 4.12.1.1. `v0: number`
#### 4.12.1.2. `v1: number`
#### 4.12.1.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.12.1.4. `bias: number | null`
#### 4.12.1.5. `curve: number | null`
#### 4.12.1.6. `curveF: number | null`
#### 4.12.1.7. `vis: boolean | null`
#### 4.12.1.8. `bCoef: number | null`
#### 4.12.1.9. `cMask: Array<string> | null`
#### 4.12.1.10. `cGroup: Array<string> | null`

### 4.13. <u>`addGoal(data: object)`</u>

Creates a goal object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.13.1. `data: object`

An object with following keys:

#### 4.13.1.1. `p0: [x: number, y: number]`
#### 4.13.1.2. `p1: [x: number, y: number]`
#### 4.13.1.3. `team: "red" | "blue"`

### 4.14. <u>`addPlane(data: object)`</u>

Creates a plane object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.14.1. `data: object`

An object with following keys:

#### 4.14.1.1. `normal: [x: number, y: number]`
#### 4.14.1.2. `dist: number`
#### 4.14.1.3. `bCoef: number | null`
#### 4.14.1.4. `cMask: Array<string> | null`
#### 4.14.1.5. `cGroup: Array<string> | null`

### 4.15. <u>`addDisc(data: object)`</u>

Creates a disc object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.15.1. `data: object`

An object with following keys:

#### 4.15.1.1. `pos: [x: number, y: number]`
#### 4.15.1.2. `speed: [x: number, y: number] | null`
#### 4.15.1.3. `gravity: [x: number, y: number] | null`
#### 4.15.1.4. `radius: number`
#### 4.15.1.5. `invMass: number | null`
#### 4.15.1.6. `damping: number | null`
#### 4.15.1.7. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.15.1.8. `bCoef: number | null`
#### 4.15.1.9. `cMask: Array<string> | null`
#### 4.15.1.10. `cGroup: Array<string> | null`

### 4.16. <u>`addJoint(data: object)`</u>

Creates a joint object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.16.1. `data: object`

An object with following keys:

#### 4.16.1.1. `d0: number`
#### 4.16.1.2. `d1: number`
#### 4.16.1.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.16.1.4. `strength: "rigid" | number | null`
#### 4.16.1.5. `length: number | [min: number, max: number] | null`

### 4.17. <u>`addSpawnPoint(data: object)`</u>

Adds a spawn point with given coordinate to the given team in the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.17.1. `data: object`

An object with following keys:

#### 4.17.1.1. `x: number`
#### 4.17.1.2. `y: number`
#### 4.17.1.3. `team: "red" | "blue"`

### 4.18. <u>`addPlayer(data: object)`</u>

Adds a player with given properties to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.18.1. `data: object`

An object with following keys:

#### 4.18.1.1. `id: integer`
#### 4.18.1.2. `name: string`
#### 4.18.1.3. `avatar: string`
#### 4.18.1.4. `flag: string`
#### 4.18.1.5. `team: "spec" | "red" | "blue"`
#### 4.18.1.6. `pos: [x: number, y: number] | null`
#### 4.18.1.7. `speed: [x: number, y: number] | null`
#### 4.18.1.8. `gravity: [x: number, y: number] | null`
#### 4.18.1.9. `radius: number | null`
#### 4.18.1.10. `invMass: number | null`
#### 4.18.1.11. `damping: number | null`
#### 4.18.1.12. `bCoef: number | null`
#### 4.18.1.13. `cMask: Array<string> | null`
#### 4.18.1.14. `cGroup: Array<string> | null`

### 4.19. <u>`findVertexIndicesOfSegmentObj(obj: Segment): Array<int>`</u>

Returns the indices of vertices that form the given segment(`obj`). 

<u>**Return value:**</u> An array in this format: `[index1: int, index2: int]`. `index1` and `index2` are the indices of the 1st and 2nd vertices of the queried segment.

<u>**Parameters:**</u>

#### 4.19.1. `obj: Segment`

### 4.20. <u>`findVertexIndicesOfSegment(idx: int): Array<int>`</u>

Returns the indices of vertices that form the `idx`th segment object. 

<u>**Return value:**</u> An array in this format: `[index1: int, index2: int]`. `index1` and `index2` are the indices of the 1st and 2nd vertices of the queried segment.

<u>**Parameters:**</u>

#### 4.20.1. `idx: int`

### 4.21. <u>`updateVertex(idx: int, data: object)`</u>

Updates the `idx`th vertex's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.21.1. `idx: int`

#### 4.21.2. `data: object`

An object with following keys:

#### 4.21.2.1. `x: number | null`
#### 4.21.2.2. `y: number | null` 
#### 4.21.2.3. `bCoef: number | null`
#### 4.21.2.4. `cMask: Array<string> | null`
#### 4.21.2.5. `cGroup: Array<string> | null`

### 4.22. <u>`updateSegment(idx: int, data: object)`</u>

Updates the `idx`th segment's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.22.1. `idx: int`

#### 4.22.2. `data: object`

An object with following keys:

#### 4.22.2.1. `v0: number | null`
#### 4.22.2.2. `v1: number | null`
#### 4.22.2.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.22.2.4. `bias: number | null`
#### 4.22.2.5. `curve: number | null`
#### 4.22.2.6. `curveF: number | null`
#### 4.22.2.7. `vis: boolean | null`
#### 4.22.2.8. `bCoef: number | null`
#### 4.22.2.9. `cMask: Array<string> | null`
#### 4.22.2.10. `cGroup: Array<string> | null`

### 4.23. <u>`updateGoal(idx: int, data: object)`</u>

Updates the `idx`th goal's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.23.1. `idx: int`

#### 4.23.2. `data: object`

An object with following keys:

#### 4.23.2.1. `p0: [x: number, y: number] | null`
#### 4.23.2.2. `p1: [x: number, y: number] | null`
#### 4.23.2.3. `team: "red" | "blue" | null`

### 4.24. <u>`updatePlane(idx: int, data: object)`</u>

Updates the `idx`th plane's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.24.1. `idx: int`

#### 4.24.2. `data: object`

An object with following keys:

#### 4.24.2.1. `normal: [x: number, y: number] | null`
#### 4.24.2.2. `dist: number | null`
#### 4.24.2.3. `bCoef: number | null`
#### 4.24.2.4. `cMask: Array<string> | null`
#### 4.24.2.5. `cGroup: Array<string> | null`

### 4.25. <u>`updateDisc(idx: int, data: object)`</u>

Updates the `idx`th disc's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.25.1. `idx: int`

#### 4.25.2. `data: object`

An object with following keys:

#### 4.25.2.1. `pos: [x: number, y: number] | null`
#### 4.25.2.2. `speed: [x: number, y: number] | null`
#### 4.25.2.3. `gravity: [x: number, y: number] | null`
#### 4.25.2.4. `radius: number | null`
#### 4.25.2.5. `invMass: number | null`
#### 4.25.2.6. `damping: number | null`
#### 4.25.2.7. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.25.2.8. `bCoef: number | null`
#### 4.25.2.9. `cMask: Array<string> | null`
#### 4.25.2.10. `cGroup: Array<string> | null`

### 4.26. <u>`updateDiscObj(discObj: Disc, data: object)`</u>

Updates the given disc object(`discObj`)'s only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.26.1. `idx: int`

#### 4.26.2. `data: object`

An object with following keys:

#### 4.26.2.1. `pos: [x: number, y: number] | null`
#### 4.26.2.2. `speed: [x: number, y: number] | null`
#### 4.26.2.3. `gravity: [x: number, y: number] | null`
#### 4.26.2.4. `radius: number | null`
#### 4.26.2.5. `invMass: number | null`
#### 4.26.2.6. `damping: number | null`
#### 4.26.2.7. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.26.2.8. `bCoef: number | null`
#### 4.26.2.9. `cMask: Array<string> | null`
#### 4.26.2.10. `cGroup: Array<string> | null`

### 4.27. <u>`updateJoint(idx: int, data: object)`</u>

<u>**Return value:**</u> void

<u>**Parameters:**</u>

Updates the `idx`th joint's only the given values.

#### 4.27.1. `idx: int`

#### 4.27.2. `data: object`

An object with following keys:

#### 4.27.2.1. `d0: number | null`
#### 4.27.2.2. `d1: number | null`
#### 4.27.2.3. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.27.2.4. `strength: "rigid" | number | null`
#### 4.27.2.5. `length: number | [min: number, max: number] | null`

### 4.28. <u>`updateSpawnPoint(idx: int, team: "red" | "blue", data: object)`</u>

Updates the `idx`th spawn point in team(`team`) using only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.28.1. `idx: int`

#### 4.28.2. `team: "red" | "blue"`

#### 4.28.3. `data: object`

An object with following keys:

#### 4.28.3.1. `x: number | null`
#### 4.28.3.2. `y: number | null`
#### 4.28.3.3. `team: "red" | "blue" | null`

### 4.29. <u>`updatePlayer(playerId: int, data: object)`</u>

Updates the player(`playerId`)'s only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.29.1. `playerId: int`

#### 4.29.2. `data: object`

An object with following keys:

#### 4.29.2.1. `name: string | null`
#### 4.29.2.2. `avatar: string | null`
#### 4.29.2.3. `flag: string | null`
#### 4.29.2.4. `team: "spec" | "red" | "blue" | null`
#### 4.29.2.5. `pos: [x: number, y: number] | null`
#### 4.29.2.6. `speed: [x: number, y: number] | null`
#### 4.29.2.7. `gravity: [x: number, y: number] | null`
#### 4.29.2.8. `radius: number | null`
#### 4.29.2.9. `invMass: number | null`
#### 4.29.2.10. `damping: number | null`
#### 4.29.2.11. `bCoef: number | null`
#### 4.29.2.12. `cMask: Array<string> | null`
#### 4.29.2.13. `cGroup: Array<string> | null`

### 4.30. <u>`removeVertex(idx: int)`</u>

Removes the `idx`th vertex from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.30.1. `idx: int`

### 4.31. <u>`removeSegment(idx: int)`</u>

Removes the `idx`th segment from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.31.1. `idx: int`

### 4.32. <u>`removeGoal(idx: int)`</u>

Removes the `idx`th goal from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.32.1. `idx: int`

### 4.33. <u>`removePlane(idx: int)`</u>

Removes the `idx`th plane from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.33.1. `idx: int`

### 4.34. <u>`removeDisc(idx: int)`</u>

Removes the `idx`th disc from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.34.1. `idx: int`

### 4.35. <u>`removeJoint(idx: int)`</u>

Removes the `idx`th joint from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.35.1. `idx: int`

### 4.36. <u>`removeSpawnPoint(idx: int, team: string)`</u>

Removes the `idx`th spawn point of team(`team`) from the current stadium. `team`: `"red" | "blue"`

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.36.1. `idx: int`
#### 4.36.2. `team: "red" | "blue"`

### 4.37. <u>`removePlayer(playerId: int)`</u>

Removes the player(`playerId`) from the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.37.1. `playerId: int`

### 4.38. <u>`updateStadiumPlayerPhysics(data: object)`</u>

Updates the current stadium's only the given player physics values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.38.1. `data: object`

An object with following keys:

#### 4.38.1.1. `radius: number | null`
#### 4.38.1.2. `gravity: [x: number, y: number] | null`
#### 4.38.1.3. `invMass: number | null`
#### 4.38.1.4. `bCoef: number | null`
#### 4.38.1.5. `cGroup: Array<string> | null`
#### 4.38.1.6. `damping: number | null`
#### 4.38.1.7. `kickingDamping: number | null`
#### 4.38.1.8. `acceleration: number | null`
#### 4.38.1.9. `kickingAcceleration: number | null`
#### 4.38.1.10. `kickStrength: number | null`
#### 4.38.1.11. `kickback: number | null`

### 4.39. <u>`updateStadiumBg(data: object)`</u>

Updates the current stadium's only the given background values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.39.1. `data: object`

An object with following keys:

#### 4.39.1.1. `type: 0 | 1 | 2 | null`
`0`: "none", `1`: "grass", `2`: "hockey"
#### 4.39.1.2. `width: number | null`
#### 4.39.1.3. `height: number | null`
#### 4.39.1.4. `kickOffRadius: number | null`
#### 4.39.1.5. `cornerRadius: number | null`
#### 4.39.1.6. `color: "transparent" | string | [r: number, g: number, b: number] | null`
#### 4.39.1.7. `goalLine: number | null`

### 4.40. <u>`updateStadiumGeneral(data: object)`</u>

Updates the current stadium's only the given general values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.40.1. `data: object`

An object with following keys:

#### 4.40.1.1. `name: string | null`
#### 4.40.1.2. `width: number | null`
#### 4.40.1.3. `height: number | null`
#### 4.40.1.4. `maxViewWidth: number | null`
#### 4.40.1.5. `cameraFollow: 0 | 1 | null`
`0`: "", `1`: "player"
#### 4.40.1.6. `spawnDistance: number | null`
#### 4.40.1.7. `kickOffReset: boolean | null`
`true`: "full", `false`: "partial"
#### 4.40.1.8. `canBeStored: boolean | null`

## 5. Fake Event Triggers

These functions are intended to be used in host mode to create/control in-memory bot players that will run much more efficiently than standard networking bot players. They also work for normal player objects, and can be used to create some events belonging to a player that did not originate from that player. Most of these fake events also trigger an `onOperationReceived` call before being sent to clients.

### 5.1. <u>`fakePlayerJoin(id: int, name: string, flag: string, avatar: string, conn: string, auth: string)`</u>

Triggers a fake join room event; which in turn creates a new in-memory player object. If there was a player before with this id, old resources are automatically reassigned to this new player object, and that player will wake up.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.1.1. `id: int`
0 <= `id` <= 65535
#### 5.1.2. `name: string`
#### 5.1.3. `flag: string`
#### 5.1.4. `avatar: string`
#### 5.1.5. `conn: string`
#### 5.1.6. `auth: string`

### 5.2. <u>`fakePlayerLeave(id: int): object`</u>

Triggers a fake leave room event. The player, although seemingly leaving the room, still watches the room, waiting for a new fake player join event. All parameters except `id` may be different in the new `fakePlayerJoin` call, which allows player's `name`, `flag`, `avatar`, `conn` and `auth` to change without the player entirely leaving the room.

Returns the player's properties so that you may pass them to `fakePlayerJoin` at a later time to re-insert that player. 

<u>**Return value:**</u> An object that has the following strucure: `{ id: int, name: string, flag: string, avatar: string, conn: string, auth: string }`.

<u>**Parameters:**</u>

#### 5.2.1. `id: int`
passing `id` = 0 causes desync on clients (because there's a special check for the case `id` = 0 in original clients).

### 5.3. <u>`fakeSendPlayerInput(input: int, byId: int)`</u>

Triggers a fake input(keys) event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.3.1. `input: int`
0<=`input`<=31
#### 5.3.2. `byId: int`

### 5.4. <u>`fakeSendPlayerChat(msg: string, byId: int)`</u>

Triggers a fake chat event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.4.1. `msg: string`
#### 5.4.2. `byId: int`

### 5.5. <u>`fakeSetPlayerChatIndicator(value: boolean, byId: int)`</u>

Triggers a fake chat indicator change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.5.1. `value: boolean`
#### 5.5.2. `byId: int`

### 5.6. <u>`fakeSetPlayerAvatar(value: string, byId: int)`</u>

Triggers a fake avatar change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.6.1. `value: string`
#### 5.6.2. `byId: int`

### 5.7. <u>`fakeSetPlayerAdmin(playerId: int, value: boolean, byId: int)`</u>

Triggers a fake admin status change event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.7.1. `playerId: int`
#### 5.7.2. `value: boolean`
#### 5.7.3. `byId: int`

### 5.8. <u>`fakeSetPlayerSync(value: boolean, byId: int)`</u>

Triggers a fake player sync status change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.8.1. `value: boolean`
#### 5.8.2. `byId: int`

### 5.9. <u>`fakeSetStadium(value: Stadium, byId: int)`</u>

Triggers a fake stadium change event that apparently originated from the player whose id is `byId`. only works if game is stopped.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.9.1. `value: Stadium`
#### 5.9.2. `byId: int`

### 5.10. <u>`fakeStartGame(byId: int)`</u>

Triggers a fake game start event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.10.1. `byId: int`

### 5.11. <u>`fakeStopGame(byId: int)`</u>

Triggers a fake game stop event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.11.1. `byId: int`

### 5.12. <u>`fakeSetGamePaused(value: boolean, byId: int)`</u>

Triggers a fake game pause/resume event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.12.1. `value: boolean`
#### 5.12.2. `byId: int`

### 5.13. <u>`fakeSetScoreLimit(value: int, byId: int)`</u>

Triggers a fake score limit change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.13.1. `value: int`
`value`>=0
#### 5.13.2. `byId: int`

### 5.14. <u>`fakeSetTimeLimit(value: int, byId: int)`</u>

Triggers a fake time limit change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.14.1. `value: int`
`value`>=0
#### 5.14.2. `byId: int`

### 5.15. <u>`fakeSetTeamsLock(value: boolean, byId: int)`</u>

Triggers a fake teams lock change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.15.1. `value: boolean`
#### 5.15.2. `byId: int`

### 5.16. <u>`fakeAutoTeams(byId: int)`</u>

Triggers a fake auto teams event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.16.1. `byId: int`

### 5.17. <u>`fakeSetPlayerTeam(playerId: int, teamId: int, byId: int)`</u>

Triggers a fake player team change event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.17.1. `playerId: int`
#### 5.17.2. `teamId: int`
0<=`teamId`<=2
#### 5.17.3. `byId: int`

### 5.18. <u>`fakeSetKickRateLimit(min: int, rate: int, burst: int, byId: int)`</u>

Triggers a fake kick rate limit change event that apparently originated from `player(byId)`. 

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.18.1. `min: int`
`min`>=0.
#### 5.18.2. `rate: int`
`rate`>=0.
#### 5.18.3. `burst: int`
`burst`>=0.
#### 5.18.4. `byId: int`

### 5.19. <u>`fakeSetTeamColors(teamId: int, angle: int, colors: Array<int>, byId: int)`</u>

Triggers a team color change event for the team whose id is `teamId` that apparently originated from the player whose id is `byId`. 

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.19.1. `teamId: int`
#### 5.19.2. `angle: int`
0<=`angle`<=180
#### 5.19.3. `colors: Array<int>`
`colors` must be an array of type (0 <= `integer` <= 16777215) that contains at most 4 integers`
#### 5.19.4. `byId: int`

### 5.20. <u>`fakeKickPlayer(playerId: int, reason: string, ban: boolean, byId: int)`</u>

Triggers a fake leave/kick/ban event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.20.1. `playerId: int`
#### 5.20.2. `reason: string`
#### 5.20.3. `ban: boolean`
#### 5.20.4. `byId: int`
