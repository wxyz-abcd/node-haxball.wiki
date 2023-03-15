# SandboxRoom

This is not an instance of a class, but a custom object generated on the fly, with the following keys:

## 1. Properties

## 1.1. `roomData: RoomState` 

An object containing all information about the current room state. Note that this object also has all of the functions explained below in section: `sandbox mode functions`. (It only has `copy()` instead of `takeSnapshot()`.)

## 2. Functions

### 2.1. `setSimulationSpeed(coefficient: number)`

Changes the speed of the simulation. 

#### 2.1.1. `coefficient: number`
Must be a real number >=0.
  - `coefficient` = 0 : stop simulation.
  - 0 < `coefficient` < 1 : slow-motion simulation.
  - `coefficient` = 1 : normal speed simulation.
  - `coefficient` > 1 : fast-motion simulation.

### 2.2. `runSteps(count: int)`

Runs the simulation `count` steps. Simulation should be stopped for this function to work as expected.

#### 2.2.1. `count: int`

### 2.3. `takeSnapshot(): RoomStateSnapshot`

Returns a complete snapshot of the current room state.

### 2.4. `useSnapshot(newRoomState: RoomStateSnapshot)`

Sets the current room state reference to `newRoomState`. 

#### 2.4.1. `newRoomState: RoomStateSnapshot`

Should be created by `takeSnapshot()` first.

### 2.5. `getRoomDataOriginal(): object`

Returns the most important original objects that has some parts of the current room data. (added for compatibility with normal rooms.)

### 2.6. `playerJoin(id: int, name: string, flag: string, avatar: string, conn: string, auth: string)`

Adds a new player with properties(`id`, `name`, `flag`, `avatar`, `conn`, `auth`) to the room.

#### 2.6.1. `id: int`
#### 2.6.2. `name: string`
#### 2.6.3. `flag: string`
#### 2.6.4. `avatar: string`
#### 2.6.5. `conn: string`
#### 2.6.6. `auth: string`

### 2.7. `playerLeave(playerId: int)`

Removes player(`playerId`) from the room.

#### 2.7.1. `playerId: int`

### 2.8. `playerInput(input: int, byId: int)`

Sets the input of player(`byId`) to `input`.

#### 2.8.1. `input: int`
#### 2.8.2. `byId: int`

### 2.9. `playerChat(msg: string, byId: int)`

Writes chat message(`msg`) as player(`byId`).

#### 2.9.1. `msg: string`
#### 2.9.2. `byId: int`

### 2.10. `setKeyState(state: int)`

Set current key state to `state`. (added for compatibility with normal rooms.)

#### 2.10.1. `state: int`

### 2.11. `setPlayerChatIndicator(value: int, byId: int)`

Sets the chat indicator status of player(`byId`) to `value`.

#### 2.11.1. `value: int`
#### 2.11.2. `byId: int`

### 2.12. `setPlayerAvatar(value: string, byId: int)`

Sets the avatar of player(`byId`) to `value`.

#### 2.12.1. `value: string`
#### 2.12.2. `byId: int`

##### 2.13. `setCurrentStadium(value: Stadium, byId: int, onError: Function)`

Creates and applies a fake event by player(`byId`) to set the current stadium to `stadium`.

#### 2.13.1. `value: Stadium`
#### 2.13.2. `byId: int`
#### 2.13.3. `onError: Function`

### 2.14. `sendAnnouncement(msg: string, color: int=-1, style: int=0, sound: int=1, targetId: int, byId: int)`

Sends an announcement message(`msg`) to player(`targetId`) with properties(`color`, `style`, `sound`); or sends to everyone if `targetId` is `null`. `byId` must be `0`.

#### 2.14.1. `msg: string`
#### 2.14.2. `color: int=-1`
#### 2.14.3. `style: int=0`
#### 2.14.4. `sound: int=1`
#### 2.14.5. `targetId: int`
#### 2.14.6. `byId: int`

### 2.15. `startGame(byId: int)`

creates and applies a fake event by player(`byId`) to start the game.

#### 2.15.1. `byId: int`

### 2.16. `stopGame(byId: int)`

creates and applies a fake event by player(`byId`) to stop the game.

