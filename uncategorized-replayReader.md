# ReplayReader

This is a special structure that is returned from the function `Replay.read`.

## 1. Properties

  - `state`: An object containing all information about the current room state.
  - `gameState`: An object containing the game state information. Returns null if game is not active.
  - `currentPlayerId`: This is a read-only property that always returns -1. It is only added for compatibility with renderers. (And it is only used in the initialization code of renderers.)
  - `maxFrameNo`: Maximum frame number in the replay file.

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
  <summary><u>length(): number</u></summary>
  
  Returns the length of replay content.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> The length of replay content in milliseconds.
</details>

* <details>
  <summary><u>getTime(): number</u></summary>
  
  Returns the current time.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> The current time in milliseconds.
</details>

* <details>
  <summary><u>setTime(destinationTime: number): void</u></summary>
  
  Plays the replay until the `destinationTime` or end of replay is reached. Note that it may take some time to reach the destination time(especially if you are trying to rewind time), because the game state data is generated on the fly and not stored in memory. (It would probably use huge amounts of RAM.)

  <u>**Parameters:**</u> The desired time in milliseconds.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>getCurrentFrameNo(): number</u></summary>
  
  Returns the current frame number.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> The current frame number.
</details>

* <details>
  <summary><u>setCurrentFrameNo(destinationFrameNo: number): void</u></summary>
  
  Plays the replay until the `destinationFrameNo` or end of replay is reached. Note that it may take some time to reach the destination frame number(especially if you are trying to rewind time), because the game state data is generated on the fly and not stored in memory. (It would probably use huge amounts of RAM.)

  <u>**Parameters:**</u> The desired frame number.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>getSpeed(): number</u></summary>
  
  Returns the current speed coefficient of this replay reader object.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> The current speed coefficient of this replay reader object.
</details>

* <details>
  <summary><u>setSpeed(coefficient: number): void</u></summary>
  
  Changes the speed coefficient of this replay reader object.

  <u>**Parameters:**</u> 

  - `coefficient: number`: The desired speed coefficient. Must be a real number >=0. Meaning of possible value ranges is as follows:
    - value = 0 : stop replay.
    - 0 < value < 1 : slow-motion replay.
    - value = 1 : normal speed replay.
    - value > 1 : fast-motion replay.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>destroy(): void</u></summary>
  
  Releases the resources that are used by this object.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

## 3. Callbacks

* <details>
  <summary><u>onDestinationTimeReached(): void</u></summary>
  
  Called when the destination time or frame number has been reached, which only happens some time after a call to `setTime(destinationTime)` or `setCurrentFrameNo(destinationFrameNo)`.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>onEnd(): void</u></summary>
  
  Called when the end of replay data has been reached.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>
