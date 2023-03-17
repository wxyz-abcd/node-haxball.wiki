# Room

The class/object that currently hosts all room operations. Can only be instantiated by either `Room.join` or `Room.create`.

## 1. Static Functions

These functions are used to create/join a room or room-like object.

### 1.1. <u>`Room.create(createParams: object, commonParams: HaxballClient): HaxballClient`</u>

Creates a room with given parameters.

<u>**Return value:**</u> A custom `HaxballClient` object. [[(documentation)|haxballClient]]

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

The geolocation value of the room about to be created. [[(documentation)|geoLocation]]

##### 1.1.1.6. `playerCount: int | null`

If set to an `int`, fixes the current player count to this specific value.

##### 1.1.1.7. `maxPlayerCount: int`

The maximum allowed player count in the room.

##### 1.1.1.8. `unlimitedPlayerCount: boolean`

If set to `true`, bypasses the player count checks, resulting in unlimited maximum player count. However, the default backend will not show the room in the room list if the player count > `30`.

##### 1.1.1.9. `fakePassword: boolean | null`

If set to `true` or `false`, the room will set its password-protected status to your value. Passing `null` disables this behaviour.

##### 1.1.1.10. `showInRoomList: boolean`

Whether to show this room in the room list or not.

##### 1.1.1.11. `onError: Function(error: HBError, clientConnectionObj: ClientConnection)`

Called when a exception is thrown by one of the client connections. clientConnectionObj is the connection object of the client that caused the exception. The connection will be closed just after this callback is executed.

#### 1.1.2. commonParams: HaxballClient

A custom `HaxballClient`-like object. [[(documentation)|haxballClient]]

### 1.2. <u>`join(joinParams: object, commonParams: HaxballClient): HaxballClient`</u>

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

A custom `HaxballClient`-like object. [[(documentation)|haxballClient]]

### 1.3. <u>`sandbox(callbacks: object, options: object): SandboxRoom`</u>

Creates a sandbox room object.

<u>**Return value:**</u>

An instance of the SandboxRoom structure [[(documentation)|sandboxRoom]].

<u>**Parameters:**</u>

#### 1.3.1.1. `callbacks: object`

An object that may have all callbacks defined in sections `2`, `3.1`, `4` and `6` of our event callbacks [[documentation|commonEventCallbacks]]. In addition, it is possible to use a render callback that has the same signature as defined in section `3.3` of our `Renderer` [[documentation|renderer]].

#### 1.3.1.2. `options: object`

An object with the following structure:

```ts
options = {
  controlledPlayerId: int | null,
  requestAnimationFrame: ((callback: function, ...args: any[])=>number) | null, 
  cancelAnimationFrame: ((handle: number)=>void) | null,
  fps_limit: int | null
}
```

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

### 2.2. `client: HaxballClient`

A reference to a HaxballClient[[(documentation)|haxballClient]] object. This object is used internally. 

### 2.3. `currentPlayerId: int`

Current player's id.

### 2.4. `currentPlayer: Player`

The original current player object.

### 2.5. `sdp: text`

Current room's sdp value. (only for client rooms)

### 2.6. `kickTimeout: int`

Time between releasing and re-pressing the kick key. `kickTimeout` <= `0` means that this feature is disabled. (in milliseconds, defaults to `-1`)

### 2.7. `renderer: Renderer`

Room's current renderer object. Might be null.

### 2.8. `plugins: Array<Plugin>`

Array of all available plugins. This is used internally to restore the order of plugins while a plugin is being activated/deactivated.

### 2.9. `activePlugins: Array<Plugin>`

Array of currently active plugins. This is used internally for callbacks.

### 2.10. `pluginsMap: object`

All available plugins mapped as `pluginsMap[plugin.name] = plugin`, for meaningful communication between plugins/renderers/roomConfigs inside our custom Plugin/Renderer/RoomConfig codes.

### 2.11. `name: string`

Current name of the room. read-only.

### 2.12. `link: string`

Current url of the room. read-only.

### 2.13. `timeLimit: int`

The game's current time limit. read-only.

### 2.14. `scoreLimit: int`

The game's current score limit. read-only.

### 2.15. `stadium: Stadium`

Current stadium object of the room. read-only.

### 2.16. `redScore: int | null`

Red team's current score. `null` if game is not active. read-only.

### 2.17. `blueScore: int | null`

Blue team's current score. `null` if game is not active. read-only.

### 2.18. `timeElapsed: int | null`

Elapsed time in current game. `null` if game is not active. read-only.

## 3. Functions

### 3.1. <u>`leave()`</u>

Releases all objects created by this Room object and leaves the room.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.2. <u>`setProperties(properties: object)`</u>

Sets the room's `properties`.  Only room host can use this function.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.2.1. `properties: object`

An object that might has the following structure:

```ts
properties = {
  name: string | null,
  password: string | null,
  geo: GeoLocation | null,
  playerCount: int | null,
  maxPlayerCount: int | null,
  fakePassword: boolean | null
}
```

You might omit any key if you don't want to change its value.

#### 3.2.1.1. `name: string | null`

The desired name of the current room.

#### 3.2.1.2. `password: string | null`

The desired password of the current room, or `null` to clear the password.

#### 3.2.1.3. `geo: GeoLocation | null`

The desired geolocation of the current room. [[(documentation)|geoLocation]]

#### 3.2.1.4. `playerCount: int | null`

An integer value to fix the player count of the current room to that number, or `null` to return to normal behaviour. Original Haxball backend has the current restriction about this value: `0` <= `playerCount` <= `30`. If the room does not satisfy this, it is not shown in the room list.

#### 3.2.1.5. `maxPlayerCount: int | null`

The maximum player count value of the current room. Original Haxball backend has the current restriction about this value: `0` <= `maxPlayerCount` <= `30`. If the room does not satisfy this, it is not shown in the room list.

#### 3.2.1.6. `fakePassword: boolean | null`

If set to `true` or `false`, the room will set its password-protected status to your value. Passing `null` disables this behaviour.

### 3.3. <u>`setRecaptcha(on: boolean)`</u>

Enables or disables recaptcha-solving to join this room. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.3.1. `on: boolean`

Whether we want to activate recaptcha or not.

### 3.4. <u>`setKickRateLimit(min: int, rate: int, burst: int)`</u>

Sets the kick rate limit of the current room. admins-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.4.1. `min: int`

The desired `min` value of kick rate limit. `0` <= `min` <= `255`.

#### 3.4.2. `rate: int`

The desired `rate` value of kick rate limit. `0` <= `rate` <= `255`.

#### 3.4.3. `burst: int`

The desired `burst` value of kick rate limit. `0` <= `burst` <= `100`.

### 3.5. <u>`setHandicap(handicap: int)`</u>

Sets the current player's `handicap` value in msecs.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.5.1. `handicap: int`

The desired handicap value. `0` <= `handicap` <= `300`.

### 3.6. <u>`setExtrapolation(extrapolation: int)`</u>

Sets the current player's `extrapolation` value in msecs.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.6.1. `extrapolation: int`

The desired extrapolation value. -`200` <= `extrapolation` <= `200`.

### 3.7. <u>`clearBans()`</u>

Clears all bans. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.8. <u>`setAvatar(avatar: string)`</u>

Sets the current player's client `avatar` value.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.8.1. `avatar: string`

The desired avatar value. `avatar.length` must be <= `2`.

### 3.9. <u>`setPlayerAvatar(id: int, value: string, headless: boolean)`</u>

Sets the avatar to `value` for the player whose id is `id`. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.9.1. `id: int`

Id of the player whose avatar is being changed.

#### 3.9.2. `value: string`

The desired avatar value. `avatar.length` must be <= `2`.

#### 3.9.3. `headless: boolean`

If `true`, sets the headless avatar. Otherwise, sets the client avatar.

### 3.10. <u>`setChatIndicatorActive(active: boolean)`</u>

