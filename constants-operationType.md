## OperationType

This object binds event (operation) names to numbers that are obtained during Haxball's event mechanism, to let us understand what kind of message is received from the client. By nature, these include only those events that can be sent by a client and received by a host. Here is its current definition:

```js
const OperationType = {
  SendAnnouncement: 0,
  SendChatIndicator: 1,
  CheckConsistency: 2,
  SendInput: 3,
  SendChat: 4,
  JoinRoom: 5,
  KickBanPlayer: 6,
  StartGame: 7,
  StopGame: 8,
  PauseResumeGame: 9,
  SetGamePlayLimit: 10, // SetScoreLimit + SetTimeLimit
  SetStadium: 11,
  SetPlayerTeam: 12,
  SetTeamsLock: 13,
  SetPlayerAdmin: 14,
  AutoTeams: 15,
  SetPlayerSync: 16,
  Ping: 17,
  SetAvatar: 18,
  SetTeamColors: 19,
  ReorderPlayers: 20,
  SetKickRateLimit: 21,
  SetHeadlessAvatar: 22,
  SetDiscProperties: 23,
  CustomEvent: 24,
  BinaryCustomEvent: 25,
  SetPlayerIdentity: 26
};
```
