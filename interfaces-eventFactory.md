# EventFactory

This object only has static functions to create all kinds of event messages. 

* <details>
  <summary><u>create(type: OperationType): HaxballEvent|undefined</u></summary>

  Creates a HaxballEvent object that can be used to trigger events.
  Returning event's various values might also be required to be set before it can be used,
  depending on the value of `type` parameter.

  <u>**Parameters:**</u>

  - `type: OperationType`: The type of the event.

  <u>**Return value:**</u> An instance of HaxballEvent, or undefined if the given type is not a recognized value.
</details>

* <details>
  <summary><u>createFromStream(reader: Impl.Stream.Reader): HaxballEvent</u></summary>

  Reads bytes from a stream to create a HaxballEvent object.

  <u>**Parameters:**</u>

  - `reader: Impl.Stream.Reader`: The stream reader to be used.

  <u>**Return value:**</u> An instance of HaxballEvent.
</details>

* <details>
  <summary><u>checkConsistency(data: ArrayBuffer): ConsistencyCheckEvent</u></summary>

  Creates a ConsistencyCheckEvent object that can be used to trigger a consistency check. 
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `data: ArrayBuffer`: The consistency data to check.

  <u>**Return value:**</u> An instance of ConsistencyCheckEvent.
</details>

* <details>
  <summary><u>sendAnnouncement(msg: string, color: int32, style: uint8, sound: uint8): SendAnnouncementEvent</u></summary>

  Creates a SendAnnouncementEvent object that can be used to trigger a sendAnnouncement event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `msg: string`: The contents of the announcement message.
  - `color: int32`: The color of the announcement message. Range: -1 <= `color` < 16777216. 
    - The color value can be converted into a rgba string via API's `Utils.numberToColor` function.
    - The special value `-1` means `transparent` color.
  - `style: uint8`: The style of the announcement message. Must be one of the following:
    - 0: use document's default font style.
    - 1: fontWeight = "bold".
    - 2: fontStyle = "italic".
    - 3: fontSize = "12px".
    - 4: fontWeight = "bold", fontSize = "12px".
    - 5: fontWeight = "italic", fontSize = "12px".
  - `sound: uint8`: The sound of the announcement message. Must be one of the following: 
    - 0: no sound.
    - 1: chat sound.
    - 2: highlight sound.

  <u>**Return value:**</u> An instance of SendAnnouncementEvent.
</details>

* <details>
  <summary><u>sendChatIndicator(active: uint8): SendChatIndicatorEvent</u></summary>

  Creates a SendChatIndicatorEvent object that can be used to trigger a sendChatIndicator event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `active: uint8`: The desired chat indicator status. (0: passive, 1: active.)

  <u>**Return value:**</u> An instance of SendChatIndicatorEvent.
</details>

* <details>
  <summary><u>sendInput(input: uint32): SendInputEvent</u></summary>

  Creates a SendInputEvent object that can be used to trigger a sendInput event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `input: uint32`: The desired input value. ( 0 <= input < 32 )

  <u>**Return value:**</u> An instance of SendInputEvent.
</details>

* <details>
  <summary><u>sendChat(msg: string): SendChatEvent</u></summary>

  Creates a SendChatEvent object that can be used to trigger a sendChat event.
  Returning event's byId is also required to be set before it can be used. 

  <u>**Parameters:**</u>

  - `msg: string`: The chat message.

  <u>**Return value:**</u> An instance of SendChatEvent.
</details>

* <details>
  <summary><u>joinRoom(id: uint16, name: string, flag: string, avatar: string, conn: string, auth: string): JoinRoomEvent</u></summary>

  Creates a JoinRoomEvent object that can be used to trigger a joinRoom event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `id: uint16`: Id of the new player.
  - `name: string`: Name of the new player.
  - `flag: string`: Flag of the new player.
  - `avatar: string`: Avatar of the new player.
  - `conn: string`: Connection string of the new player.
  - `auth: string`: Auth of the new player.

  <u>**Return value:**</u> An instance of JoinRoomEvent.
</details>

* <details>
  <summary><u>setHeadlessAvatar(id: uint16, avatar: string): SetHeadlessAvatarEvent</u></summary>

  Creates a SetHeadlessAvatarEvent object that can be used to trigger a setHeadlessAvatar event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `id: uint16`: Id of the player whose headless avatar is intended to be changed.
  - `avatar: string`: The new headless avatar value.

  <u>**Return value:**</u> An instance of SetHeadlessAvatarEvent.
