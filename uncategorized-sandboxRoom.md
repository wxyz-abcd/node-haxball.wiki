# SandboxRoom

This is not an instance of a class, but a custom object generated on the fly, with the following keys:

## 1. Properties

- `state: RoomState`: An object containing all information about the current room state. Note that this object also has all of the functions explained below in section: `sandbox mode functions`. (It only has `copy()` instead of `takeSnapshot()`.)
- `gameState: GameState | null`: The original object that holds the game state information. Returns null if game is not active.
- `currentPlayerId: int` : This is a read-only property that always returns 0. It is only added for compatibility with renderers. (And it is only used in the initialization code of renderers.)
- `speed: number` : The current speed of the simulation.

## 2. Functions

* <details>
  <summary><u>initialize(): void</u></summary>

  Initializes the sandbox. (Should only be called if `delayedInit` is `true`.)

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>startRecording(): boolean</u></summary>

  Start recording replay. Recording should be stopped before calling this.

  <u>**Return value:**</u> `true` if succeeded, `false` otherwise.
</details>

* <details>
  <summary><u>stopRecording(): Uint8Array | null</u></summary>

  Stop recording replay. Recording should be started before calling this.

  <u>**Return value:**</u> The recorded replay data if succeeded, `null` otherwise.
</details>

* <details>
  <summary><u>isRecording(): boolean</u></summary>

  Returns whether the replay recorder is active or not.

  <u>**Return value:**</u> `true` if replay recording is active; `false` otherwise.
</details>

* <details>
  <summary><u>extrapolate(milliseconds: int): void</u></summary>

  Extrapolates the whole room state for `milliseconds` milliseconds, and stores all results in each extrapolated objects' `ext` key.

  <u>**Parameters:**</u>

  - `milliseconds: int`: The extrapolation time in milliseconds. Default limits: `-200` <= `milliseconds` <= `200`.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setSimulationSpeed(coefficient: number): void</u></summary>
  
  Changes the speed of the simulation. 

  <u>**Parameters:**</u> 

  - `coefficient: number`: The desired speed coefficient. Must be a real number >=0. Meaning of possible value ranges is as follows:
    - value = 0 : stop simulation.
    - 0 < value < 1 : slow-motion simulation.
    - value = 1 : normal speed simulation.
    - value > 1 : fast-motion simulation.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>runSteps(count: int): void</u></summary>

  Runs the simulation `count` steps. Simulation should be stopped for this function to work as expected.

  <u>**Parameters:**</u>

  - `count: int`: Number of steps to run the simulation.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>executeEvent(eventMsg: HaxballEvent): void</u></summary>

  Applies an event to the current room state. For example; the event object may come from a `ReplayData` structure, or from a `onOperationReceived(type, msg, globalFrameNo, clientFrameNo, customData)` callback.

  <u>**Parameters:**</u>

  - `eventMsg: HaxballEvent`: The event message to apply.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>takeSnapshot(): RoomState</u></summary>

  Returns a snapshot of the current room state. You can load this object directly into sandbox using its `useSnapshot(roomState)` function. Note that the values stored here are the currently active values, not the static and stored ones.

  <u>**Return value:**</u> The snapshot copy of the current RoomState object.
</details>

