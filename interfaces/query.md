# Query

This object only has static functions designed to query map features. Currently, the game should be active while using these functions. 

* <details>
  <summary><u>getVertexIndexAtMapCoord(roomState: RoomState, point: Point, threshold: number): int</u></summary>

  Finds the index of the first Vertex that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> Index of the found Vertex, or `-1` if it is not found.
</details>

* <details>
  <summary><u>getVertexAtMapCoord(roomState: RoomState, point: Point, threshold: number): Vertex</u></summary>

  Finds the first Vertex that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Vertex, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getSegmentIndexAtMapCoord(roomState: RoomState, point: Point, threshold: number): int</u></summary>

  Finds the index of the first Segment that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> Index of the found Segment, or `-1` if it is not found.
</details>

* <details>
  <summary><u>getSegmentAtMapCoord(roomState: RoomState, point: Point, threshold: number): Segment</u></summary>

  Finds the first Segment that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Segment, or `-1` if it is not found.
</details>

* <details>
  <summary><u>getGoalIndexAtMapCoord(roomState: RoomState, point: Point, threshold: number): int</u></summary>

  Finds the first Goal that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Goal, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getGoalAtMapCoord(roomState: RoomState, point: Point, threshold: number): Goal</u></summary>

  Finds the first Goal that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Goal, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getPlaneIndexAtMapCoord(roomState: RoomState, point: Point, threshold: number): int</u></summary>

  Finds the first Plane that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Plane, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getPlaneAtMapCoord(roomState: RoomState, point: Point, threshold: number): Plane</u></summary>

  Finds the first Plane that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Plane, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getJointIndexAtMapCoord(roomState: RoomState, point: Point, threshold: number): int</u></summary>

  Finds the first Joint that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Joint, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getJointAtMapCoord(roomState: RoomState, point: Point, threshold: number): Joint</u></summary>

  Finds the first Joint that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Joint, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getDiscIndexAtMapCoord(roomState: RoomState, point: Point): int</u></summary>

  Finds the index of the first Disc that includes any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> Index of the found Disc, or `-1` if it is not found.
</details>

* <details>
  <summary><u>getDiscAtMapCoord(roomState: RoomState, point: Point): Disc</u></summary>

  Finds the first Disc that includes any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found Disc, or `undefined` if it is not found.
</details>

* <details>
  <summary><u>getSpawnPointIndexAtMapCoord(roomState: RoomState, point: Point, threshold: number): [spawnPointIndex: int, teamId: int]</u></summary>

  Finds the first spawn point that is near enough to any given point.

  <u>**Parameters:**</u>

  - `roomState: RoomState`: The state object to be queried. This object must come from inside a Room object. There are two ways of obtaining it:
    - Normal room state: `room.state`.
    - Extrapolated room state: `room.stateExt`.
  - `point: Point`: The point's coordinates. This is an object that should have the following keys:
    - `x: number`: The x coordinate.
    - `y: number`: The y coordinate.
    The coordinates should be converted into Haxball's coordinate system before being used here. You can use `transformPixelCoordToMapCoord(x, y)` and `transformMapCoordToPixelCoord(x, y)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.
  - `threshold: number`: The maximum allowed distance to the point. The unit is not in pixels, but in Haxball's units. You can use `transformPixelDistanceToMapDistance(distance)` and `transformMapDistanceToPixelDistance(distance)` functions defined in both DefaultRenderer and SandboxRenderer for transformations between Haxball's and browser's coordinate systems.

  <u>**Return value:**</u> The found spawn point's index and team id, or `[-1, -1]` if it is not found.
</details>