Sets the current player's chat indicator status.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.10.1. `active: boolean`

`true` activates the chat indicator, `false` deactivates it.

### 3.11. <u>`setTeamColors(teamId: int, angle: int, ...colors: string)`</u>

Sets the team colors for the team whose id is `teamId`. admins-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.11.1. `teamId: int`

Id of the team whose colors are desired to be changed. Can either be `1`(red) or `2`(blue).

#### 3.11.2. `angle: int`

The desired angle of stripes. Should be between `-180` and `180`.

#### 3.11.3. `...colors: string`

Minimum 1, maximum 4 parseable(hex-rgb) color parameters. First parameter is the text color, and the others are stripe colors.

### 3.12. <u>`setUnlimitedPlayerCount(on: boolean)`</u>

When a player joins the room, the engine is first checking whether the current player count>=room's maximum player count value. This function enables or disables this check. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.12.1. `on: boolean`

Whether the unlimited player count feature is desired to be active or not.

### 3.13. <u>`setFakePassword(fakePwd: boolean | null)`</u>

Fakes Haxball's backend by directly modifying the password-protectedness of the room. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.13.1. `fakePwd: boolean | null`

If `fakePwd` is `true` or `false`, the room will set its password-protected status to the passed `fakePwd` value regardless of the room's actual `password` value. Passing `null` returns to default behaviour. host-only.

### 3.14. <u>`sendChat(msg: string, targetId: int | null)`</u>

Sends a chat message.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.14.1. `msg: string`

The message that is desired to be sent. `msg.length` must be <= `140`.

#### 3.14.2. `targetId: int | null`

If `null`, the message is sent to everyone; otherwise, only the player whose id is `targetId` will receive this chat message. host-only.

### 3.15. <u>`sendAnnouncement(msg: string, targetId: int | null, color: int, style: int, sound: int)`</u>

Sends an announcement message. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.15.1. `msg: string`

The announcement message that is desired to be sent. `msg.length` must be <= `1000`.

#### 3.15.2. `targetId: int | null`

If `null`, the message is sent to everyone; otherwise, only the player whose id is `targetId` will receive this announcement.

#### 3.15.3. `color: int`

The desired color of the announcement. Range: `-1` <= `color` < `16777216`.

- The color value can be converted into a rgba string via API's `Utils.numberToColor` function.
- The special value `-1` means transparent.

#### 3.15.4. `style: int`

The desired font style of the announcement. Must be one of the following:

- `0`: use document's default font style.
- `1`: fontWeight = "bold".
- `2`: fontStyle = "italic".
- `3`: fontSize = "12px".
- `4`: fontWeight = "bold", fontSize = "12px".
- `5`: fontWeight = "italic", fontSize = "12px".

#### 3.15.5. `sound: int`

The desired sound of the announcement. Must be one of the following:

- `0`: no sound.
- `1`: chat sound.
- `2`: highlight sound.

### 3.16. <u>`setDiscProperties(discId: int, properties: object)`</u>

Sets the properties of a disc. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.16.1. `discId: int`

Id of the disc whose properties are desired to be set.

#### 3.16.2. `properties: object`

The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:

```ts
properties = {
  x: number | null
  y: number | null
  xspeed: number | null
  yspeed: number | null
  xgravity: number | null
  ygravity: number | null
  radius: number | null
  bCoeff: number | null
  invMass: number | null
  damping: number | null
  color: int | null
  cMask: int | null
  cGroup: int | null
}
```

##### 3.16.2.1. `x: number | null`

The desired x coordinate of the disc.

##### 3.16.2.2. `y: number | null`

The desired y coordinate of the disc.

##### 3.16.2.3. `xspeed: number | null`

Desired x component of the speed of the disc.

##### 3.16.2.4. `yspeed: number | null`

Desired y component of the speed of the disc.

##### 3.16.2.5. `xgravity: number | null`

Desired x component of the gravity of the disc.

##### 3.16.2.6. `ygravity: number | null`

Desired y component of the gravity of the disc.

##### 3.16.2.7. `radius: number | null`

The desired radius of the disc.

##### 3.16.2.8. `bCoeff: number | null`

The desired bouncing coefficient of the disc.

##### 3.16.2.9. `invMass: number | null`

The desired inverse mass of the disc.

##### 3.16.2.10. `damping: number | null`

The desired damping of the disc.

##### 3.16.2.11. `color: int | null`

The desired color of the disc.

##### 3.16.2.12. `cMask: int | null`

The desired collision mask of the disc.

##### 3.16.2.13. `cGroup: int | null`

The desired collision group of the disc.

### 3.17. <u>`setPlayerDiscProperties(playerId: int, properties: object)`</u>

Sets the desired disc properties of any player. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.17.1. `playerId: int`

Id of the player whose disc properties are desired to be changed.

#### 3.17.2. `properties: object`

The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:

```ts
properties = {
  x: number | null
  y: number | null
  xspeed: number | null
  yspeed: number | null
  xgravity: number | null
  ygravity: number | null
  radius: number | null
  bCoeff: number | null
  invMass: number | null
  damping: number | null
  color: int | null
  cMask: int | null
  cGroup: int | null
}
```

##### 3.17.2.1. `x: number | null`

The desired x coordinate of the disc.

##### 3.17.2.2. `y: number | null`

The desired y coordinate of the disc.

##### 3.17.2.3. `xspeed: number | null`

Desired x component of the speed of the disc.

##### 3.17.2.4. `yspeed: number | null`

Desired y component of the speed of the disc.

##### 3.17.2.5. `xgravity: number | null`

Desired x component of the gravity of the disc.

##### 3.17.2.6. `ygravity: number | null`

Desired y component of the gravity of the disc.

##### 3.17.2.7. `radius: number | null`

The desired radius of the disc.

##### 3.17.2.8. `bCoeff: number | null`

The desired bouncing coefficient of the disc.

##### 3.17.2.9. `invMass: number | null`

The desired inverse mass of the disc.

##### 3.17.2.10. `damping: number | null`

The desired damping of the disc.

##### 3.17.2.11. `color: int | null`

The desired color of the disc.

##### 3.17.2.12. `cMask: int | null`

The desired collision mask of the disc.

##### 3.17.2.13. `cGroup: int | null`

The desired collision group of the disc.

### 3.18. <u>`reorderPlayers(playerIdList: Array<int>, moveToTop: boolean)`</u>

Removes all of the players whose ids exist in the array `playerIdList`, and adds them back in the given order to the top or bottom of the player list depending on the `moveToTop` value. host-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.18.1. `playerIdList: Array<int>`

The ids of players that are desired to be removed from the room's players list, reordered to match the order in idList and added back to the room's players list.

#### 3.18.2. `moveToTop: boolean`

Whether to add the players to the top or bottom of the room's players list.

### 3.19. <u>`sendCustomEvent(type: int, data: object)`</u>

Creates a `CustomEvent` event message with given `type` and `data` properties and sends it. The values `type` and `data` completely depend on your custom event's order and logic. Note that the message can only be received by the users of this modified client.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.19.1. `type: int`

The type of the custom event.

#### 3.19.2. `data: object`

Any custom data for this specific event. This is converted to a string via `JSON.stringify` while being serialized.

### 3.20. <u>`getKeyState()`</u>

Returns the current player's key state value.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.21. <u>`setKeyState(state: int)`</u>

Sets the current player's key state value.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.21.1. `state: int`

The desired key state value. `0` <= `state` <= `31`.

### 3.22. <u>`startGame()`</u>

Starts the game. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.23. <u>`stopGame()`</u>

Stops the game. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.24. <u>`pauseGame()`</u>

Pauses or resumes the game. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.25. <u>`isGamePaused()`</u>

Returns `true` if game is paused.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.26. <u>`autoTeams()`</u>

Removes the last two players from spectators and adds them to consecutive teams. The first is always added to red, the second is always blue, etc. If there is only one player, it is added to a random team. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.27. <u>`lockTeams()`</u>

