# Storage

This is the structure that stores storage values.

## 1. Properties

### 1.1. `crappy_router: boolean`

If `true`, sets a timeout value to `10` seconds instead of `4` seconds while joining a room.  Default value is `false`.

### 1.2. `extrapolation: int`

Use the future(+) or past(-) values of game state while rendering or other kinds of processing. This value should be a number between `-200`ms and `+200`ms.  Default value is `0`.

### 1.3. `fps_limit: int`

If `1`, fps limit is set to 30, otherwise no limit is set.  Default value is `1`.

### 1.4. `player_name: string`

Name of the player. Default value is `"abc"`.

### 1.5. `avatar: string`

Avatar of the player. Default value is `null`.

### 1.6. `geo: GeoLocation`

Geolocation of the player. ([[documentation|structs/geoLocation]])

Default values are `{ lat: 40, lon: 40, flag: "tr" }`.

## 2. Functions

### 2.1. `onValueSet: Function(key, value)`

A callback function that is called just after the value of a key of this object has been changed by this library. Default value is `null`.
