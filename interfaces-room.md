# Room

The class/object that currently hosts all room operations. Can only be instantiated by either `Room.join` or `Room.create`.

## 1. Static Functions

These functions are used to create/join a room or room-like object.

* <details>
  <summary><u>Room.create(createParams: object, commonParams: CommonNetworkRoomParams): CommonNetworkRoomReturns</u></summary>

  Creates a room with given parameters.

  <u>**Parameters:**</u>

  - `createParams: object`: An object that might have the following keys:
    - `name: string`: Name of the room.
    - `password: string | null`: A password string to protect the room, or `null` for no password.
    - `token: string`: In order to create a room, we have to solve a recaptcha challenge and write the resulting token into this key. The recaptcha token can be originally obtained from `https://www.haxball.com/headlesstoken`. However, this url will be different while using a custom backend server.
    - `noPlayer: boolean`: Determines whether a player object will be created for the room host or not.
    - `geo: GeoLocation`: The geolocation value of the room about to be created. [[(documentation)|structs/geoLocation]]
    - `playerCount: int | null`: If set to an `int`, fixes the current player count to this specific value.
    - `maxPlayerCount: int`: The maximum allowed player count in the room.
    - `unlimitedPlayerCount: boolean`: If set to `true`, bypasses the player count checks, resulting in unlimited maximum player count. However, the default backend will not show the room in the room list if the player count > `30`.
    - `fakePassword: boolean | null`: If set to `true` or `false`, the room will set its password-protected status to your value. Passing `null` disables this behaviour.
    - `showInRoomList: boolean`: Whether to show this room in the room list or not.
    - `onError: Function(error: HBError, playerId: int)`: Called when a exception is thrown by one of the client connections. playerId is the id of the player that caused the exception. The player's connection will be closed just after this callback is executed.
  - `commonParams: CommonNetworkRoomParams`: A custom `CommonNetworkRoomParams` object. [[(documentation)|uncategorized/commonNetworkRoomParams]]

  <u>**Return value:**</u> A custom `CommonNetworkRoomReturns` object. [[(documentation)|uncategorized/commonNetworkRoomReturns]]
</details>

* <details>
  <summary><u>join(joinParams: object, commonParams: CommonNetworkRoomParams): CommonNetworkRoomReturns</u></summary>

  Tries to join a room using the given parameters.

  <u>**Parameters:**</u>
  
  - `joinParams: object`: An object that might have the following keys:
    - `id: string`: The id of the room to join. For example, if the room link is `https://www.haxball.com/play?c=31IBNI3w4F0`, the id of this room is `31IBNI3w4F0`.
    - `password: string | null`: A password value to join the room if the room is password-protected.
    - `token: string | null`: If the room is recaptcha-protected, you have to use a client token. Currently there is not any other clean way of generating this token for Haxball's original backend except using the NW.js token generator project, so you might want to look at it.
    - `authObj: Auth`: An auth object that has to be initialized by `Utils.generateAuth()` or `Utils.authFromKey()` before being used here.
  - `commonParams: object`: A custom `CommonNetworkRoomParams` object. [[(documentation)|uncategorized/commonNetworkRoomParams]]

  <u>**Return value:**</u> A custom `CommonNetworkRoomReturns` object. [[(documentation)|uncategorized/commonNetworkRoomReturns]]
</details>

* <details>
  <summary><u>sandbox(callbacks: object, options: object): SandboxRoom</u></summary>

  Creates a sandbox room object.

  <u>**Parameters:**</u>
  
  - `callbacks: object`: An object that may have all callbacks defined in sections `2`, `4.1`, `5` and `7` of our event callbacks [[documentation|uncategorized/commonEventCallbacks]]. In addition, it is possible to use a render callback that has the same signature as defined in section `3` of our `Renderer` [[documentation|classes/renderer]]. In addition, it is also possible to use the sandbox-specific `filterEvents(event:HaxballEvent):boolean` callback that can block the events completely that will return `false` from it.
  - `options: object`: An object that might have the following keys:
    - `controlledPlayerId: int | null`: Id of the player to be controlled.
    - `delayedInit: boolean`: Whether to delay the initialization of the sandbox. (You have to manually initialize it later using its `initialize()` function.)
    - `requestAnimationFrame: ((callback: function, ...args: any[])=>number) | null`: Override function for `requestAnimationFrame`. Omit to use library's default `requestAnimationFrame`.
    - `cancelAnimationFrame: ((handle: number)=>void) | null`: Override function for `cancelAnimationFrame`. Omit to use library's default `cancelAnimationFrame`.

  <u>**Return value:**</u> An instance of the SandboxRoom structure [[(documentation)|uncategorized/sandboxRoom]].
</details>

* <details>
  <summary><u>streamWatcher(initialStreamData: Uint8Array, callbacks: object, options: object): StreamWatcherRoom</u></summary>

  Creates a stream watcher room object.

  <u>**Parameters:**</u>
  
  - `initialStreamData: Uint8Array`: The initial `Uint8Array` data that is received just after connecting to a streaming room.
  - `callbacks: object`: An object that may have all callbacks defined in sections `2`, `4.1`, `5` and `7` of our event callbacks [[documentation|uncategorized/commonEventCallbacks]]. In addition, it is possible to use a render callback that has the same signature as defined in section `3` of our `Renderer` [[documentation|classes/renderer]].
  - `options: object`: An object that might have the following keys:
    - `requestAnimationFrame: ((callback: function, ...args: any[])=>number) | null`: Override function for `requestAnimationFrame`. Omit to use library's default `requestAnimationFrame`.
    - `cancelAnimationFrame: ((handle: number)=>void) | null`: Override function for `cancelAnimationFrame`. Omit to use library's default `cancelAnimationFrame`.

  <u>**Return value:**</u> An instance of the StreamWatcherRoom structure [[(documentation)|uncategorized/streamWatcherRoom]].
</details>

## 2. Properties