</details>

* <details>
  <summary><u>kickBanPlayer(id: uint16, reason: string, ban: boolean): KickBanPlayerEvent</u></summary>

  Creates a KickBanPlayerEvent object that can be used to trigger a kickBanPlayer event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `id: uint16`: Id of the desired player to be kicked/banned.
  - `reason: string`: Reason of kicking/banning. If `null`, this event is interpreted as the player leaving by himself/herself.
  - `ban: boolean`: Whether this is a banning event or not.

  <u>**Return value:**</u> An instance of KickBanPlayerEvent.
</details>

* <details>
  <summary><u>reorderPlayers(playerIdList: uint16[], moveToTop: boolean): ReorderPlayersEvent</u></summary>

  Creates a ReorderPlayersEvent object that can be used to trigger a reorderPlayers event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `playerIdList: uint16[]`: The ids of players that are desired to be removed from the room's players list, reordered to match the order in idList and added back to the room's players list.
  - `moveToTop: boolean`: Whether to add the players to the top or bottom of the room's players list.

  <u>**Return value:**</u> An instance of ReorderPlayersEvent.
</details>

* <details>
  <summary><u>startGame(): StartGameEvent</u></summary>

  Creates a StartGameEvent object that can be used to trigger a startGame event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> An instance of StartGameEvent.
</details>

* <details>
  <summary><u>stopGame(): StopGameEvent</u></summary>

  Creates a StopGameEvent object that can be used to trigger a stopGame event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> An instance of StopGameEvent.
</details>

* <details>
  <summary><u>pauseResumeGame(paused: boolean): PauseResumeGameEvent</u></summary>

  Creates a PauseResumeGameEvent object that can be used to trigger a pauseResumeGame event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `paused: boolean`: Whether the game is desired to be paused or resumed.

  <u>**Return value:**</u> An instance of PauseResumeGameEvent.
</details>

* <details>
  <summary><u>setScoreLimit(value: int): SetGamePlayLimitEvent</u></summary>

  Creates a SetGamePlayLimitEvent object that can be used to trigger a setScoreLimit event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `value: int`: The desired score limit of the game.

  <u>**Return value:**</u> An instance of SetGamePlayLimitEvent.
</details>

* <details>
  <summary><u>setTimeLimit(value: int): SetGamePlayLimitEvent</u></summary>

  Creates a SetGamePlayLimitEvent object that can be used to trigger a setTimeLimit event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `value: int`: The desired time limit of the game.

  <u>**Return value:**</u> An instance of SetGamePlayLimitEvent.
</details>

* <details>
  <summary><u>setStadium(stadium: Stadium): SetStadiumEvent</u></summary>

  Creates a SetStadiumEvent object that can be used to trigger a setStadium event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `stadium: Stadium`: The desired stadium value.

  <u>**Return value:**</u> An instance of SetStadiumEvent.
</details>

* <details>
  <summary><u>setPlayerTeam(playerId: uint16, teamId: uint8): SetPlayerTeamEvent</u></summary>

  Creates a SetPlayerTeamEvent object that can be used to trigger a setPlayerTeam event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `playerId: uint16`: Id of the player whose team is desired to be changed.
  - `teamId: uint8`: Id of the desired team.

  <u>**Return value:**</u> An instance of SetPlayerTeamEvent.
</details>

* <details>
  <summary><u>setTeamsLock(value: boolean): SetTeamsLockEvent</u></summary>

  Creates a SetTeamsLockEvent object that can be used to trigger a setTeamsLock event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `value: boolean`: The desired teams lock value of the game.

  <u>**Return value:**</u> An instance of SetTeamsLockEvent.
</details>

* <details>
  <summary><u>setPlayerAdmin(playerId: uint16, value: boolean): SetPlayerAdminEvent</u></summary>

  Creates a SetPlayerAdminEvent object that can be used to trigger a setPlayerAdmin event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `playerId: uint16`: Id of the player whose admin status is being set.
  - `value: boolean`: The desired admin status of the player.

  <u>**Return value:**</u> An instance of SetPlayerAdminEvent.
</details>

* <details>
  <summary><u>autoTeams(): AutoTeamsEvent</u></summary>

  Creates a AutoTeamsEvent object that can be used to trigger an autoTeams event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> An instance of AutoTeamsEvent.
