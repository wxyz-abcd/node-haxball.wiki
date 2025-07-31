# StreamWatcherRoom

This is not an instance of a class, but a custom object generated on the fly, with the following keys:

## 1. Properties

- `state: RoomState`: An object containing all information about the current room state. Note that this object also has all of the functions explained below in section: `sandbox mode functions`. (It only has `copy()` instead of `takeSnapshot()`.)
- `gameState: GameState | null`: The original object that holds the game state information. Returns null if game is not active.
- `currentPlayerId: int` : This is a read-only property that always returns 0. It is only added for compatibility with renderers. (And it is only used in the initialization code of renderers.)
- `speed: number` : The current speed of the simulation.
- `currentFrameNo: int`: The current frame number of the room state that you are currently observing.
- `maxFrameNo: int`: The original current frame number of the room where the game is actually being played.

## 2. Functions

* <details>
  <summary><u>extrapolate(milliseconds: int): void</u></summary>

  Extrapolates the whole room state for `milliseconds` milliseconds, and stores all results in each extrapolated objects' `ext` key.
  NOTE: This function is currently only symbolic.

  <u>**Parameters:**</u>

  - `milliseconds: int`: The extrapolation time in milliseconds. Default limits: `-200` <= `milliseconds` <= `200`.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>readStream(reader: Impl.Stream.Reader): void</u></summary>
  
  A callback that reads the data stream for "interval" streaming mode.

  <u>**Parameters:**</u> 

  - `reader: Impl.Stream.Reader`: The stream reader instance.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>readImmediateStream(reader: Impl.Stream.Reader): void</u></summary>
  
  A callback that reads the data stream for "immediate" streaming mode.

  <u>**Parameters:**</u> 

  - `reader: Impl.Stream.Reader`: The stream reader instance.

  <u>**Return value:**</u> void.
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
  <summary><u>destroy(): void</u></summary>

  Frees the resources that are used by this object.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>