- `isHost: boolean`: `true` for a host room, `false` for a client room.
- `currentPlayerId: int`: Current player's id.
- `currentPlayer: Player`: The current Player object.
- `state: RoomState`: The object that holds the whole room state.
- `stateExt: RoomState | null`: The object that holds the whole extrapolated room state. Returns null if no extrapolated data is available yet.
- `gameState: GameState | null`: The object that holds the game state information. Returns null if game is not active.
- `gameStateExt: GameState | null`: The object that holds the extrapolated game state information. Returns null if game is not active or no extrapolated data is available yet.
- `sdp: string`: Session description value of the room's WebRTC connection. (only for client rooms)
- `config: RoomConfig`: The current roomConfig object.
- `renderer: Renderer | null`: The current renderer object. Might be null.
- `plugins: Plugin[]`: Array of all available plugins. This is used internally to restore the order of plugins while a plugin is being activated/deactivated.
- `activePlugins: Plugin[]`: Array of currently active plugins. This is used internally for callbacks.
- `pluginsMap: object`: All available plugins mapped as `pluginsMap[plugin.name] = plugin`, for meaningful communication between addons inside our custom addon codes.
- `libraries: Library[]`: Array of all available libraries.
- `librariesMap: object`: All available libraries mapped as `librariesMap[library.name] = library`, for meaningful communication between addons inside our custom addon codes.
- `name: string`: The name of the room. read-only.
- `link: string`: The url of the room. read-only.
- `timeLimit: int`: The game's current time limit. read-only.
- `scoreLimit: int`: The game's current score limit. read-only.
- `stadium: Stadium`: The stadium object of the room. read-only.
- `players: Player[]`: The list of players in the room. read-only.
- `redScore: int | null`: Red team's current score. `null` if game is not active. read-only.
- `blueScore: int | null`: Blue team's current score. `null` if game is not active. read-only.
- `timeElapsed: int | null`: Elapsed time in current game. `null` if game is not active. read-only.
- `currentFrameNo: int`: The current frame number of the room. read-only.
- `banList: BanEntry[]`: the current list of banned players. read-only. host-only.
- `password`: The current password of the room. read-only. host-only.
- `geo`: The current geolocation of the room. read-only. host-only.
- `maxPlayerCount`: The current maximum number of players of the room. read-only. host-only.
- `fakePassword`: The current fake password value of the room. read-only. host-only.
- `fixedPlayerCount`: The current fixed player count value of the room. read-only. host-only.
- `showInRoomList`: Whether the room is currently being shown in the room list of the backend server or not. read-only. host-only.
- `unlimitedPlayerCount`: Whether the room's player count checking is disabled or not. read-only. host-only.
- `token`: The current recaptcha token of the room. if changed, it will also refresh the room link. host-only.
- `requireRecaptcha`: Whether the room requires recaptcha to join or not. host-only.
- `debugDesync`: For a host room, can be `true`. For a client room, can be a callback function with parameters `hostRoomState` and `clientRoomState`. (Look at https://github.com/wxyz-abcd/node-haxball/tree/main/examples/other/compareStates.js for the default implementation of desync checking.) This callback is called whenever a desync occurs if the host room's `debugDesync` value is also `true`. Defaults to `null`.

## 3. Functions

* <details>
  <summary><u>leave(): void</u></summary>

  Leaves the current room. Also releases the resources used by this object.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setProperties(properties: object): void</u></summary>

  Sets the room's `properties`.  Only room host can use this function.

  <u>**Parameters:**</u>
  
  - `properties: object`: An object that might have the following keys: (You might omit any key if you don't want to change its value.)
    - `name: string | null`: The desired name of the current room.
    - `password: string | null`: The desired password of the current room, or `null` to clear the password.
    - `geo: GeoLocation | null`: The desired geolocation of the current room. [[(documentation)|structs/geoLocation]]
    - `playerCount: int | null`: An integer value to fix the player count of the current room to that number, or `null` to return to normal behaviour. Original Haxball backend has the current restriction about this value: `0` <= `playerCount` <= `30`. If the room does not satisfy this, it is not shown in the room list.
    - `maxPlayerCount: int | null`: The maximum player count value of the current room. Original Haxball backend has the current restriction about this value: `0` <= `maxPlayerCount` <= `30`. If the room does not satisfy this, it is not shown in the room list.
    - `fakePassword: boolean | null`: If set to `true` or `false`, the room will set its password-protected status to your value. Passing `null` disables this behaviour.
    - `unlimitedPlayerCount: boolean`: If set to `true`, bypasses the player count checks, resulting in unlimited maximum player count. However, the default backend will not show the room in the room list if the player count > `30`.
    - `showInRoomList: boolean`: Whether to show this room in the room list or not.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setKickRateLimit(min: int, rate: int, burst: int): void</u></summary>

  Sets the kick rate limit of the current room. admins-only.

  <u>**Parameters:**</u>

  - `min: int`: The desired `min` value of kick rate limit. `0` <= `min` <= `255`.
  - `rate: int`: The desired `rate` value of kick rate limit. `0` <= `rate` <= `255`.
  - `burst: int`: The desired `burst` value of kick rate limit. `0` <= `burst` <= `100`.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setHandicap(handicap: int): void</u></summary>

  Sets the current player's `handicap` value.

  <u>**Parameters:**</u>

  - `handicap: int`: The desired handicap value in msecs. Default limits: `0` <= `handicap` <= `300`.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>extrapolate(milliseconds: int = 0, ignoreMultipleCalls: boolean = false): RoomState</u></summary>

  Extrapolates the whole room state for `milliseconds` milliseconds, and stores all results in each extrapolated objects' `ext` key.
  The value `ignoreMultipleCalls` should only be `true` inside renderers, otherwise unexpected behaviors will occur.

  <u>**Parameters:**</u>

  - `milliseconds: int = 0`: The extrapolation time in milliseconds. Default limits: `-200` <= `milliseconds` <= `200`.
  - `ignoreMultipleCalls: boolean = false`: Whether to block multiple calls of this function in the same game tick. Might only be `true` if the function was called from inside a `window.requestAnimationFrame` callback.

  <u>**Return value:**</u> The extrapolated room state.
</details>

* <details>
  <summary><u>addPlayerBan(playerId: uint16): BanEntryId | null</u></summary>

  Bans a player from joining the room. host-only.

  <u>**Parameters:**</u>

  - `playerId: uint16`:  Id of the player to ban.

  <u>**Return value:**</u> Id of the new ban entry if successful, otherwise null.
</details>

* <details>
  <summary><u>addIpBan(...ips: (string | IPv4Range | IPv6Range)[]): (BanEntryId | null)[]</u></summary>

  Bans all given ip(range)(s) from joining the room. host-only.

  <u>**Parameters:**</u>

  - `ips: (string | IPv4Range | IPv6Range)[]`: The ip(range)(s) to ban.

  <u>**Return value:**</u> An array that contains; for each ip (range) parameter in the given order, the id of the new ban entry if successful, otherwise null.
</details>

* <details>
  <summary><u>addAuthBan(...auths: string[]): (BanEntryId | null)[]</u></summary>

  Bans all given auth(s) from joining the room. host-only.

  <u>**Parameters:**</u>

  - `auths: string[]`: The auth(s) to ban.

  <u>**Return value:**</u> An array that contains; for each auth parameter in the given order, the id of the new ban entry if successful, otherwise null.
</details>

* <details>
  <summary><u>removeBan(id: BanEntryId): boolean</u></summary>

  Removes the ban entry with the given id. host-only.

  <u>**Parameters:**</u>

  - `id: BanEntryId`: Id of the ban entry to remove.

  <u>**Return value:**</u> True if the ban entry was removed, otherwise false.
</details>

* <details>
  <summary><u>clearBans(): void</u></summary>

  Clears all bans. host-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>clearBan(id: int): void</u></summary>

  Clears the ban of a player. host-only.

  <u>**Parameters:**</u>
  
  - `id: int`: Id of the player whose ban will be cleared.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>executeEvent(event: HaxballEvent, byId: int): void</u></summary>

  Executes any event inside this room. host-only.

  <u>**Parameters:**</u>

  - `event: HaxballEvent`: The event to be executed.
  - `byId: int`: Id of the player of whom this event will be executed by.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>executeEventWithTarget(event: HaxballEvent, targetId: int): void</u></summary>

  Sends any event to the target player. If `targetId` is `null`; works the same as `executeEvent`. host-only.
  CAUTION: It will probably cause "intentional" desync for most events.

  <u>**Parameters:**</u>

  - `event: HaxballEvent`: The event to be sent.
  - `targetId: int`: Id of the player to whom this event will be sent to.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>clearEvents(): void</u></summary>

  Clears the event queue. Can be useful when the game engine is stuck.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setAvatar(avatar: string): void</u></summary>

  Sets the current player's client `avatar` value.

  <u>**Parameters:**</u>

  - `avatar: string`: The desired avatar value. `avatar.length` must be <= `2`.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setPlayerAvatar(id: int, value: string, headless: boolean): void</u></summary>

  Sets the avatar to `value` for the player whose id is `id`. host-only.

  <u>**Parameters:**</u>

  - `id: int`: Id of the player whose avatar is being changed.
  - `value: string`: The desired avatar value. `avatar.length` must be <= `2`.
  - `headless: boolean`: If `true`, sets the headless avatar. Otherwise, sets the client avatar.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setChatIndicatorActive(active: boolean): void</u></summary>

  Sets the current player's chat indicator status.

  <u>**Parameters:**</u>

  - `active: boolean`: `true` activates the chat indicator, `false` deactivates it.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setTeamColors(teamId: int, angle: int, ...colors: string): void</u></summary>

  Sets the team colors for the team whose id is `teamId`. admins-only.

  <u>**Parameters:**</u>

  - `teamId: int`: Id of the team whose colors are desired to be changed. Can either be `1`(red) or `2`(blue).
  - `angle: int`: The desired angle of stripes. Should be between `-180` and `180`.
  - `...colors: string`: Minimum 2, maximum 4 numeric (0 <= `integer` <= 16777215) color parameters. First parameter is the text color, and the others are stripe colors.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setUnlimitedPlayerCount(on: boolean): void</u></summary>

  When a player joins the room, the engine is first checking whether the current player count>=room's maximum player count value. This function enables or disables this check. host-only.

  <u>**Parameters:**</u>

  - `on: boolean`: Whether the unlimited player count feature is desired to be active or not.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setFakePassword(fakePwd: boolean | null): void</u></summary>

  Fakes Haxball's backend by directly modifying the password-protectedness of the room. host-only.

  <u>**Parameters:**</u>

  - `fakePwd: boolean | null`: If `fakePwd` is `true` or `false`, the room will set its password-protected status to the passed `fakePwd` value regardless of the room's actual `password` value. Passing `null` returns to default behaviour. host-only.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>sendChat(msg: string, targetId: int | null): void</u></summary>

  Sends a chat message.

  <u>**Parameters:**</u>

  - `msg: string`: The message that is desired to be sent. `msg.length` must be <= `140`.
  - `targetId: int | null`: If `null`, the message is sent to everyone; otherwise, only the player whose id is `targetId` will receive this chat message. host-only.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>sendAnnouncement(msg: string, targetId: int | null=null, color: int=-1, style: string="normal", sound: int=1): void</u></summary>

  Sends an announcement message. host-only.

  <u>**Parameters:**</u>

  - `msg: string`: The announcement message that is desired to be sent. `msg.length` must be <= `1000`.
  - `targetId: int | null`: If `null`, the message is sent to everyone; otherwise, only the player whose id is `targetId` will receive this announcement.
  - `color: int`: The desired color of the announcement. Range: `-1` <= `color` < `16777216`.
    - The color value can be converted into a rgba string via API's `Utils.numberToColor` function.
    - The special value `-1` means transparent.
  - `style: string`: The desired font style of the announcement. Must be one of the following:
    - `normal`: use document's default font style.
    - `bold`: fontWeight = "bold".
    - `italic`: fontStyle = "italic".
    - `small`: fontSize = "12px".
    - `small-bold`: fontWeight = "bold", fontSize = "12px".
    - `small-italic`: fontWeight = "italic", fontSize = "12px".
  - `sound: int`: The desired sound of the announcement. Must be one of the following:
    - `0`: no sound.
    - `1`: chat sound.
    - `2`: highlight sound.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setDiscProperties(discId: int, properties: object): void</u></summary>

  Sets the properties of a disc. host-only.

  <u>**Parameters:**</u>

  - `discId: int`: Id of the disc whose properties are desired to be set.
  - `properties: object`: The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:
    - `x: number | null`: The desired x coordinate of the disc.
    - `y: number | null`: The desired y coordinate of the disc.
    - `xspeed: number | null`: Desired x component of the speed of the disc.
    - `yspeed: number | null`: Desired y component of the speed of the disc.
    - `xgravity: number | null`: Desired x component of the gravity of the disc.
    - `ygravity: number | null`: Desired y component of the gravity of the disc.
    - `radius: number | null`: The desired radius of the disc.
    - `bCoeff: number | null`: The desired bouncing coefficient of the disc.
    - `invMass: number | null`: The desired inverse mass of the disc.
    - `damping: number | null`: The desired damping of the disc.
    - `color: int | null`: The desired color of the disc.
    - `cMask: int | null`: The desired collision mask of the disc.
    - `cGroup: int | null`: The desired collision group of the disc.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setPlayerDiscProperties(playerId: int, properties: object): void</u></summary>

  Sets the desired disc properties of any player. host-only.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player whose disc properties are desired to be changed.
  - `properties: object`: The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:
    - `x: number | null`: The desired x coordinate of the disc.
    - `y: number | null`: The desired y coordinate of the disc.
    - `xspeed: number | null`: Desired x component of the speed of the disc.
    - `yspeed: number | null`: Desired y component of the speed of the disc.
    - `xgravity: number | null`: Desired x component of the gravity of the disc.
    - `ygravity: number | null`: Desired y component of the gravity of the disc.
    - `radius: number | null`: The desired radius of the disc.
    - `bCoeff: number | null`: The desired bouncing coefficient of the disc.
    - `invMass: number | null`: The desired inverse mass of the disc.
    - `damping: number | null`: The desired damping of the disc.
    - `color: int | null`: The desired color of the disc.
    - `cMask: int | null`: The desired collision mask of the disc.
    - `cGroup: int | null`: The desired collision group of the disc.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>reorderPlayers(playerIdList: int[], moveToTop: boolean): void</u></summary>

  Removes all of the players whose ids exist in the array `playerIdList`, and adds them back in the given order to the top or bottom of the player list depending on the `moveToTop` value. host-only.

  <u>**Parameters:**</u>

  - `playerIdList: int[]`: The ids of players that are desired to be removed from the room's players list, reordered to match the order in idList and added back to the room's players list.
  - `moveToTop: boolean`: Whether to add the players to the top or bottom of the room's players list.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>sendCustomEvent(type: uint32, data: object, targetId: uint16 | null): void</u></summary>

  Creates a `CustomEvent` event message with given `type` and `data` properties and sends it. The values `type` and `data` completely depend on your custom event's order and logic. Note that the message can only be received by the users of this modified client.

  <u>**Parameters:**</u>

  - `type: uint32`: The type of the custom event.
  - `data: object`: Any custom data for this specific event. This is converted to a string via `JSON.stringify` while being serialized.
  - `targetId: uint16 | null`: (host-only) If given, sends this event only to the player with this id if the player is using this modified client.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>sendBinaryCustomEvent(type: uint32, data: Uint8Array, targetId: uint16 | null): void</u></summary>

  Creates a `BinaryCustomEvent` event message with given `type` and `data` properties and sends it. The values `type` and `data` completely depend on your custom event's order and logic. Note that the message can only be received by the users of this modified client.

  <u>**Parameters:**</u>

  - `type: uint32`: The type of the binary custom event.
  - `data: Uint8Array`: Any custom binary data for this specific event.
  - `targetId: uint16 | null`: (host-only) If given, sends this event only to the player with this id if the player is using this modified client.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setPlayerIdentity(id: uint16, data: object, targetId: uint16 | null): void</u></summary>

  Creates an `IdentityEvent` event message with given player `id` and `data` properties and sends it. This event sets `playerObject.identity` value to the given `data` object for all clients. Note that the message can only be received by the users of this modified client.

  <u>**Parameters:**</u>

  - `type: uint32`: The type of the binary custom event.
  - `data: Uint8Array`: Any custom binary data for this specific event.
  - `targetId: uint16 | null`: (host-only) If given, sends this event only to the player with this id if the player is using this modified client.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>getKeyState(): int</u></summary>

  Returns the current player's key state value.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> An integer between `0` and `31` inclusive.
</details>

* <details>
  <summary><u>setKeyState(state: int, instant: boolean = true): void</u></summary>

  Sets the current player's key state value.

  <u>**Parameters:**</u>

  - `state: int`: The desired key state value. `0` <= `state` <= `31`.
  - `instant: boolean`: If `true`, sends the event immediately. This is introduced later to reduce input lag.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>startGame(): void</u></summary>

  Starts the game. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>stopGame(): void</u></summary>

  Stops the game. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>pauseGame(): void</u></summary>

  Pauses or resumes the game. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>isGamePaused(): boolean</u></summary>

  Returns `true` if game is paused.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> boolean
</details>

* <details>
  <summary><u>autoTeams(): void</u></summary>

  Removes the last two players from spectators and adds them to consecutive teams. The first is always added to red, the second is always blue. If there is only one player, it is added to a random team. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>lockTeams(): void</u></summary>

  Locks or unlocks the ability for non-admin players to change teams while the game is not active. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>resetTeams(): void</u></summary>

  Moves every player to the spectators team. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>randTeams(): void</u></summary>

  Removes the last two players from the spectators team and adds them to consecutive teams. The first is added to a random team, the second is added to the rival of the first team, etc. If there is only one player, it is added to a random team. admin-only.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>resetTeam(teamId: int): void</u></summary>

  Moves every player in a team to the spectators team. admin-only.

  <u>**Parameters:**</u>

  - `teamId: int`: Id of the team whose whose players will be moved to the spectators team.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setSync(value: boolean): void</u></summary>

  Sets the synchronization status of the current player.

  <u>**Parameters:**</u>

  - `value: boolean`: The desired synchronization status.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setCurrentStadium(stadium: Stadium): void</u></summary>

  Sets the current stadium to `stadium`. The game must be stopped first. admin-only.

  <u>**Parameters:**</u>

  - `stadium: Stadium`: The desired stadium to be set as the room's current stadium.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setTimeLimit(value: int): void</u></summary>

  Sets the time limit of the room. The game must be stopped first. admin-only.

  <u>**Parameters:**</u>

  - `value: int`: The desired time limit. 0 <= `value` <= 99. `0` means unlimited.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setScoreLimit(value: int): void</u></summary>

  Sets the score limit of the room. The game must be stopped first. admin-only.

  <u>**Parameters:**</u>

  - `value: int`: The desired score limit. 0 <= `value` <= 99. `0` means unlimited.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>changeTeam(teamId: int): void</u></summary>

  Moves the current player to the team whose id is `teamId`. 
  This operation is blocked by default if the current player is not admin and (the game is active or teams are locked).

  <u>**Parameters:**</u>

  - `teamId: int`: Id of the team that is desired to join.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setPlayerTeam(playerId: int, teamId: int): void</u></summary>

  Moves a player to a different team. admin-only.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player to be moved to a different team.
  - `teamId: int`: Id of the team to move the player to.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setPlayerAdmin(playerId: int, isAdmin: boolean): void</u></summary>

  Give/take away admin rights to/from a player. admin-only.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player who will have his/her admin rights changed.
  - `isAdmin: boolean`: Whether the player is desired to have admin rights or not.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>kickPlayer(playerId: int, reason: string | null, isBanning: boolean): void</u></summary>

  Kicks or bans a player.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player who is being kicked/banned.
  - `reason: string`: The kick/ban reason. If `null`, it is interpreted as he/she leaving by himself/herself, and the `ban` value is ignored in that case.
  - `isBanning: boolean`: If `true`, the player is being banned; otherwise, the player is being kicked.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>getPlayer(id: int): Player</u></summary>

  Returns the Player object for the player whose id is `id`.

  <u>**Parameters:**</u>

  - `id: int`: Id of the player.

  <u>**Return value:**</u> A Player object.
</details>

* <details>
  <summary><u>getBall(extrapolated: boolean = false): Disc</u></summary>

  Returns the ball disc.

  <u>**Parameters:**</u>

  - `extrapolated: boolean = false`:
    - `true`: return the latest extrapolated version.
    - `false`: return the original version.

  <u>**Return value:**</u> A Disc object.
</details>

* <details>
  <summary><u>getDiscs(extrapolated: boolean = false): Disc[]</u></summary>

  Returns the disc array of the current room.

  <u>**Parameters:**</u>

  - `extrapolated: boolean = false`:
    - `true`: return the latest extrapolated version.
    - `false`: return the original version.

  <u>**Return value:**</u> An array that consists of Disc objects.
</details>

* <details>
  <summary><u>getDisc(discId: int, extrapolated: boolean = false): Disc</u></summary>

  Returns the disc whose id is `discId`.

  <u>**Parameters:**</u>

  - `discId: int`: Id of the disc to be returned.
  - `extrapolated: boolean = false`:
    - `true`: return the latest extrapolated version.
    - `false`: return the original version.

  <u>**Return value:**</u> A Disc object.
</details>

* <details>
  <summary><u>getPlayerDisc(playerId: int, extrapolated: boolean = false): Disc</u></summary>

  Returns the disc that belongs to the player whose id is `playerId`.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player whose disc is to be returned.
  - `extrapolated: boolean = false`:
    - `true`: return the latest extrapolated version.
    - `false`: return the original version.

  <u>**Return value:**</u> A Disc object.
</details>

* <details>
  <summary><u>getPlayerDisc_exp(playerId: int): Disc</u></summary>

  Returns the disc that belongs to the player whose id is `playerId`. Faster than `getPlayerDisc`, but experimental. Use at your own risk.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player whose disc is to be returned.

  <u>**Return value:**</u> A Disc object.
</details>

* <details>
  <summary><u>setPluginActive(name: string, active: boolean): void</u></summary>

  Activate or deactivate the plugin whose name is `name`.

  <u>**Parameters:**</u>

  - `name: string`: Name of the plugin that is desired to be activated/deactivated.
  - `active: boolean`: Whether to activate(active = `true`) the plugin or to deactivate(active = `false`) it.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>startRecording(): boolean</u></summary>

  Start recording replay. Recording should be stopped before calling this.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> `true` if succeeded, `false` otherwise.
</details>

* <details>
  <summary><u>stopRecording(): UInt8Array | null</u></summary>

  Stop recording replay. Recording should be started before calling this.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> The recorded `UInt8Array` replay data if succeeded, `null` otherwise.
</details>

* <details>
  <summary><u>startStreaming(params: object): StartStreamingReturnValue | null</u></summary>

  Start streaming the game. Streaming and recording should be stopped before calling this. (Currently, recording and streaming cannot be run simultaneously)

  <u>**Parameters:**</u>

  - `params: object`: An object with the following structure:
    - `immediate: boolean`: Whether immediate streaming is active or not. If immediate mode is not active, streaming will fall back to interval mode. Defaults to `true`.
    - `onClientCount: (count: int32)=>void`: A callback that is called when a new visitor starts watching the stream.
    - `emitData: (data: Uint8Array)=>void`: A callback that is called when data is ready to be streamed. All streaming logic should be done inside this callback.

  <u>**Return value:**</u> If failed, returns `null`. Otherwise, an object with the following structure:
    - `onOpen: ()=>void`: A callback that is called when the streaming is successfully started.
    - `onDataReceived: (data: Uint8Array)=>void`: A callback that is called when data is received from the streaming backend.
    - `interval: ()=>void`: This callback should be called within an interval if the immediate mode is not active.
</details>

* <details>
  <summary><u>stopStreaming(): void</u></summary>

  Stop streaming the game. Streaming should be started before calling this.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>isRecording(): boolean</u></summary>

  Returns whether the replay recorder is active or not.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> `true` if replay recording is active; `false` otherwise.
</details>

* <details>
  <summary><u>setConfig(roomConfig: RoomConfig): void</u></summary>

  Sets the `RoomConfig` object that contains all the main callbacks of this room. The old roomConfig is finalized and the new roomConfig is initialized.

  <u>**Parameters:**</u>

  - `roomConfig: RoomConfig`: The new `RoomConfig` instance to be replaced with the room's current one.
  
  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>mixConfig(roomConfig: RoomConfig): void</u></summary>

  Adds all callbacks in `roomConfig` into the room's current RoomConfig object. If there is a callback with the same name, a new callback is created that calls both of them. (The current callback is called first.)

  <u>**Parameters:**</u>

  - `roomConfig: RoomConfig`: The `RoomConfig` object to be mixed with the current room's RoomConfig object.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addPlugin(pluginObj: Plugin): void</u></summary>

  Adds the `pluginObj` at the end of the plugins list, initializes and activates it if necessary.

  <u>**Parameters:**</u>

  - `pluginObj: Plugin`: The Plugin object to be added.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>movePlugin(pluginIndex: int, newIndex: int): void</u></summary>

  Moves the `Plugin` at the specified `pluginIndex` to the index `newIndex`.

  <u>**Parameters:**</u>

  - `pluginIndex: int`: The index of the plugin that will be moved to a new index.
  - `newIndex: int`: The new index that the plugin is desired to be at.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updatePlugin(pluginIndex: int, newPluginObj: Plugin): void</u></summary>

  Replaces the `Plugin` at the specified `pluginIndex` with the `newPluginObj` plugin. The old plugin is deactivated and finalized and the new plugin is initialized. If the old plugin was active before, the new plugin is also activated. The names of the plugins must be the same.

  <u>**Parameters:**</u>

  - `pluginIndex: int`: The index of the plugin that is about to be replaced with the new Plugin object.
  - `newPluginObj: Plugin`: The new Plugin object that will replace the old one.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removePlugin(pluginObj: Plugin): void</u></summary>

  Removes the `pluginObj` from the plugins list, deactivates and finalizes it if necessary.

  <u>**Parameters:**</u>

  - `pluginObj: Plugin`: The Plugin object to be removed.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setRenderer(renderer: Renderer): void</u></summary>

  Sets the `Renderer` object that will render the game. If exists, the old renderer is finalized and the new renderer is initialized.

  <u>**Parameters:**</u>

  - `renderer: Renderer`: The new Renderer object that will replace the old one.

  <u>**Return value:**</u> void

* <details>
  <summary><u>addLibrary(libraryObj: Library): void</u></summary>

  Adds the `libraryObj` at the end of the libraries list and initializes it.

  <u>**Parameters:**</u>

  - `libraryObj: Library`: The Library object to be added.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>moveLibrary(libraryIndex: int, newIndex: int): void</u></summary>

  Moves the `Library` at the specified `libraryIndex` to the index `newIndex`.

  <u>**Parameters:**</u>

  - `libraryIndex: int`: The index of the library that will be moved to a new index.
  - `newIndex: int`: The new index that the library is desired to be at.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateLibrary(libraryIndex: int, newLibraryObj: Library): void</u></summary>

  Replaces the `Library` at the specified `libraryIndex` with the `newLibraryObj` library. The old library is finalized and the new library is initialized. The names of the libraries must be the same.

  <u>**Parameters:**</u>

  - `libraryIndex: int`: The index of the library that is about to be replaced with the new Library object.
  - `newLibraryObj: Library`: The new Library object that will replace the old one.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeLibrary(libraryObj: Library): void</u></summary>

  Removes the `libraryObj` from the libraries list and finalizes it.

  <u>**Parameters:**</u>

  - `libraryObj: Library`: The Library object to be removed.

  <u>**Return value:**</u> void
</details>

## 4. Sandbox Mode Functions

These functions are not supported by the original Haxball client. You would need to create `CustomEvent`s to use them within a synchronized(network) environment. For now, the game must NOT be stopped for these functions to work.

* <details>
  <summary><u>takeSnapshot(): RoomState</u></summary>

  Returns a snapshot of the current room state. You can load this object directly into sandbox using its `useSnapshot(roomState)` function. Note that the values stored here are the currently active values, not the static and stored ones.

  <u>**Parameters:**</u> None.
  
  <u>**Return value:**</u> The snapshot copy of the current room's state.
</details>

* <details>
  <summary><u>exportStadium(): object</u></summary>

  Returns all current game objects in hbs/json format. Note that the values written here are the currently active values, not the static and stored ones.

  <u>**Parameters:**</u> None.
  
  <u>**Return value:**</u> A json object that represents all objects in the current stadium.
</details>

* <details>
  <summary><u>createVertex(data: object): Vertex</u></summary>

  Creates a vertex object in memory and returns it. 

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `x: number`: The x component of the position of the new vertex.
      - `y: number`: The y component of the position of the new vertex.
      - `bCoef: number | null`: The bouncing coefficient of the new vertex.
      - `cMask: string[] | null`: The collision mask of the new vertex.
      - `cGroup: string[] | null`: The collision group of the new vertex.

  <u>**Return value:**</u> A Vertex object.
</details>

* <details>
  <summary><u>createSegment(data: object): Segment</u></summary>

  Creates a segment object in memory using vertex indices and returns it. The vertices must exist at the given indices in the `vertices` array of the current room.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `v0: int`: Index of the first vertex of the new segment.
      - `v1: int`: Index of the second vertex of the new segment.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: Color of the new segment.
      - `bias: number | null`: Bias of the new segment.
      - `curve: number | null`: Curve of the new segment. (unit: angles)
      - `curveF: number | null`: Curve of the new segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.
      - `vis: boolean | null`: Visibility of the new segment.
      - `bCoef: number | null`: Bouncing coefficient of the new segment.
      - `cMask: string[] | null`: Collision mask of the new segment.
      - `cGroup: string[] | null`: Collision group of the new segment.

  <u>**Return value:**</u> A Segment object.
</details>

* <details>
  <summary><u>createSegmentFromObj(data: object): Segment</u></summary>

  Creates a segment object in memory using vertex objects and returns it. 

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `v0: Vertex`: First vertex of the new segment.
      - `v1: Vertex`: Second vertex of the new segment.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: Color of the new segment.
      - `bias: number | null`: Bias of the new segment.
      - `curve: number | null`: Curve of the new segment. (unit: angles)
      - `curveF: number | null`: Curve of the new segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.
      - `vis: boolean | null`: Visibility of the new segment.
      - `bCoef: number | null`: Bouncing coefficient of the new segment.
      - `cMask: string[] | null`: Collision mask of the new segment.
      - `cGroup: string[] | null`: Collision group of the new segment.

  <u>**Return value:**</u> A Segment object.
</details>

* <details>
  <summary><u>createGoal(data: object): Goal</u></summary>

  Creates a goal object in memory and returns it.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `p0: [x: number, y: number]`: The starting point of the new goal object.
      - `p1: [x: number, y: number]`: The ending point of the new goal object.
      - `team: "red" | "blue"`: The team of the new goal object.

  <u>**Return value:**</u> A Goal object.
</details>

* <details>
  <summary><u>createPlane(data: object): Plane</u></summary>

  Creates a plane object in memory and returns it.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `normal: [x: number, y: number]`: The normal of the new plane. This value is normalized automatically.
      - `dist: number`: The distance of the new plane to the origin(0,0).
      - `bCoef: number | null`: The bouncing coefficient of the new plane.
      - `cMask: string[] | null`: The collision mask of the new plane.
      - `cGroup: string[] | null`: The collision group of the new plane.

  <u>**Return value:**</u> A Plane object.
</details>

* <details>
  <summary><u>createDisc(data: object): Disc</u></summary>

  Creates a disc object in memory and returns it.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `pos: [x: number, y: number]`: The position of the new disc.
      - `speed: [x: number, y: number] | null`: The speed of the new disc.
      - `gravity: [x: number, y: number] | null`: The gravity (acceleration) of the new disc.
      - `radius: number`: The radius of the new disc.
      - `invMass: number | null`: The inverse mass of the new disc.
      - `damping: number | null`: The damping of the new disc.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The color of the new disc.
      - `bCoef: number | null`: The bouncing coefficient of the new disc.
      - `cMask: string[] | null`: The collision mask of the new disc.
      - `cGroup: string[] | null`: The collision group of the new disc.

  <u>**Return value:**</u> A Disc object.
</details>

* <details>
  <summary><u>createJoint(data: object): Joint</u></summary>

  Creates a joint object in memory using disc indices and returns it.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `d0: int`: The first disc index of the new joint.
      - `d1: int`: The second disc index of the new joint.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The color of the new joint.
      - `strength: "rigid" | number | null`: The strengh of the new joint.
      - `length: number | [min: number, max: number] | null`: The length of the new joint.

  <u>**Return value:**</u> A Joint object.
</details>

* <details>
  <summary><u>createJointFromObj(data: object): Joint</u></summary>

  Creates a joint object in memory using disc objects and returns it.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `d0: Disc`: The first disc of the new joint.
      - `d1: Disc`: The second disc of the new joint.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The color of the new joint.
      - `strength: "rigid" | number | null`: The strength of the new joint.
      - `length: number | [min: number, max: number] | null`: The length of the new joint.

  <u>**Return value:**</u> A Joint object.
</details>

* <details>
  <summary><u>addVertex(data: object): void</u></summary>

  Creates a vertex object and adds it to the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `x: number`: The x component of the position of the new vertex.
      - `y: number`: The y component of the position of the new vertex.
      - `bCoef: number | null`: The bouncing coefficient of the new vertex.
      - `cMask: string[] | null`: The collision mask of the new vertex.
      - `cGroup: string[] | null`: The collision group of the new vertex.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addSegment(data: object): void</u></summary>

  Creates a segment object using vertex indices and adds it to the current stadium. The vertices must exist at the given indices in the `vertices` array of the current room.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `v0: int`: Index of the first vertex of the new segment.
      - `v1: int`: Index of the second vertex of the new segment.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: Color of the new segment.
      - `bias: number | null`: Bias of the new segment.
      - `curve: number | null`: Curve of the new segment. (unit: angles)
      - `curveF: number | null`: Curve of the new segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.
      - `vis: boolean | null`: Visibility of the new segment.
      - `bCoef: number | null`: Bouncing coefficient of the new segment.
      - `cMask: string[] | null`: Collision mask of the new segment.
      - `cGroup: string[] | null`: Collision group of the new segment.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addGoal(data: object): void</u></summary>

  Creates a goal object and adds it to the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `p0: [x: number, y: number]`: The starting point of the new goal object.
      - `p1: [x: number, y: number]`: The ending point of the new goal object.
      - `team: "red" | "blue"`: The team of the new goal object.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addPlane(data: object): void</u></summary></summary>

  Creates a plane object and adds it to the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `normal: [x: number, y: number]`: The normal of the new plane. This value is normalized automatically.
      - `dist: number`: The distance of the new plane to the origin(0,0).
      - `bCoef: number | null`: The bouncing coefficient of the new plane.
      - `cMask: string[] | null`: The collision mask of the new plane.
      - `cGroup: string[] | null`: The collision group of the new plane.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addDisc(data: object): void</u></summary>

  Creates a disc object and adds it to the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `pos: [x: number, y: number]`: The position of the new disc.
      - `speed: [x: number, y: number] | null`: The speed of the new disc.
      - `gravity: [x: number, y: number] | null`: The gravity (acceleration) of the new disc.
      - `radius: number`: The radius of the new disc.
      - `invMass: number | null`: The inverse mass of the new disc.
      - `damping: number | null`: The damping of the new disc.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The color of the new disc.
      - `bCoef: number | null`: The bouncing coefficient of the new disc.
      - `cMask: string[] | null`: The collision mask of the new disc.
      - `cGroup: string[] | null`: The collision group of the new disc.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addJoint(data: object): void</u></summary>

  Creates a joint object and adds it to the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `d0: int`: The first disc index of the new joint.
      - `d1: int`: The second disc index of the new joint.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The color of the new joint.
      - `strength: "rigid" | number | null`: The strengh of the new joint.
      - `length: number | [min: number, max: number] | null`: The length of the new joint.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addSpawnPoint(data: object): void</u></summary>

  Adds a spawn point with given coordinate to the given team in the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `x: number`: The x coordinate of the new spawn point.
      - `y: number`: The y coordinate of the new spawn point.
      - `team: "red" | "blue"`: The team of the new spawn point.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>addPlayer(data: object): void</u></summary>

  Adds a player with given properties to the current stadium.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `id: int`: The id the new player. Already existing ids should not be used. 0 < `id` < 65535.
      - `name: string`: The name of the new player.
      - `avatar: string`: The avatar of the new player.
      - `flag: string`: The country code of the new player.
      - `team: "spec" | "red" | "blue"`: The team of the new player. If this is "spec", the keys after this are ignored. Otherwise, player is moved to the specified team, a player disc is automatically generated and the below values are applied to the new disc.
      - `pos: [x: number, y: number] | null`: The position of the new player. Team must not be "spec".
      - `speed: [x: number, y: number] | null`: The speed of the new player. Team must not be "spec".
      - `gravity: [x: number, y: number] | null`: The gravity (acceleration) of the new player. Team must not be "spec".
      - `radius: number | null`: The radius of the new player. Team must not be "spec".
      - `invMass: number | null`: The inverse mass of the new player. Team must not be "spec".
      - `damping: number | null`: The damping of the new player. Team must not be "spec".
      - `bCoef: number | null`: The bouncing coefficient of the new player. Team must not be "spec".
      - `cMask: string[] | null`: The collision mask of the new player. Team must not be "spec".
      - `cGroup: string[] | null`: The collision group of the new player. Team must not be "spec".

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>findVertexIndicesOfSegmentObj(obj: Segment): int[]</u></summary>

  Returns the indices of vertices that form a segment. 

  <u>**Parameters:**</u>

    - `obj: Segment`: The segment that contain the vertices whose indices we are trying to find.

  <u>**Return value:**</u> An array in this format: `[index1: int, index2: int]`. `index1` and `index2` are the indices of the 1st and 2nd vertices of the queried segment.
</details>

* <details>
  <summary><u>findVertexIndicesOfSegment(idx: int): int[] | null</u></summary>

  Returns the indices of vertices that form a segment. 

  <u>**Parameters:**</u>

    - `idx: int`: The index of the segment that contain the vertices whose indices we are trying to find.

  <u>**Return value:**</u> An array in this format: `[index1: int, index2: int]`. `index1` and `index2` are the indices of the 1st and 2nd vertices of the queried segment. Returns `null` if the segment does not exist.
</details>

* <details>
  <summary><u>updateVertex(idx: int, data: object): void</u></summary>

  Updates the `idx`th vertex's only the given values.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the vertex that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `x: number | null`: The new x coordinate of the vertex.
      - `y: number | null`: The new y coordinate of the vertex.
      - `bCoef: number | null`: The new bouncing coefficient of the vertex.
      - `cMask: string[] | null`: The new collision mask of the vertex.
      - `cGroup: string[] | null`: The new collision group of the vertex.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateSegment(idx: int, data: object): void</u></summary>

  Updates the `idx`th segment's only the given values.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the segment that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `v0: int | null`: The new first vertex index of the segment.
      - `v1: int | null`: The new second vertex index of the segment.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The new color of the segment.
      - `bias: number | null`: The new bias of the segment.
      - `curve: number | null`: The new curve of the segment. (unit: degrees)
      - `curveF: number | null`: The new curve of the segment. (unit: radians) While modifying this, the engine does not update some values. Only use this if you know what you are doing.
      - `vis: boolean | null`: The new visibility of the segment.
      - `bCoef: number | null`: The new bouncing coefficient of the segment.
      - `cMask: string[] | null`: The new collision mask of the segment.
      - `cGroup: string[] | null`: The new collision group of the segment.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateGoal(idx: int, data: object): void</u></summary>

  Updates the `idx`th goal's only the given values.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the goal that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `p0: [x: number, y: number] | null`: The new first point of the goal.
      - `p1: [x: number, y: number] | null`: The new second point of the goal.
      - `team: "red" | "blue" | null`: The new team of the goal.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updatePlane(idx: int, data: object): void</u></summary>

  Updates the `idx`th plane's only the given values.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the plane that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `normal: [x: number, y: number] | null`: The new normal of the plane. This value is normalized automatically.
      - `dist: number | null`: The new distance of the plane to the origin. (0, 0)
      - `bCoef: number | null`: The new bouncing coefficient of the plane.
      - `cMask: string[] | null`: The new collision mask of the plane.
      - `cGroup: string[] | null`: The new collision group of the plane.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateDisc(idx: int, data: object): void</u></summary>

  Updates the `idx`th disc's only the given values.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the disc that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `pos: [x: number, y: number] | null`: The new position of the disc.
      - `speed: [x: number, y: number] | null`: The new speed of the disc.
      - `gravity: [x: number, y: number] | null`: The new gravity (acceleration) of the disc.
      - `radius: number | null`: The new radius of the disc.
      - `invMass: number | null`: The new inverse mass of the disc.
      - `damping: number | null`: The new damping of the disc.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The new color of the disc.
      - `bCoef: number | null`: The new bouncing coefficient of the disc.
      - `cMask: string[] | null`: The new collision mask of the disc.
      - `cGroup: string[] | null`: The new collision group of the disc.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateDiscObj(discObj: Disc, data: object): void</u></summary>

  Updates the given disc object(`discObj`)'s only the given values.

  <u>**Parameters:**</u>

    - `discObj: Disc`: The disc that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `pos: [x: number, y: number] | null`: The new position of the disc.
      - `speed: [x: number, y: number] | null`: The new speed of the disc.
      - `gravity: [x: number, y: number] | null`: The new gravity (acceleration) of the disc.
      - `radius: number | null`: The new radius of the disc.
      - `invMass: number | null`: The new inverse mass of the disc.
      - `damping: number | null`: The new damping of the disc.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The new color of the disc.
      - `bCoef: number | null`: The new bouncing coefficient of the disc.
      - `cMask: string[] | null`: The new collision mask of the disc.
      - `cGroup: string[] | null`: The new collision group of the disc.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateJoint(idx: int, data: object): void</u></summary>

  <u>**Parameters:**</u>

  Updates the `idx`th joint's only the given values.

    - `idx: int`: Index of the joint that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `d0: int | null`: The new first disc index of the joint.
      - `d1: int | null`: The new second disc index of the joint.
      - `color: "transparent" | string | [r: int, g: int, b: int] | null`: The new color of the joint.
      - `strength: "rigid" | number | null`: The new strength of the joint.
      - `length: number | [min: number, max: number] | null`: The new length of the joint.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateSpawnPoint(idx: int, team: "red" | "blue", data: object): void</u></summary>

  Updates the `idx`th spawn point in team(`team`) using only the given values.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the spawn point that is desired to be updated.
    - `team: "red" | "blue"`: Current team of the spawn point that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `x: number | null`: The new x coordinate of the spawn point.
      - `y: number | null`: The new y coordinate of the spawn point.
      - `team: "red" | "blue" | null`: The new team of the spawn point.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updatePlayer(playerId: int, data: object): void</u></summary>

  Updates the player(`playerId`)'s only the given values.

  <u>**Parameters:**</u>

    - `playerId: int`: Id of the player that is desired to be updated.
    - `data: object`: An object with the following structure:
      - `name: string | null`: The new name of the player.
      - `avatar: string | null`: The new avatar of the player.
      - `flag: string | null`: The new flag of the player.
      - `team: "spec" | "red" | "blue" | null`: The new team of the player.
      - `pos: [x: number, y: number] | null`: The new position of the player.
      - `speed: [x: number, y: number] | null`: The new speed of the player.
      - `gravity: [x: number, y: number] | null`: The new gravity (acceleration) of the player.
      - `radius: number | null`: The new radius of the player.
      - `invMass: number | null`: The new inverse mass of the player.
      - `damping: number | null`: The new damping of the player.
      - `bCoef: number | null`: The new bouncing coefficient of the player.
      - `cMask: string[] | null`: The new collision mask of the player.
      - `cGroup: string[] | null`: The new collision group of the player.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeVertex(idx: int): void</u></summary>

  Removes a vertex from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the vertex to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeSegment(idx: int): void</u></summary>

  Removes a segment from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the segment to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeGoal(idx: int): void</u></summary>

  Removes a goal from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the goal to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removePlane(idx: int): void</u></summary>

  Removes a plane from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the plane to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeDisc(idx: int): void</u></summary>

  Removes a disc from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the disc to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeJoint(idx: int): void</u></summary>

  Removes a joint from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the joint to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removeSpawnPoint(idx: int, team: string): void</u></summary>

  Removes a spawn point from the current room.

  <u>**Parameters:**</u>

    - `idx: int`: Index of the spawn point to remove.
    - `team: "red" | "blue"`: The team that the spawn point belongs to.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>removePlayer(playerId: int): void</u></summary>

  Removes a player from the current room.

  <u>**Parameters:**</u>

    - `playerId: int`: Id of the player to remove.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateStadiumPlayerPhysics(data: object): void</u></summary>

  Updates the current stadium's only the given player physics values.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `radius: number | null`: The new radius value of the player physics of the current stadium.
      - `gravity: [x: number, y: number] | null`: The new gravity (acceleration) value of the player physics of the current stadium.
      - `invMass: number | null`: The new inverse mass value of the player physics of the current stadium.
      - `bCoef: number | null`: The new bouncing coefficient value of the player physics of the current stadium.
      - `cGroup: string[] | null`: The new collision group value of the player physics of the current stadium.
      - `damping: number | null`: The new damping value of the player physics of the current stadium.
      - `kickingDamping: number | null`: The new kicking damping value of the player physics of the current stadium.
      - `acceleration: number | null`: The new acceleration value of the player physics of the current stadium.
      - `kickingAcceleration: number | null`: The new kickingAcceleration value of the player physics of the current stadium.
      - `kickStrength: number | null`: The new kick strength value of the player physics of the current stadium.
      - `kickback: number | null`: The new kick back value of the player physics of the current stadium.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateStadiumBg(data: object): void</u></summary>

  Updates the current stadium's only the given background values.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `type: 0 | 1 | 2 | null`: The new background type of the current stadium. (`0`: "none", `1`: "grass", `2`: "hockey")
      - `width: number | null`: The new background width of the current stadium.
      - `height: number | null`: The new background height of the current stadium.
      - `kickOffRadius: number | null`: The new kick off radius of the current stadium.
      - `cornerRadius: number | null`: The new background corner radius of the current stadium.
      - `color: "transparent" | string | [r: number, g: number, b: number] | null`: The new background color of the current stadium.
      - `goalLine: number | null`: The new goal line distance of the current stadium.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>updateStadiumGeneral(data: object): void</u></summary>

  Updates the current stadium's only the given general values.

  <u>**Parameters:**</u>

    - `data: object`: An object with the following structure:
      - `name: string | null`: The new name of the current stadium.
      - `width: number | null`: The new width of the current stadium.
      - `height: number | null`: The new height of the current stadium.
      - `maxViewWidth: number | null`: The new max view width of the current stadium.
      - `cameraFollow: 0 | 1 | null`: The new camera follow value of the current stadium. (`0`: "", `1`: "player")
      - `spawnDistance: number | null`: The new spawn distance value of the current stadium.
      - `kickOffReset: boolean | null`: The new kick off reset value of the current stadium. `true`: "full", `false`: "partial"
      - `canBeStored: boolean | null`: The new can-be-stored value of the current stadium.

  <u>**Return value:**</u> void

## 5. Fake Event Triggers

These functions are intended to be used in host mode to create/control in-memory bot players that will run much more efficiently than standard networking bot players. They also work for normal player objects, and can be used to create some events belonging to a player that did not originate from that player. Most of these fake events also trigger an `onOperationReceived` call before being sent to clients.

* <details>
  <summary><u>fakePlayerJoin(id: int, name: string, flag: string, avatar: string, conn: string, auth: string): void</u></summary>

  Triggers a fake join room event; which in turn creates a new in-memory player object. If there was a player before with this id, old resources are automatically reassigned to this new player object, and that player will wake up.

  <u>**Parameters:**</u>

    - `id: int`: Id of the player. 0 <= `id` <= 65535
    - `name: string`: Name of the player. 
    - `flag: string`: Country code of the player. 
    - `avatar: string`: Avatar of the player. 
    - `conn: string`: Connection string of the player. 
    - `auth: string`: Auth string of the player. 

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakePlayerLeave(id: int): object</u></summary>

  Triggers a fake leave room event. The player, although seemingly leaving the room, still watches the room, waiting for a new fake player join event. All parameters except `id` may be different in the new `fakePlayerJoin` call, which allows player's `name`, `flag`, `avatar`, `conn` and `auth` to change without the player entirely leaving the room.

  Returns the player's properties so that you may pass them to `fakePlayerJoin` at a later time to re-insert that player. 

  <u>**Parameters:**</u>

    - `id: int`: Id of the player leaving. `id`=0 will cause desync on clients. (Because there's a special check for this case in original clients.)

  <u>**Return value:**</u> An object that has the following strucure: `{ id: int, name: string, flag: string, avatar: string, conn: string, auth: string }`.
</details>

* <details>
  <summary><u>fakeSendPlayerInput(input: int, byId: int): void</u></summary>

  Triggers a fake input(keys) event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `input: int`: New input value of the player. 0<=`input`<=31.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSendPlayerChat(msg: string, byId: int): void</u></summary>

  Triggers a fake chat event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `msg: string`: The chat message.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetPlayerChatIndicator(value: boolean, byId: int): void</u></summary>

  Triggers a fake chat indicator change event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `value: boolean`: The new chat indicator status of the player.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetPlayerAvatar(value: string, byId: int): void</u></summary>

  Triggers a fake avatar change event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `value: string`: The new avatar of the player.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetPlayerAdmin(playerId: int, value: boolean, byId: int): void</u></summary>

  Triggers a fake admin status change event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `playerId: int`: Id of the player who will have his/her admin rights changed.
    - `value: boolean`: Whether the player is desired to have admin rights or not.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetPlayerSync(value: boolean, byId: int): void</u></summary>

  Triggers a fake player sync status change event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `value: boolean`: The new synchronization status of the player.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetStadium(value: Stadium, byId: int): void</u></summary>

  Triggers a fake stadium change event that apparently originated from the player whose id is `byId`. The game must be stopped first.

  <u>**Parameters:**</u>

    - `value: Stadium`: The new stadium of the current room.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeStartGame(byId: int): void</u></summary>

  Triggers a fake game start event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeStopGame(byId: int): void</u></summary>

  Triggers a fake game stop event that apparently originated from the player whose id is `byId`. The game must be started first.

  <u>**Parameters:**</u>

    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetGamePaused(value: boolean, byId: int): void</u></summary>

  Triggers a fake game pause/resume event that apparently originated from the player whose id is `byId`. The game must be started first.

  <u>**Parameters:**</u>

    - `value: boolean`: `value`=`true`: pause, `false`: resume.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetScoreLimit(value: int, byId: int): void</u></summary>

  Triggers a fake score limit change event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `value: int`: The new score limit of the current room. The game must be stopped first. 0 means unlimited. 0<=`value`<=99.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetTimeLimit(value: int, byId: int): void</u></summary>

  Triggers a fake time limit change event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `value: int`: The new time limit of the current room. The game must be stopped first. 0 means unlimited. 0<=`value`<=99.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetTeamsLock(value: boolean, byId: int): void</u></summary>

  Triggers a fake teams lock change event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `value: boolean`: The new teams lock value of the current room.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeAutoTeams(byId: int): void</u></summary>

  Triggers a fake auto teams event that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetPlayerTeam(playerId: int, teamId: int, byId: int): void</u></summary>

  Triggers a fake player team change event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `playerId: int`: Id of the player whose team is being changed.
    - `teamId: int`: Id of the desired team of the player. `0`: specetator, `1`: red, `2`: blue.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetKickRateLimit(min: int, rate: int, burst: int, byId: int): void</u></summary>

  Triggers a fake kick rate limit change event that apparently originated from `player(byId)`. 

  <u>**Parameters:**</u>

    - `min: int`: The new `min` part of kick rate limit. `min`>=0.
    - `rate: int`: The new `rate` part of kick rate limit. `rate`>=0.
    - `burst: int`: The new `burst` part of kick rate limit. `burst`>=0.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeSetTeamColors(teamId: int, angle: int, colors: int[], byId: int): void</u></summary>

  Triggers a team color change event for the team whose id is `teamId` that apparently originated from the player whose id is `byId`. 

  <u>**Parameters:**</u>

    - `teamId: int`: Id of the team whose colors are desired to change.
    - `angle: int`: The angle of stripes for the inner colors. Should be between `0` and `180`.
    - `colors: int[]`: This array can contain minimum 2, maximum 4 numeric (0 <= `integer` <= 16777215) color values. The first element is the text color and the rest are inner stripe colors.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>fakeKickPlayer(playerId: int, reason: string | null, ban: boolean, byId: int): void</u></summary>

  Triggers a fake leave/kick/ban event for the player whose id is `playerId` that apparently originated from the player whose id is `byId`.

  <u>**Parameters:**</u>

    - `playerId: int`: Id of the player who will leave the room. (Or get kicked/banned from the room.)
    - `reason: string | null`: The reason of kick/ban. If `null`, it is interpreted as he/she leaving by himself/herself, and the `ban` value is ignored in that case.
    - `ban: boolean`: Whether the player is being banned or not.
    - `byId: int`: Id of the player who will look like he/she sent this event.

  <u>**Return value:**</u> void
</details>