#### 2.16.1. `byId: int`

### 2.17. `setGamePaused(value: boolean, byId: int)`

creates and applies a fake event by player(`byId`) to set the game's paused state to `value`.

#### 2.17.1. `value: boolean`
#### 2.17.2. `byId: int`

### 2.18. `setScoreLimit(value: int, byId: int)`

creates and applies a fake event by player(`byId`) to set the game's score limit to `value`.

#### 2.18.1. `value: int`
#### 2.18.2. `byId: int`

### 2.19. `setTimeLimit(value: int, byId: int)`

creates and applies a fake event by player(`byId`) to set the game's time limit to `value`.

#### 2.19.1. `value: int`
#### 2.19.2. `byId: int`

### 2.20. `setTeamsLock(value: int, byId: int)`

creates and applies a fake event by player(`byId`) to set the game's teams lock state to `value`.

#### 2.20.1. `value: int`
#### 2.20.2. `byId: int`

### 2.21. `autoTeams(byId: int)`

creates and applies a fake event by player(`byId`) to remove last 2 players from spectators and add them to teams.

#### 2.21.1. `byId: int`

### 2.22. `setPlayerTeam(playerId: int, teamId: int, byId: int)`

creates and applies a fake event by player(`byId`) to set player(`playerId`)'s team to team(`teamId`).

#### 2.22.1. `playerId: int`
#### 2.22.2. `teamId: int`
#### 2.22.3. `byId: int`

### 2.23. `setKickRateLimit(min: int, rate: int, burst: int, byId: int)`

creates and applies a fake event by player(`byId`) to set the room's kick rate limit.

#### 2.23.1. `min: int`
#### 2.23.2. `rate: int`
#### 2.23.3. `burst: int`
#### 2.23.4. `byId: int`

### 2.24. `setTeamColors(teamId: int, angle: int, colors: Array<int>, byId: int)`

creates and applies a fake event by player(`byId`) to set the team colors for team(`teamId`). `teamId`: `1`(red) | `2`(blue), `angle`: `integer`, `colors`: maximum 4 parseable(hex-rgb) color parameters.

#### 2.24.1. `teamId: int`
#### 2.24.2. `angle: int`
#### 2.24.3. `colors: Array<int>`
#### 2.24.4. `byId: int`

### 2.25. `setPlayerAdmin(playerId: int, value: boolean, byId: int)`

creates and applies a fake event by player(`byId`) to set player(`playerId`)'s admin status to `isAdmin`.

#### 2.25.1. `playerId: int`
#### 2.25.2. `value: boolean`
#### 2.25.3. `byId: int`

### 2.26. `kickPlayer(playerId: int, reason: string, ban: boolean, byId: int)`

creates and applies a fake event by player(`byId`) to kick/ban a player(`playerId`) with reason(`reason`).

`
#### 2.26.1. `playerId: int`
#### 2.26.2. `reason: string`
#### 2.26.3. `ban: boolean`
#### 2.26.4. `byId: int`

### 2.27. `setPlayerSync(value: boolean, byId: int)`

set the sync of player(`byId`) to `value`.

#### 2.27.1. `value: boolean`
#### 2.27.2. `byId: int`

### 2.28. `sendPingData(valueFunc: Array<int>, byId: int)`

creates and applies a fake event by player(`byId`) to change all ping values with `valueFunc`. `byId` must be `0`.

#### 2.28.1. `valueFunc: Array<int>`
#### 2.28.2. `byId: int`

### 2.29. `setDiscProperties(discId: int, type: int, data: Array, byId: int)`

creates and applies a fake event by player(`byId`) to set disc(`discId`) properties to `data`. `byId` must be `0`.

#### 2.29.1. `discId: int`
#### 2.29.2. `type: int`
#### 2.29.3. `data: Array`
#### 2.29.4. `byId: int`

### 2.30. `sendCustomEvent(type: int, data: object, byId: int)`

creates and applies a fake custom event with properties(`type`, `data`) by player(`byId`).

#### 2.30.1. `type: int`
#### 2.30.2. `data: object`
#### 2.30.3. `byId: int`

### 2.31. `destroy()`

Frees the resources that are used by this object.