Locks or unlocks the ability for non-admin players to change teams while the game is not active. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.28. <u>`resetTeams()`</u>

Moves every player to spectators. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.29. <u>`randTeams()`</u>

Removes the last two players from spectators and adds them to consecutive teams. The first is added to a random team, the second is added to the rival of the first team, etc. If there is only one player, it is added to a random team. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u> None

### 3.30. <u>`resetTeam(teamId: int)`</u>

Moves every player in a team to spectators. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.30.1. `teamId: int`

Id of the team whose whose players will be moved to spectator.

### 3.31. <u>`setSync(value: boolean)`</u>

Sets the synchronization status of the current player.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.31.1. `value: boolean`

The desired synchronization status.

### 3.32. <u>`setCurrentStadium(stadium: Stadium, onError: Function)`</u>

Sets the current stadium to `stadium`. The game must be stopped first. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.32.1. `stadium: Stadium`

The desired stadium to be set as the room's current stadium.

#### 3.32.2. `onError: Function`

This function is called if an error occurs.

### 3.33. <u>`setTimeLimit(value: int)`</u>

Sets the time limit of the room. The game must be stopped first. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.33.1. `value: int`

The desired time limit. 0 <= `value` <= 99. `0` means unlimited.

### 3.34. <u>`setScoreLimit(value: int)`</u>

Sets the score limit of the room. The game must be stopped first. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.34.1. `value: int`

The desired score limit. 0 <= `value` <= 99. `0` means unlimited.

### 3.35. <u>`changeTeam(teamId: int)`</u>

Moves the current player to the team whose id is `teamId`. 
This operation is blocked if the current player is not admin and (the game is active or teams are locked).

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.35.1. `teamId: int`

Id of the team that is desired to join.

### 3.36. <u>`setPlayerTeam(playerId: int, teamId: int)`</u>

Moves a player to a different team. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.36.1. `playerId: int`

Id of the player to be moved to a different team.

#### 3.36.2. `teamId: int`

Id of the team to move the player to.

### 3.37. <u>`setPlayerAdmin(playerId: int, isAdmin: boolean)`</u>

Give/take away admin rights to/from a player. admin-only.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.37.1. `playerId: int`

Id of the player who will have his/her admin rights changed.

#### 3.37.2. `isAdmin: boolean`

Whether the player is desired to have admin rights or not.

### 3.38. <u>`kickPlayer(playerId: int, reason: string | null, isBanning: boolean)`</u>

Kicks or bans a player.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.38.1. `playerId: int`

Id of the player who is being kicked/banned.

#### 3.38.2. `reason: string`

The kick/ban reason. If `null`, it is interpreted as he/she leaving by himself/herself, and the `ban` value is ignored in that case.

#### 3.38.3. `isBanning: boolean`

if `true`, the player is being banned; otherwise, the player is being kicked.

### 3.39. <u>`getPlayer(id: int): Player`</u>

Returns the Player object for the player whose id is `id`.

<u>**Return value:**</u> A Player object.

<u>**Parameters:**</u>

#### 3.39.1. `id: int`

Id of the player.

### 3.40. <u>`getPlayers(): Array<Player>`</u>

Returns the room's players array.

<u>**Return value:**</u> An array that consists of Player objects.

<u>**Parameters:**</u> None

### 3.41. <u>`getBall(extrapolated: boolean = true): Disc`</u>

Returns the ball disc.

<u>**Return value:**</u> A Disc object.

<u>**Parameters:**</u>

#### 3.41.1. `extrapolated: boolean = true`

- `true`: return the latest extrapolated version.
- `false`: return the original version.

### 3.42. <u>`getDiscs(extrapolated: boolean = true): Array<Disc>`</u>

Returns the disc array of the current room.

<u>**Return value:**</u> An array that consists of Disc objects.

<u>**Parameters:**</u>

#### 3.42.1. `extrapolated: boolean = true`

- `true`: return the latest extrapolated version.
- `false`: return the original version.

### 3.43. <u>`getDisc(discId: int, extrapolated: boolean = true): Disc`</u>

Returns the disc whose id is `discId`.

<u>**Return value:**</u> A Disc object.

<u>**Parameters:**</u>

#### 3.43.1. `discId: int`

Id of the disc to be returned.

#### 3.43.2. `extrapolated: boolean = true`

- `true`: return the latest extrapolated version.
- `false`: return the original version.

### 3.44. <u>`getPlayerDisc(playerId: int, extrapolated: boolean = true): Disc`</u>

Returns the disc that belongs to the player whose id is `playerId`.

<u>**Return value:**</u> A Disc object.

<u>**Parameters:**</u>

#### 3.44.1. `playerId: int`

Id of the player whose disc is to be returned.

#### 3.44.2. `extrapolated: boolean = true`

- `true`: return the latest extrapolated version.
- `false`: return the original version.

### 3.45. <u>`getPlayerDisc_exp(playerId: int): Disc`</u>

Returns the disc that belongs to the player whose id is `playerId`. Faster than `getPlayerDisc`, but experimental. Use at your own risk.

<u>**Return value:**</u> A Disc object.

<u>**Parameters:**</u>

#### 3.45.1. `playerId: int`

Id of the player whose disc is to be returned.

### 3.46. <u>`getRoomData(): object`</u>

Returns the most important objects that have parts of the current room data. 

<u>**Return value:**</u> An object consisting of the following keys:

#### 3.46.1. `o: RoomState`

This is the original room state object for the current room.

#### 3.46.2. `p: GameState`

This is the original game/physical state object for the current room. It is `null` when the game is stopped.

#### 3.46.3. `ep: GameState`

This is the latest extrapolated game/physical state object for the current room. It is `null` when the game is stopped, and also at the beginning of the game.

#### 3.46.4. `q: HBRoom`

The internal room object that contains every original Haxball object inside the current room.

<u>**Parameters:**</u> None

### 3.47. <u>`stadiumChecksum(stadium: Stadium): string | null`</u>

Returns the checksum for the given stadium, or `null` for the default stadiums.

<u>**Return value:**</u> A checksum string or null.

<u>**Parameters:**</u>

#### 3.47.1. `stadium: Stadium`

The stadium object whose checksum is to be calculated.

### 3.48. <u>`setPluginActive(name: string, active: boolean)`</u>

Activate or deactivate the plugin whose name is `name`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.48.1. `name: string`

Name of the plugin that is desired to be activated/deactivated.

#### 3.48.2. `active: boolean`

Whether to activate(active = `true`) the plugin or to deactivate(active = `false`) it.

### 3.49. <u>`startRecording(): boolean`</u>

Start recording replay. Recording should be stopped before calling this.

<u>**Return value:**</u> `true` if succeeded, `false` otherwise.

<u>**Parameters:**</u> None

### 3.50. <u>`stopRecording(): UInt8Array | null`</u>

Stop recording replay. Recording should be started before calling this.

<u>**Return value:**</u> `UInt8Array` data if succeeded, `null` otherwise.

<u>**Parameters:**</u> None

### 3.51. <u>`isRecording(): boolean`</u>

Returns whether the replay recorder is active or not.

<u>**Return value:**</u> `true` if replay recording is active; `false` otherwise.

<u>**Parameters:**</u> None

### 3.52. <u>`setConfig(roomConfig: RoomConfig)`</u>

Sets the `RoomConfig` object that contains all the main callbacks of this room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.52.1. `roomConfig: RoomConfig`

### 3.53. <u>`mixConfig(roomConfig: RoomConfig)`</u>

Adds all callbacks in `roomConfig` into the room's current RoomConfig object. If there is a callback with the same name, a new callback is created that calls both of them. (The current callback is called first.)

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.53.1. `roomConfig: RoomConfig`

The RoomConfig object to be mixed with the current room's RoomConfig object.

### 3.54. <u>`updatePlugin(pluginIndex: int, newPluginObj: Plugin)`</u>