* <details>
  <summary><u>useSnapshot(newRoomState: RoomState): void</u></summary>

  Generates a copy of the given RoomState and sets the current room state reference to the generated RoomState. 

  <u>**Parameters:**</u>

  - `newRoomState: RoomState`: The RoomState to use. Should be created by `takeSnapshot()` first.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>playerJoin(id: int, name: string, flag: string, avatar: string, conn: string, auth: string): void</u></summary>

  Adds a new player to the room.

  <u>**Parameters:**</u>

  - `id: int`: Id of the new player.
  - `name: string`: Name of the new player.
  - `flag: string`: Flag of the new player.
  - `avatar: string`: Avatar of the new player.
  - `conn: string`: Connection string of the new player.
  - `auth: string`: Auth of the new player.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>playerLeave(playerId: int): void</u></summary>

  Removes a player from the room.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player to be removed.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>playerInput(input: int, byId: int): void</u></summary>

  Sets the current key state of a player.

  <u>**Parameters:**</u>

  - `input: int`: The desired key state of the player.
  - `byId: int`: Id of the player whose key state is being set.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>playerChat(msg: string, byId: int): void</u></summary>

  Sends a chat message as a player.

  <u>**Parameters:**</u>

  - `msg: string`: The chat message to be sent.
  - `byId: int`: Id of the player who sent this message.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setKeyState(state: int): void</u></summary>

  Sets the current player's key state. (added for compatibility with normal rooms.)

  <u>**Parameters:**</u>

  - `state: int`: The desired key state.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>reorderPlayers(playerIdList: uint16[], moveToTop: boolean, byId: uint16): void</u></summary>

  Creates and applies a fake event by player(`byId`) to remove all of the players whose ids exist in the array `playerIdList`, and add them back in the given order to the top or bottom of the player list depending on the `moveToTop` value.

  <u>**Parameters:**</u>

  - `playerIdList: uint16[]`: The ids of players that are desired to be removed from the room's players list, reordered to match the order in idList and added back to the room's players list.
  - `moveToTop: boolean`: Whether to add the players to the top or bottom of the room's players list.
  - `byId: uint16`: This value must always be 0.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>setPlayerChatIndicator(value: int, byId: int): void</u></summary>

  Sets the chat indicator status of a player.

  <u>**Parameters:**</u>

  - `value: int`: The desired chat indicator status.
  - `byId: int`: Id of the player whose chat indicator status is being set.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setPlayerAvatar(value: string, byId: int): void</u></summary>

  Sets the avatar of a player.

  <u>**Parameters:**</u>

  - `value: string`: The desired avatar value.
  - `byId: int`: Id of the player whose avatar is being set.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setCurrentStadium(value: Stadium, byId: int): void</u></summary>

  Sets the current stadium using a fake identity.

  <u>**Parameters:**</u>

  - `value: Stadium`: The desired stadium value.
  - `byId: int`: The fake id of the player who changed this stadium.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>sendAnnouncement(msg: string, color: int=-1, style: int=0, sound: int=1, targetId: int | null=null, byId: int=0): void</u></summary>

  Sends an announcement message to a player.

  <u>**Parameters:**</u>

  - `msg: string`: Contents of the announcement message.
  - `color: int=-1`: Color of the announcement message.
  - `style: int=0`: Style of the announcement message.
  - `sound: int=1`: Sound of the announcement message.
  - `targetId: int | null`: Id of the player who will receive this announcement.
    - If this value is `null`, the announcement is sent to everyone.
  - `byId: int`: This value must always be 0.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>startGame(byId: int): void</u></summary>

  Starts the game using a fake identity.

  <u>**Parameters:**</u>

  - `byId: int`: Id of the player who started the game.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>stopGame(byId: int): void</u></summary>

  Stops the game using a fake identity.

  <u>**Parameters:**</u>

  - `byId: int`: Id of the player who stopped the game.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setGamePaused(value: boolean, byId: int): void</u></summary>

  Pauses/resumes the game using a fake identity.

  <u>**Parameters:**</u>

  - `value: boolean`: The desired pausedness value of the game.
    - `true`: Pauses the game, if it is not already paused.
    - `false`: Resumes the game, if it is not already resumed.
  - `byId: int`: Id of the player who paused/resumed the game.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setScoreLimit(value: int, byId: int): void</u></summary>

  Sets the game's score limit using a fake identity.

  <u>**Parameters:**</u>

  - `value: int`: The desired score limit of the game.
  - `byId: int`: Id of the player who set the game's score limit.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setTimeLimit(value: int, byId: int): void</u></summary>

  Sets the game's time limit using a fake identity.

  <u>**Parameters:**</u>

  - `value: int`: The desired time limit of the game.
  - `byId: int`: Id of the player who set the game's time limit.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setTeamsLock(value: int, byId: int): void</u></summary>

  Locks/unlocks the teams using a fake identity.

  <u>**Parameters:**</u>

  - `value: int`: The desired teams lock value of the game.
  - `byId: int`: Id of the player who set the game's teams lock value.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>autoTeams(byId: int): void</u></summary>

  Removes the last 2 players from spectators and adds them to opposite teams in order using a fake identity.

  <u>**Parameters:**</u>

  - `byId: int`: Id of the player who changed the teams of these players.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setPlayerTeam(playerId: int, teamId: int, byId: int): void</u></summary>

  Moves a player to a team using a fake identity.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player whose team is desired to be changed.
  - `teamId: int`: Id of the desired team.
  - `byId: int`: Id of the player who changed the team of this player.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setKickRateLimit(min: int, rate: int, burst: int, byId: int): void</u></summary>

  Sets the room's kick rate limit using a fake identity.

  <u>**Parameters:**</u>

  - `min: int`: The desired min value of kick rate limit.
  - `rate: int`: The desired rate value of kick rate limit.
  - `burst: int`: The desired burst value of kick rate limit.
  - `byId: int`: Id of the player who set the kick rate limit of the room.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setTeamColors(teamId: int, angle: int, colors: int[], byId: int): void</u></summary>

  Sets the colors of a team using a fake identity.

  <u>**Parameters:**</u>

  - `teamId: int`: Id of the team whose colors are desired to be changed.
    - `1`: red.
    - `2`: blue.
  - `angle: int`: The angle of stripes. (in degrees)
  - `colors: int[]`: Minimum 2, maximum 4 numeric (0 <= `integer` <= 16777215) color values.
  - `byId: int`: Id of the player who set the colors of the team.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setPlayerAdmin(playerId: int, value: boolean, byId: int): void</u></summary>

  Gives/takes away the admin status of a player using a fake identity.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the player whose admin status is being set.
  - `value: boolean`: The desired admin status of the player.
    - `true`: Give admin rights to the player.
    - `false`: Take away admin rights from the player.
  - `byId: int`: Id of the player who set the admin status of the player.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>kickPlayer(playerId: int, reason: string | null, ban: boolean, byId: int): void</u></summary>

  Kicks/bans a player using a fake identity.

  <u>**Parameters:**</u>

  - `playerId: int`: Id of the desired player to be kicked/banned.
  - `reason: string | null`: Reason of kicking/banning.
    - If `null`, this event is interpreted as the player leaving by himself/herself.
  - `ban: boolean`: Whether this is a banning event or not.
  - `byId: int`: Id of the player who kicked/banned the player.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setPlayerSync(value: boolean, byId: int): void</u></summary>

  Set the synchronization status of a player.

  <u>**Parameters:**</u>

  - `value: boolean`: The desired synchronization status.
  - `byId: int`: Id of the player whose synchronization status is being set.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>sendPingData(valueFunc: int[], byId: int): void</u></summary>

  Sets the ping values of all players.

  <u>**Parameters:**</u>

  - `valueFunc: int[]`: The desired ping values for all players.
  - `byId: int`: This value must always be 0.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>setDiscProperties(discId: int, type: int, data: object, byId: int): void</u></summary>

  Sets the properties of a disc.

  <u>**Parameters:**</u>

  - `discId: int`: Id of the object whose properties are desired to be set.
  - `type: int`: The type of this operation.
    - `0`: discId is actually the id of a disc.
    - `1`: discId is actually the id of a player.
  - `properties: object`: The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:
    - `x: number | null`: The desired x coordinate of the disc.
    - `y: number | null`: The desired y coordinate of the disc.
    - `xspeed: number | null`: The desired x component of the speed of the disc.
    - `yspeed: number | null`: The desired y component of the speed of the disc.
    - `xgravity: number | null`: The desired x component of the gravity of the disc.
    - `ygravity: number | null`: The desired y component of the gravity of the disc.
    - `radius: number | null`: The desired radius of the disc.
    - `bCoeff: number | null`: The desired bouncing coefficient of the disc.
    - `invMass: number | null`: The desired inverse mass of the disc.
    - `damping: number | null`: The desired damping of the disc.
    - `color: int | null`: The desired color of the disc.
    - `cMask: int | null`: The desired collision mask of the disc.
    - `cGroup: int | null`: The desired collision group of the disc.
  - `byId: int`: This value must always be 0.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>sendCustomEvent(type: int, data: object, byId: int): void</u></summary>

  Triggers a fake custom event using a fake identity.

  <u>**Parameters:**</u>

  - `type: int`: The type of the custom event.
  - `data: object`: The data of the custom event. (Any JSON object)
  - `byId: int`: Id of the player who triggered this custom event.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>destroy(): void</u></summary>

  Frees the resources that are used by this object.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>
