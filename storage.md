# Storage

This is the structure that stores storage values.

## 1. Properties

### 1.1. `crappy_router: boolean`

If `true`, sets a timeout value to `10` seconds instead of `4` seconds while joining a room.

### 1.2. `extrapolation: int`

Use the future(+) or past(-) values of game state while rendering or other kinds of processing. This value should be a number between `-200`ms and `+200`ms.

### 1.3. `fps_limit: int`

If `1`, fps limit is set to 30, otherwise no limit is set.

### 1.4. `player_name: string`

Name of the player. Default value is `"abc"`.

### 1.5. `avatar: string`

Avatar of the player. Default value is `null`.

### 1.6. `geo: GeoLocation`

Geolocation of the player. ([[documentation|geoLocation]]) Default values is `{ lat: 40, lon: 40, flag: "tr" }`.

## 2. Functions

### 2.1. `onValueSet: Function(key, value)`

A callback function that is called just after the value of a key of this object has been changed by this library. Default value is `null`.