Replaces the `Plugin` at the specified `pluginIndex` with the `newPluginObj` plugin. The old plugin is deactivated and finalized and the new plugin is initialized. If the old plugin was active before, the new plugin is also activated. The names of the plugins must be the same.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.54.1. `pluginIndex: int`

The index of the plugin that is about to be replaced with the new Plugin object.

#### 3.54.2. `newPluginObj: Plugin`

The new Plugin object that will replace the old one.

### 3.55. <u>`setRenderer(renderer: Renderer)`</u>

Sets the `Renderer` object that will render the game. If exists, the old renderer is finalized and the new renderer is initialized.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 3.55.1. `renderer: Renderer`

The new Renderer object that will replace the old one.

## 4. Sandbox Mode Functions

These functions are not supported by the original Haxball client. You would need to create `CustomEvent`s to use them within a synchronized(network) environment. For now, the game must NOT be stopped for these functions to work.

### 4.1. <u>`takeSnapshot(): RoomStateSnapshot`</u>

Returns a snapshot of the current game state. you can load this object directly into sandbox using its `useSnapshot(roomState)` function. Note that the values stored here are the currently active values, not the static and stored ones.

### 4.2. <u>`exportStadium(): object`</u>

Returns all current game objects in hbs/json format. Note that the values written here are the currently active values, not the static and stored ones.

<u>**Return value:**</u> a json object.

### 4.3. <u>`createVertex(data: object): Vertex`</u>

Creates a vertex object in memory and returns it. 

<u>**Return value:**</u> an original Vertex object.

<u>**Parameters:**</u>

#### 4.3.1. `data: object`

An object with the following structure:

```ts
data = {
  x: number,
  y: number, 
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.3.1.1. `x: number`

The x component of the position of the new vertex.

#### 4.3.1.2. `y: number` 

The y component of the position of the new vertex.

#### 4.3.1.3. `bCoef: number | null`

The bouncing coefficient of the new vertex.

#### 4.3.1.4. `cMask: Array<string> | null`

The collision mask of the new vertex.

#### 4.3.1.5. `cGroup: Array<string> | null`

The collision group of the new vertex.

### 4.4. <u>`createSegment(data: object): Segment`</u>

Creates a segment object in memory using vertex indices and returns it. The vertices must exist at the given indices in the `vertices` array of the current room.

<u>**Return value:**</u> A Segment object.

<u>**Parameters:**</u>

#### 4.4.1. `data: object`

An object with the following structure:

```ts
data = {
  v0: int,
  v1: int,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  bias: number | null,
  curve: number | null,
  curveF: number | null,
  vis: boolean | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.4.1.1. `v0: int`

Index of the first vertex of the new segment.

#### 4.4.1.2. `v1: int`

Index of the second vertex of the new segment.

#### 4.4.1.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

Color of the new segment.

#### 4.4.1.4. `bias: number | null`

Bias of the new segment.

#### 4.4.1.5. `curve: number | null`

Curve of the new segment. (unit: angles)

#### 4.4.1.6. `curveF: number | null`

Curve of the new segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.

#### 4.4.1.7. `vis: boolean | null`

Visibility of the new segment.

#### 4.4.1.8. `bCoef: number | null`

Bouncing coefficient of the new segment.

#### 4.4.1.9. `cMask: Array<string> | null`

Collision mask of the new segment.

#### 4.4.1.10. `cGroup: Array<string> | null`

Collision group of the new segment.

### 4.5. <u>`createSegmentFromObj(data: object): Segment`</u>

Creates a segment object in memory using vertex objects and returns it. 

<u>**Return value:**</u> An original Segment object.

<u>**Parameters:**</u>

#### 4.5.1. `data: object`

An object with the following structure:

```ts
data = {
  v0: Vertex
  v1: Vertex,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  bias: number | null,
  curve: number | null,
  curveF: number | null,
  vis: boolean | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.5.1.1. `v0: Vertex`

First vertex of the new segment.

#### 4.5.1.2. `v1: Vertex`

Second vertex of the new segment.

#### 4.5.1.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

Color of the new segment.

#### 4.5.1.4. `bias: number | null`

Bias of the new segment.

#### 4.5.1.5. `curve: number | null`

Curve of the new segment. (unit: angles)

#### 4.5.1.6. `curveF: number | null`

Curve of the new segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.

#### 4.5.1.7. `vis: boolean | null`

Visibility of the new segment.

#### 4.5.1.8. `bCoef: number | null`

Bouncing coefficient of the new segment.

#### 4.5.1.9. `cMask: Array<string> | null`

Collision mask of the new segment.

#### 4.5.1.10. `cGroup: Array<string> | null`

Collision group of the new segment.

### 4.6. <u>`createGoal(data: object): Goal`</u>

Creates a goal object in memory and returns it.

<u>**Return value:**</u> An original Goal object.

<u>**Parameters:**</u>

#### 4.6.1. `data: object`

An object with the following structure:

```ts
data = {
  p0: [x: number, y: number],
  p1: [x: number, y: number],
  team: "red" | "blue"
}
```

#### 4.6.1.1. `p0: [x: number, y: number]`

The starting point of the new goal object.

#### 4.6.1.2. `p1: [x: number, y: number]`

The ending point of the new goal object.

#### 4.6.1.3. `team: "red" | "blue"`

The team of the new goal object.

### 4.7. <u>`createPlane(data: object): Plane`</u>

Creates a plane object in memory and returns it.

<u>**Return value:**</u> An original Plane object.

<u>**Parameters:**</u>

#### 4.7.1. `data: object`

An object with the following structure:

```ts
data = {
  normal: [x: number, y: number],
  dist: number,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.7.1.1. `normal: [x: number, y: number]`

The normal of the new plane. This value is normalized automatically.

#### 4.7.1.2. `dist: number`

The distance of the new plane to the origin(0,0).

#### 4.7.1.3. `bCoef: number | null`

The bouncing coefficient of the new plane.

#### 4.7.1.4. `cMask: Array<string> | null`

The collision mask of the new plane.

#### 4.7.1.5. `cGroup: Array<string> | null`

The collision group of the new plane.

### 4.8. <u>`createDisc(data: object): Disc`</u>

Creates a disc object in memory and returns it.

<u>**Return value:**</u> An original Disc object.

<u>**Parameters:**</u>

#### 4.8.1. `data: object`

An object with the following structure:

```ts
data = {
  pos: [x: number, y: number],
  speed: [x: number, y: number] | null,
  gravity: [x: number, y: number] | null,
  radius: number,
  invMass: number | null,
  damping: number | null,
  color: "transparent" | string | [r: int, g: int, b: int] | null,,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.8.1.1. `pos: [x: number, y: number]`

The position of the new disc.

#### 4.8.1.2. `speed: [x: number, y: number] | null`

The speed of the new disc.

#### 4.8.1.3. `gravity: [x: number, y: number] | null`

The gravity (acceleration) of the new disc.

#### 4.8.1.4. `radius: number`

The radius of the new disc.

#### 4.8.1.5. `invMass: number | null`

The inverse mass of the new disc.

#### 4.8.1.6. `damping: number | null`

The damping of the new disc.

#### 4.8.1.7. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The color of the new disc.

#### 4.8.1.8. `bCoef: number | null`

The bouncing coefficient of the new disc.

#### 4.8.1.9. `cMask: Array<string> | null`

The collision mask of the new disc.

#### 4.8.1.10. `cGroup: Array<string> | null`

The collision group of the new disc.

### 4.9. <u>`createJoint(data: object): Joint`</u>

Creates a joint object in memory using disc indices and returns it.

<u>**Return value:**</u> An original Joint object.

<u>**Parameters:**</u>

#### 4.9.1. `data: object`

An object with the following structure:

```ts
data = {
  d0: int,
  d1: int,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  strength: "rigid" | number | null,
  length: number | [min: number, max: number] | null
}
```

#### 4.9.1.1. `d0: int`

The first disc index of the new joint.

#### 4.9.1.2. `d1: int`

The second disc index of the new joint.

#### 4.9.1.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The color of the new joint.

#### 4.9.1.4. `strength: "rigid" | number | null`

The strengh of the new joint.

#### 4.9.1.5. `length: number | [min: number, max: number] | null`

The length of the new joint.

### 4.10. <u>`createJointFromObj(data: object): Joint`</u>

Creates a joint object in memory using disc objects and returns it.

<u>**Return value:**</u> An original Joint object.

<u>**Parameters:**</u>

#### 4.10.1. `data: object`

An object with the following structure:

```ts
data = {
  d0: Disc,
  d1: Disc,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  strength: "rigid" | number | null,
  length: number | [min: number, max: number] | null
}
```

#### 4.10.1.1. `d0: Disc`

The first disc of the new joint.

#### 4.10.1.2. `d1: Disc`

The second disc of the new joint.

#### 4.10.1.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The color of the new joint.

#### 4.10.1.4. `strength: "rigid" | number | null`

The strength of the new joint.

#### 4.10.1.5. `length: number | [min: number, max: number] | null`

The length of the new joint.

### 4.11. <u>`addVertex(data: object)`</u>

Creates a vertex object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.11.1. `data: object`

An object with the following structure:

```ts
data = {
  x: number,
  y: number, 
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.11.1.1. `x: number`

The x component of the position of the new vertex.

#### 4.11.1.2. `y: number` 

The y component of the position of the new vertex.

#### 4.11.1.3. `bCoef: number | null`

The bouncing coefficient of the new vertex.

#### 4.11.1.4. `cMask: Array<string> | null`

The collision mask of the new vertex.

#### 4.11.1.5. `cGroup: Array<string> | null`

The collision group of the new vertex.

### 4.12. <u>`addSegment(data: object)`</u>

Creates a segment object using vertex indices and adds it to the current stadium. The vertices must exist at the given indices in the `vertices` array of the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.12.1. `data: object`

An object with the following structure:

```ts
data = {
  v0: int,
  v1: int,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  bias: number | null,
  curve: number | null,
  curveF: number | null,
  vis: boolean | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.12.1.1. `v0: int`

Index of the first vertex of the new segment.

#### 4.12.1.2. `v1: int`

Index of the second vertex of the new segment.

#### 4.12.1.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

Color of the new segment.

#### 4.12.1.4. `bias: number | null`

Bias of the new segment.

#### 4.12.1.5. `curve: number | null`

Curve of the new segment. (unit: angles)

#### 4.12.1.6. `curveF: number | null`

Curve of the new segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.

#### 4.12.1.7. `vis: boolean | null`

Visibility of the new segment.

#### 4.12.1.8. `bCoef: number | null`

Bouncing coefficient of the new segment.

#### 4.12.1.9. `cMask: Array<string> | null`

Collision mask of the new segment.

#### 4.12.1.10. `cGroup: Array<string> | null`

Collision group of the new segment.

### 4.13. <u>`addGoal(data: object)`</u>

Creates a goal object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.13.1. `data: object`

An object with the following structure:

```ts
data = {
  p0: [x: number, y: number],
  p1: [x: number, y: number],
  team: "red" | "blue"
}
```

#### 4.13.1.1. `p0: [x: number, y: number]`

The starting point of the new goal object.

#### 4.13.1.2. `p1: [x: number, y: number]`

The ending point of the new goal object.

#### 4.13.1.3. `team: "red" | "blue"`

The team of the new goal object.

### 4.14. <u>`addPlane(data: object)`</u>

Creates a plane object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.14.1. `data: object`

An object with the following structure:

```ts
data = {
  normal: [x: number, y: number],
  dist: number,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.14.1.1. `normal: [x: number, y: number]`

The normal of the new plane. This value is normalized automatically.

#### 4.14.1.2. `dist: number`

The distance of the new plane to the origin(0,0).

#### 4.14.1.3. `bCoef: number | null`

The bouncing coefficient of the new plane.

#### 4.14.1.4. `cMask: Array<string> | null`

The collision mask of the new plane.

#### 4.14.1.5. `cGroup: Array<string> | null`

The collision group of the new plane.

### 4.15. <u>`addDisc(data: object)`</u>

Creates a disc object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.15.1. `data: object`

An object with the following structure:

```ts
data = {
  pos: [x: number, y: number],
  speed: [x: number, y: number] | null,
  gravity: [x: number, y: number] | null,
  radius: number,
  invMass: number | null,
  damping: number | null,
  color: "transparent" | string | [r: int, g: int, b: int] | null,,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.15.1.1. `pos: [x: number, y: number]`

The position of the new disc.

#### 4.15.1.2. `speed: [x: number, y: number] | null`

The speed of the new disc.

#### 4.15.1.3. `gravity: [x: number, y: number] | null`

The gravity (acceleration) of the new disc.

#### 4.15.1.4. `radius: number`

The radius of the new disc.

#### 4.15.1.5. `invMass: number | null`

The inverse mass of the new disc.

#### 4.15.1.6. `damping: number | null`

The damping of the new disc.

#### 4.15.1.7. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The color of the new disc.

#### 4.15.1.8. `bCoef: number | null`

The bouncing coefficient of the new disc.

#### 4.15.1.9. `cMask: Array<string> | null`

The collision mask of the new disc.

#### 4.15.1.10. `cGroup: Array<string> | null`

The collision group of the new disc.

### 4.16. <u>`addJoint(data: object)`</u>

Creates a joint object and adds it to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.16.1. `data: object`

An object with the following structure:

```ts
data = {
  d0: int,
  d1: int,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  strength: "rigid" | number | null,
  length: number | [min: number, max: number] | null
}
```

#### 4.16.1.1. `d0: int`

The first disc index of the new joint.

#### 4.16.1.2. `d1: int`

The second disc index of the new joint.

#### 4.16.1.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The color of the new joint.

#### 4.16.1.4. `strength: "rigid" | number | null`

The strengh of the new joint.

#### 4.16.1.5. `length: number | [min: number, max: number] | null`

The length of the new joint.

### 4.17. <u>`addSpawnPoint(data: object)`</u>

Adds a spawn point with given coordinate to the given team in the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.17.1. `data: object`

An object with the following structure:

```ts
data = {
  x: number,
  y: number,
  team: "red" | "blue"
}
```

#### 4.17.1.1. `x: number`

The x coordinate of the new spawn point.

#### 4.17.1.2. `y: number`

The y coordinate of the new spawn point.

#### 4.17.1.3. `team: "red" | "blue"`

The team of the new spawn point.

### 4.18. <u>`addPlayer(data: object)`</u>

Adds a player with given properties to the current stadium.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.18.1. `data: object`

An object with the following structure:

```ts
data = {
  id: int,
  name: string,
  avatar: string,
  flag: string,
  team: "spec" | "red" | "blue",
  pos: [x: number, y: number] | null,
  speed: [x: number, y: number] | null,
  gravity: [x: number, y: number] | null,
  radius: number | null,
  invMass: number | null,
  damping: number | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.18.1.1. `id: int`

The id the new player. Already existing ids should not be used. 0 < `id` < 65535.

#### 4.18.1.2. `name: string`

The name of the new player.

#### 4.18.1.3. `avatar: string`

The avatar of the new player.

#### 4.18.1.4. `flag: string`

The country code of the new player.

#### 4.18.1.5. `team: "spec" | "red" | "blue"`

The team of the new player. If this is "spec", the keys after this are ignored. Otherwise, player is moved to the specified team, a player disc is automatically generated and the below values are applied to the new disc.

#### 4.18.1.6. `pos: [x: number, y: number] | null`

The position of the new player. Team must not be "spec".

#### 4.18.1.7. `speed: [x: number, y: number] | null`

The speed of the new player. Team must not be "spec".

#### 4.18.1.8. `gravity: [x: number, y: number] | null`

The gravity (acceleration) of the new player. Team must not be "spec".

#### 4.18.1.9. `radius: number | null`

The radius of the new player. Team must not be "spec".

#### 4.18.1.10. `invMass: number | null`

The inverse mass of the new player. Team must not be "spec".

#### 4.18.1.11. `damping: number | null`

The damping of the new player. Team must not be "spec".

#### 4.18.1.12. `bCoef: number | null`

The bouncing coefficient of the new player. Team must not be "spec".

#### 4.18.1.13. `cMask: Array<string> | null`

The collision mask of the new player. Team must not be "spec".

#### 4.18.1.14. `cGroup: Array<string> | null`

The collision group of the new player. Team must not be "spec".

### 4.19. <u>`findVertexIndicesOfSegmentObj(obj: Segment): Array<int>`</u>

Returns the indices of vertices that form a segment. 

<u>**Return value:**</u> An array in this format: `[index1: int, index2: int]`. `index1` and `index2` are the indices of the 1st and 2nd vertices of the queried segment.

<u>**Parameters:**</u>

#### 4.19.1. `obj: Segment`

The segment that contain the vertices whose indices we are trying to find.

### 4.20. <u>`findVertexIndicesOfSegment(idx: int): Array<int>`</u>

Returns the indices of vertices that form a segment. 

<u>**Return value:**</u> An array in this format: `[index1: int, index2: int]`. `index1` and `index2` are the indices of the 1st and 2nd vertices of the queried segment.

<u>**Parameters:**</u>

#### 4.20.1. `idx: int`

The index of the segment that contain the vertices whose indices we are trying to find.

### 4.21. <u>`updateVertex(idx: int, data: object)`</u>

Updates the `idx`th vertex's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.21.1. `idx: int`

Index of the vertex that is desired to be updated.

#### 4.21.2. `data: object`

An object with the following structure:

```ts
data = {
  x: number | null,
  y: number | null, 
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.21.2.1. `x: number | null`

The new x coordinate of the vertex.

#### 4.21.2.2. `y: number | null` 

The new y coordinate of the vertex.

#### 4.21.2.3. `bCoef: number | null`

The new bouncing coefficient of the vertex.

#### 4.21.2.4. `cMask: Array<string> | null`

The new collision mask of the vertex.

#### 4.21.2.5. `cGroup: Array<string> | null`

The new collision group of the vertex.

### 4.22. <u>`updateSegment(idx: int, data: object)`</u>

Updates the `idx`th segment's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.22.1. `idx: int`

Index of the segment that is desired to be updated.

#### 4.22.2. `data: object`

An object with the following structure:

```ts
data = {
  v0: int | null,
  v1: int | null,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  bias: number | null,
  curve: number | null,
  curveF: number | null,
  vis: boolean | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.22.2.1. `v0: int | null`

The new first vertex index of the segment.

#### 4.22.2.2. `v1: int | null`

The new second vertex index of the segment.

#### 4.22.2.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The new color of the segment.

#### 4.22.2.4. `bias: number | null`

The new bias of the segment.

#### 4.22.2.5. `curve: number | null`

The new curve of the segment. (unit: degrees)

#### 4.22.2.6. `curveF: number | null`

The new curve of the segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.

#### 4.22.2.7. `vis: boolean | null`

The new visibility of the segment.

#### 4.22.2.8. `bCoef: number | null`

The new bouncing coefficient of the segment.

#### 4.22.2.9. `cMask: Array<string> | null`

The new collision mask of the segment.

#### 4.22.2.10. `cGroup: Array<string> | null`

The new collision group of the segment.

### 4.23. <u>`updateGoal(idx: int, data: object)`</u>

Updates the `idx`th goal's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.23.1. `idx: int`

Index of the goal that is desired to be updated.

#### 4.23.2. `data: object`

An object with the following structure:

```ts
data = {
  p0: [x: number, y: number] | null,
  p1: [x: number, y: number] | null,
  team: "red" | "blue" | null
}
```

#### 4.23.2.1. `p0: [x: number, y: number] | null`

The new first point of the goal.

#### 4.23.2.2. `p1: [x: number, y: number] | null`

The new second point of the goal.

#### 4.23.2.3. `team: "red" | "blue" | null`

The new team of the goal.

### 4.24. <u>`updatePlane(idx: int, data: object)`</u>

Updates the `idx`th plane's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.24.1. `idx: int`

Index of the plane that is desired to be updated.

#### 4.24.2. `data: object`

An object with the following structure:

```ts
data = {
  normal: [x: number, y: number] | null,
  dist: number | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.24.2.1. `normal: [x: number, y: number] | null`

The new normal of the plane. This value is normalized automatically.

#### 4.24.2.2. `dist: number | null`

The new distance of the plane to the origin. (0, 0)

#### 4.24.2.3. `bCoef: number | null`

The new bouncing coefficient of the plane.

#### 4.24.2.4. `cMask: Array<string> | null`

The new collision mask of the plane.

#### 4.24.2.5. `cGroup: Array<string> | null`

The new collision group of the plane.

### 4.25. <u>`updateDisc(idx: int, data: object)`</u>

Updates the `idx`th disc's only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.25.1. `idx: int`

Index of the disc that is desired to be updated.

#### 4.25.2. `data: object`

An object with the following structure:

```ts
data = {
  pos: [x: number, y: number] | null,
  speed: [x: number, y: number] | null,
  gravity: [x: number, y: number] | null,
  radius: number | null,
  invMass: number | null,
  damping: number | null,
  color: "transparent" | string | [r: int, g: int, b: int] | null,,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.25.2.1. `pos: [x: number, y: number] | null`

The new position of the disc.

#### 4.25.2.2. `speed: [x: number, y: number] | null`

The new speed of the disc.

#### 4.25.2.3. `gravity: [x: number, y: number] | null`

The new gravity (acceleration) of the disc.

#### 4.25.2.4. `radius: number | null`

The new radius of the disc.

#### 4.25.2.5. `invMass: number | null`

The new inverse mass of the disc.

#### 4.25.2.6. `damping: number | null`

The new damping of the disc.

#### 4.25.2.7. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The new color of the disc.

#### 4.25.2.8. `bCoef: number | null`

The new bouncing coefficient of the disc.

#### 4.25.2.9. `cMask: Array<string> | null`

The new collision mask of the disc.

#### 4.25.2.10. `cGroup: Array<string> | null`

The new collision group of the disc.

### 4.26. <u>`updateDiscObj(discObj: Disc, data: object)`</u>

Updates the given disc object(`discObj`)'s only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.26.1. `idx: int`

Index of the disc that is desired to be updated.

#### 4.26.2. `data: object`

An object with the following structure:

```ts
data = {
  pos: [x: number, y: number] | null,
  speed: [x: number, y: number] | null,
  gravity: [x: number, y: number] | null,
  radius: number | null,
  invMass: number | null,
  damping: number | null,
  color: "transparent" | string | [r: int, g: int, b: int] | null,,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.26.2.1. `pos: [x: number, y: number] | null`

The new position of the disc.

#### 4.26.2.2. `speed: [x: number, y: number] | null`

The new speed of the disc.

#### 4.26.2.3. `gravity: [x: number, y: number] | null`

The new gravity (acceleration) of the disc.

#### 4.26.2.4. `radius: number | null`

The new radius of the disc.

#### 4.26.2.5. `invMass: number | null`

The new inverse mass of the disc.

#### 4.26.2.6. `damping: number | null`

The new damping of the disc.

#### 4.26.2.7. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The new color of the disc.

#### 4.26.2.8. `bCoef: number | null`

The new bouncing coefficient of the disc.

#### 4.26.2.9. `cMask: Array<string> | null`

The new collision mask of the disc.

#### 4.26.2.10. `cGroup: Array<string> | null`

The new collision group of the disc.

### 4.27. <u>`updateJoint(idx: int, data: object)`</u>

<u>**Return value:**</u> void

<u>**Parameters:**</u>

Updates the `idx`th joint's only the given values.

#### 4.27.1. `idx: int`

Index of the joint that is desired to be updated.

#### 4.27.2. `data: object`

An object with the following structure:

```ts
data = {
  d0: int,
  d1: int,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  strength: "rigid" | number | null,
  length: number | [min: number, max: number] | null
}
```

#### 4.27.2.1. `d0: int | null`

The new first disc index of the joint.

#### 4.27.2.2. `d1: int | null`

The new second disc index of the joint.

#### 4.27.2.3. `color: "transparent" | string | [r: int, g: int, b: int] | null`

The new color of the joint.

#### 4.27.2.4. `strength: "rigid" | number | null`

The new strength of the joint.

#### 4.27.2.5. `length: number | [min: number, max: number] | null`

The new length of the joint.

### 4.28. <u>`updateSpawnPoint(idx: int, team: "red" | "blue", data: object)`</u>

Updates the `idx`th spawn point in team(`team`) using only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.28.1. `idx: int`

Index of the spawn point that is desired to be updated.

#### 4.28.2. `team: "red" | "blue"`

Current team of the spawn point that is desired to be updated.

#### 4.28.3. `data: object`

An object with the following structure:

```ts
data = {
  x: number | null,
  y: number | null,
  team: "red" | "blue" | null
}
```

#### 4.28.3.1. `x: number | null`

The new x coordinate of the spawn point.

#### 4.28.3.2. `y: number | null`

The new y coordinate of the spawn point.

#### 4.28.3.3. `team: "red" | "blue" | null`

The new team of the spawn point.

### 4.29. <u>`updatePlayer(playerId: int, data: object)`</u>

Updates the player(`playerId`)'s only the given values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.29.1. `playerId: int`

Id of the player that is desired to be updated.

#### 4.29.2. `data: object`

An object with the following structure:

```ts
data = {
  name: string | null,
  avatar: string | null,
  flag: string | null,
  team: "spec" | "red" | "blue" | null,
  pos: [x: number, y: number] | null,
  speed: [x: number, y: number] | null,
  gravity: [x: number, y: number] | null,
  radius: number | null,
  invMass: number | null,
  damping: number | null,
  bCoef: number | null,
  cMask: Array<string> | null,
  cGroup: Array<string> | null
}
```

#### 4.29.2.1. `name: string | null`

The new name of the player.

#### 4.29.2.2. `avatar: string | null`

The new avatar of the player.

#### 4.29.2.3. `flag: string | null`

The new flag of the player.

#### 4.29.2.4. `team: "spec" | "red" | "blue" | null`

The new team of the player.

#### 4.29.2.5. `pos: [x: number, y: number] | null`

The new position of the player.

#### 4.29.2.6. `speed: [x: number, y: number] | null`

The new speed of the player.

#### 4.29.2.7. `gravity: [x: number, y: number] | null`

The new gravity (acceleration) of the player.

#### 4.29.2.8. `radius: number | null`

The new radius of the player.

#### 4.29.2.9. `invMass: number | null`

The new inverse mass of the player.

#### 4.29.2.10. `damping: number | null`

The new damping of the player.

#### 4.29.2.11. `bCoef: number | null`

The new bouncing coefficient of the player.

#### 4.29.2.12. `cMask: Array<string> | null`

The new collision mask of the player.

#### 4.29.2.13. `cGroup: Array<string> | null`

The new collision group of the player.

### 4.30. <u>`removeVertex(idx: int)`</u>

Removes a vertex from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.30.1. `idx: int`

Index of the vertex to remove.

### 4.31. <u>`removeSegment(idx: int)`</u>

Removes a segment from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.31.1. `idx: int`

Index of the segment to remove.

### 4.32. <u>`removeGoal(idx: int)`</u>

Removes a goal from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.32.1. `idx: int`

Index of the goal to remove.

### 4.33. <u>`removePlane(idx: int)`</u>

Removes a plane from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.33.1. `idx: int`

Index of the plane to remove.

### 4.34. <u>`removeDisc(idx: int)`</u>

Removes a disc from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.34.1. `idx: int`

Index of the disc to remove.

### 4.35. <u>`removeJoint(idx: int)`</u>

Removes a joint from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.35.1. `idx: int`

Index of the joint to remove.

### 4.36. <u>`removeSpawnPoint(idx: int, team: string)`</u>

Removes a spawn point from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.36.1. `idx: int`

Index of the spawn point to remove.

#### 4.36.2. `team: "red" | "blue"`
 
The team that the spawn point belongs to.

### 4.37. <u>`removePlayer(playerId: int)`</u>

Removes a player from the current room.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.37.1. `playerId: int`

Id of the player to remove.

### 4.38. <u>`updateStadiumPlayerPhysics(data: object)`</u>

Updates the current stadium's only the given player physics values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.38.1. `data: object`

An object with the following structure:

```ts
data = {
  radius: number | null,
  gravity: [x: number, y: number] | null,
  invMass: number | null,
  bCoef: number | null,
  cGroup: Array<string> | null,
  damping: number | null,
  kickingDamping: number | null,
  acceleration: number | null,
  kickingAcceleration: number | null,
  kickStrength: number | null,
  kickback: number | null
}
```

#### 4.38.1.1. `radius: number | null`

The new radius value of the player physics of the current stadium.

#### 4.38.1.2. `gravity: [x: number, y: number] | null`

The new gravity (acceleration) value of the player physics of the current stadium.

#### 4.38.1.3. `invMass: number | null`

The new inverse mass value of the player physics of the current stadium.

#### 4.38.1.4. `bCoef: number | null`

The new bouncing coefficient value of the player physics of the current stadium.

#### 4.38.1.5. `cGroup: Array<string> | null`

The new collision group value of the player physics of the current stadium.

#### 4.38.1.6. `damping: number | null`

The new damping value of the player physics of the current stadium.

#### 4.38.1.7. `kickingDamping: number | null`

The new kicking damping value of the player physics of the current stadium.

#### 4.38.1.8. `acceleration: number | null`

The new acceleration value of the player physics of the current stadium.

#### 4.38.1.9. `kickingAcceleration: number | null`

The new kickingAcceleration value of the player physics of the current stadium.

#### 4.38.1.10. `kickStrength: number | null`

The new kick strength value of the player physics of the current stadium.

#### 4.38.1.11. `kickback: number | null`

The new kick back value of the player physics of the current stadium.

### 4.39. <u>`updateStadiumBg(data: object)`</u>

Updates the current stadium's only the given background values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.39.1. `data: object`

An object with the following structure:

```ts
data = {
  type: 0 | 1 | 2 | null,
  width: number | null,
  height: number | null,
  kickOffRadius: number | null,
  cornerRadius: number | null,
  color: "transparent" | string | [r: int, g: int, b: int] | null,
  goalLine: number | null
}
```

#### 4.39.1.1. `type: 0 | 1 | 2 | null`

The new background type of the current stadium. (`0`: "none", `1`: "grass", `2`: "hockey")

#### 4.39.1.2. `width: number | null`

The new background width of the current stadium.

#### 4.39.1.3. `height: number | null`

The new background height of the current stadium.

#### 4.39.1.4. `kickOffRadius: number | null`

The new kick off radius of the current stadium.

#### 4.39.1.5. `cornerRadius: number | null`

The new background corner radius of the current stadium.

#### 4.39.1.6. `color: "transparent" | string | [r: number, g: number, b: number] | null`

The new background color of the current stadium.

#### 4.39.1.7. `goalLine: number | null`

The new goal line distance of the current stadium.

### 4.40. <u>`updateStadiumGeneral(data: object)`</u>

Updates the current stadium's only the given general values.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 4.40.1. `data: object`

An object with the following structure:

```ts
data = {
  name: string | null,
  width: number | null,
  height: number | null,
  maxViewWidth: number | null,
  cameraFollow: 0 | 1 | null,
  spawnDistance: number | null,
  kickOffReset: boolean | null,
  canBeStored: boolean | null
}
```

#### 4.40.1.1. `name: string | null`

The new name of the current stadium.

#### 4.40.1.2. `width: number | null`

The new width of the current stadium.

#### 4.40.1.3. `height: number | null`

The new height of the current stadium.

#### 4.40.1.4. `maxViewWidth: number | null`

The new max view width of the current stadium.

#### 4.40.1.5. `cameraFollow: 0 | 1 | null`

The new camera follow value of the current stadium. (`0`: "", `1`: "player")

#### 4.40.1.6. `spawnDistance: number | null`

The new spawn distance value of the current stadium.

#### 4.40.1.7. `kickOffReset: boolean | null`

The new kick off reset value of the current stadium. `true`: "full", `false`: "partial"

#### 4.40.1.8. `canBeStored: boolean | null`

The new can-be-stored value of the current stadium.

## 5. Fake Event Triggers

These functions are intended to be used in host mode to create/control in-memory bot players that will run much more efficiently than standard networking bot players. They also work for normal player objects, and can be used to create some events belonging to a player that did not originate from that player. Most of these fake events also trigger an `onOperationReceived` call before being sent to clients.

### 5.1. <u>`fakePlayerJoin(id: int, name: string, flag: string, avatar: string, conn: string, auth: string)`</u>

Triggers a fake join room event; which in turn creates a new in-memory player object. If there was a player before with this id, old resources are automatically reassigned to this new player object, and that player will wake up.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.1.1. `id: int`

Id of the player. 0 <= `id` <= 65535

#### 5.1.2. `name: string`

Name of the player. 

#### 5.1.3. `flag: string`

Country code of the player. 

#### 5.1.4. `avatar: string`

Avatar of the player. 

#### 5.1.5. `conn: string`

Connection string of the player. 

#### 5.1.6. `auth: string`

Auth string of the player. 

### 5.2. <u>`fakePlayerLeave(id: int): object`</u>

Triggers a fake leave room event. The player, although seemingly leaving the room, still watches the room, waiting for a new fake player join event. All parameters except `id` may be different in the new `fakePlayerJoin` call, which allows player's `name`, `flag`, `avatar`, `conn` and `auth` to change without the player entirely leaving the room.

Returns the player's properties so that you may pass them to `fakePlayerJoin` at a later time to re-insert that player. 

<u>**Return value:**</u> An object that has the following strucure: `{ id: int, name: string, flag: string, avatar: string, conn: string, auth: string }`.

<u>**Parameters:**</u>

#### 5.2.1. `id: int`
Id of the player leaving. `id`=0 will cause desync on clients. (Because there's a special check for this case in original clients.)

### 5.3. <u>`fakeSendPlayerInput(input: int, byId: int)`</u>

Triggers a fake input(keys) event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.3.1. `input: int`

New input value of the player. 0<=`input`<=31.

#### 5.3.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.4. <u>`fakeSendPlayerChat(msg: string, byId: int)`</u>

Triggers a fake chat event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.4.1. `msg: string`

The chat message.

#### 5.4.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.5. <u>`fakeSetPlayerChatIndicator(value: boolean, byId: int)`</u>

Triggers a fake chat indicator change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.5.1. `value: boolean`

The new chat indicator status of the player.

#### 5.5.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.6. <u>`fakeSetPlayerAvatar(value: string, byId: int)`</u>

Triggers a fake avatar change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.6.1. `value: string`

The new avatar of the player.

#### 5.6.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.7. <u>`fakeSetPlayerAdmin(playerId: int, value: boolean, byId: int)`</u>

Triggers a fake admin status change event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.7.1. `playerId: int`

Id of the player who will have his/her admin rights changed.

#### 5.7.2. `value: boolean`

Whether the player is desired to have admin rights or not.

#### 5.7.3. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.8. <u>`fakeSetPlayerSync(value: boolean, byId: int)`</u>

Triggers a fake player sync status change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.8.1. `value: boolean`

The new synchronization status of the player.

#### 5.8.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.9. <u>`fakeSetStadium(value: Stadium, byId: int)`</u>

Triggers a fake stadium change event that apparently originated from the player whose id is `byId`. The game must be stopped first.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.9.1. `value: Stadium`

The new stadium of the current room.

#### 5.9.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.10. <u>`fakeStartGame(byId: int)`</u>

Triggers a fake game start event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.10.1. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.11. <u>`fakeStopGame(byId: int)`</u>

Triggers a fake game stop event that apparently originated from the player whose id is `byId`. The game must be started first.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.11.1. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.12. <u>`fakeSetGamePaused(value: boolean, byId: int)`</u>

Triggers a fake game pause/resume event that apparently originated from the player whose id is `byId`. The game must be started first.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.12.1. `value: boolean`

`value`=`true`: pause, `false`: resume.

#### 5.12.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.13. <u>`fakeSetScoreLimit(value: int, byId: int)`</u>

Triggers a fake score limit change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.13.1. `value: int`

The new score limit of the current room. The game must be stopped first. 0 means unlimited. 0<=`value`<=99.

#### 5.13.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.14. <u>`fakeSetTimeLimit(value: int, byId: int)`</u>

Triggers a fake time limit change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.14.1. `value: int`

The new time limit of the current room. The game must be stopped first. 0 means unlimited. 0<=`value`<=99.

#### 5.14.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.15. <u>`fakeSetTeamsLock(value: boolean, byId: int)`</u>

Triggers a fake teams lock change event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.15.1. `value: boolean`

The new teams lock value of the current room.

#### 5.15.2. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.16. <u>`fakeAutoTeams(byId: int)`</u>

Triggers a fake auto teams event that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.16.1. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.17. <u>`fakeSetPlayerTeam(playerId: int, teamId: int, byId: int)`</u>

Triggers a fake player team change event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.17.1. `playerId: int`

Id of the player whose team is being changed.

#### 5.17.2. `teamId: int`

Id of the desired team of the player. `0`: specetator, `1`: red, `2`: blue.

#### 5.17.3. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.18. <u>`fakeSetKickRateLimit(min: int, rate: int, burst: int, byId: int)`</u>

Triggers a fake kick rate limit change event that apparently originated from `player(byId)`. 

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.18.1. `min: int`

The new `min` part of kick rate limit. `min`>=0.

#### 5.18.2. `rate: int`

The new `rate` part of kick rate limit. `rate`>=0.

#### 5.18.3. `burst: int`

The new `burst` part of kick rate limit. `burst`>=0.

#### 5.18.4. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.19. <u>`fakeSetTeamColors(teamId: int, angle: int, colors: Array<int>, byId: int)`</u>

Triggers a team color change event for the team whose id is `teamId` that apparently originated from the player whose id is `byId`. 

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.19.1. `teamId: int`

Id of the team whose colors are desired to change.

#### 5.19.2. `angle: int`

The angle of stripes for the inner colors. Should be between `0` and `180`.

#### 5.19.3. `colors: Array<int>`

This array can contain minimum 1, maximum 4 integers; where 0 <= each integer <= 16777215. 
The first element is the text color and the rest are inner stripe colors.

#### 5.19.4. `byId: int`

Id of the player who will look like he/she sent this event.

### 5.20. <u>`fakeKickPlayer(playerId: int, reason: string | null, ban: boolean, byId: int)`</u>

Triggers a fake leave/kick/ban event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

<u>**Return value:**</u> void

<u>**Parameters:**</u>

#### 5.20.1. `playerId: int`

Id of the player who will leave the room. (Or get kicked/banned from the room.)

#### 5.20.2. `reason: string | null`

The reason of kick/ban. If `null`, it is interpreted as he/she leaving by himself/herself, and the `ban` value is ignored in that case.

#### 5.20.3. `ban: boolean`

Whether the player is being banned or not.

#### 5.20.4. `byId: int`

Id of the player who will look like he/she sent this event.
