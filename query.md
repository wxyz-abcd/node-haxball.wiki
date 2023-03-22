## Query

This object only has static functions designed to query map features. 

#### Common Properties of all functions:

- Currently, the physics engine should be active while using these functions. They will (probably) not work while the game is stopped.

- The `roomState` object must come from inside a Room object. You can get it via either `room.state` (normal state) or `room.stateExt` (extrapolated state).

- The `mapCoordinate` should be an object that has x, y coordinate values as keys. The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

- The `threshold` value is a distance value. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

### `getVertexIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): int`

Finds and returns the index of the first vertex that has a distance to `mapCoordinate` lower than `threshold`, or `-1` if it is not found.

### `getVertexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): Vertex`

Finds the first vertex that has a distance to `mapCoordinate` lower than `threshold`, or `undefined` if it is not found.

### `getSegmentIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): int`

Finds the index of the first segment that has a distance to `mapCoordinate` lower than `threshold`, or `-1` if it is not found.

### `getSegmentAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): Segment`

Finds the first segment that has a distance to `mapCoordinate` lower than `threshold`, or `undefined` if it is not found.

### `getGoalIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): int`

Finds the index of the first goal that has a distance to `mapCoordinate` lower than `threshold`, or `-1` if it is not found.

### `getGoalAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): Goal`

Finds the first goal that has a distance to `mapCoordinate` lower than `threshold`, or `undefined` if it is not found.

### `getPlaneIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): int`

Finds the index of the first plane that has a distance to `mapCoordinate` lower than `threshold`, or `-1` if it is not found.

### `getPlaneAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): Plane`

Finds the first plane that has a distance to `mapCoordinate` lower than `threshold`, or `undefined` if it is not found.

### `getJointIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): int`

Finds the index of the first joint that has a distance to `mapCoordinate` lower than `threshold`, or `-1` if it is not found.

### `getJointAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): Joint`

Finds the first joint that has a distance to `mapCoordinate` lower than `threshold`, or `undefined` if it is not found.

### `getDiscIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}): int`

Finds the index of the first disc that includes `mapCoordinate`, or `-1` if it is not found.

### `getDiscAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}): Disc`

Finds the first disc that includes `mapCoordinate`, or `undefined` if it is not found.

### `getSpawnPointIndexAtMapCoord(roomState: RoomState, mapCoordinate: {x: number, y: number}, threshold: number): [spawnPointIndex: int, teamId: int]`

Finds the index of the first spawn point that has a distance to `mapCoordinate` lower than `threshold`. Returns `[spawnPointIndex, teamId]`, or `[-1, -1]` if it is not found. `teamId`: \[`1`: red team, `2`: blue team.\]