</details>

* <details>
  <summary><u>setPlayerSync(value: boolean): SetPlayerSyncEvent</u></summary>

  Creates a SetPlayerSyncEvent object that can be used to trigger a setPlayerSync event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `value: boolean`: The desired synchronization status.

  <u>**Return value:**</u> An instance of SetPlayerSyncEvent.
</details>

* <details>
  <summary><u>ping(values: int32[]): PingEvent</u></summary>

  Creates a PingEvent object that can be used to update the ping values of all player.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `values: int32[]`: The desired ping values for all players.

  <u>**Return value:**</u> An instance of PingEvent.
</details>

* <details>
  <summary><u>setAvatar(value: string): SetAvatarEvent</u></summary>

  Creates a SetAvatarEvent object that can be used to trigger a setAvatar event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `value: string`: The desired avatar value. `value.length` must be <= `2`.

  <u>**Return value:**</u> An instance of SetAvatarEvent.
</details>

* <details>
  <summary><u>setTeamColors(teamId: uint8, colors: TeamColors): SetTeamColorsEvent</u></summary>

  Creates a SetTeamColorsEvent object that can be used to trigger a setTeamColors event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `teamId: uint8`: Id of the team whose colors are desired to be changed.
    - `1`: red.
    - `2`: blue.
  - `colors: TeamColors`: An instance of `TeamColors` that defines the colors of a team.

  <u>**Return value:**</u> An instance of SetTeamColorsEvent.
</details>

* <details>
  <summary><u>setKickRateLimit(min: int, rate: int, burst: int): SetKickRateLimitEvent</u></summary>

  Creates a SetKickRateLimitEvent object that can be used to trigger a setKickRateLimit event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `min: int`: The desired min value of kick rate limit.
  - `rate: int`: The desired rate value of kick rate limit.
  - `burst: int`: The desired burst value of kick rate limit.

  <u>**Return value:**</u> An instance of SetKickRateLimitEvent.
</details>

* <details>
  <summary><u>setDiscProperties(id: uint16, data: object): SetDiscPropertiesEvent</u></summary>

  Creates a SetDiscPropertiesEvent object that can be used to trigger a setDiscProperties event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `id: uint16`: Id of the disc whose properties are desired to be changed.
  - `data: object`: The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:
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

  <u>**Return value:**</u> An instance of SetDiscPropertiesEvent.
</details>

* <details>
  <summary><u>setPlayerDiscProperties(id: uint16, data: object): SetDiscPropertiesEvent</u></summary>

  Creates a SetDiscPropertiesEvent object that can be used to trigger a setPlayerDiscProperties event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `id: uint16`: Id of the player whose disc properties are desired to be changed.
  - `data: object`: The desired properties to set. This will not change the omitted keys of the disc. `properties` has the following structure:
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

  <u>**Return value:**</u> An instance of SetDiscPropertiesEvent.
</details>

* <details>
  <summary><u>customEvent(type: uint32, data: object): CustomEvent</u></summary>

  Creates a CustomEvent object that can be used to trigger a custom event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `type: uint32`: The type of the custom event.
  - `data: object`: The data of the custom event. (Any JSON object)

  <u>**Return value:**</u> An instance of CustomEvent.
</details>

* <details>
  <summary><u>binaryCustomEvent(type: uint32, data: Uint8Array): BinaryCustomEvent</u></summary>

  Creates a BinaryCustomEvent object that can be used to trigger a binary custom event.
  Returning event's byId is also required to be set before it can be used.

  <u>**Parameters:**</u>

  - `type: uint32`: The type of the binary custom event.
  - `data: Uint8Array`: Any custom binary data for this specific event.

  <u>**Return value:**</u> An instance of BinaryCustomEvent.
</details>

* <details>
  <summary><u>setPlayerIdentity(id: uint16, data: object): IdentityEvent</u></summary>

  Creates an IdentityEvent object that can be used to trigger a identity event.
  Returning event's byId must be set to 0 before it can be used.

  <u>**Parameters:**</u>

  - `id: uint16`: Id of the player whose identity data is desired to be changed.
  - `data: object`: The identity data that should be received from the backend. It can be any JSON object.

  <u>**Return value:**</u> An instance of IdentityEvent.
</details>
