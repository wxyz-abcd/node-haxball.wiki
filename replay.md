# Replay

This object currently consists of only one function about replay data. You can also look at `examples/api_structure/replayReader.js` for all supported callbacks and example usage.

## `read(data: Uint8Array, callbacks: object, options?: object): object`

Creates and returns a non-blocking replay reader object. 

### Parameters:

  - `data`: Must be an Uint8Array containing the contents of a .hbr file. 
  (Currently, only version 3 is supported.)

  - `callbacks`: An object that may have all callbacks defined in sections `2`, `3.1` and `4` of our event callbacks [[documentation|commonEventCallbacks]]. In addition, it is possible to use a render callback that has the same signature as defined in section `3.3` of our `Renderer` [[documentation|renderer]].

  - `options`: An object that may contain the following keys:
    - `requestAnimationFrame`: Override function for `requestAnimationFrame`. (`null` = use library's default `requestAnimationFrame`.)
    - `cancelAnimationFrame`: Override function for `cancelAnimationFrame`. (`null` = use library's default `cancelAnimationFrame`.)
    - `fps_limit`: Any positive number that will be used as the fps limit. (`null` = no limit)

### Restrictions:

- Any internal error will be thrown and should be caught using a try-catch block.

### Returns:

The returned object has the following structure:

- properties:
  - `state`: An object containing all information about the current room state.
  - `gameState`: An object containing the game state information. Returns null if game is not active.
  - `currentPlayerId`: This is a read-only property that always returns -1. It is only added for compatibility with renderers. (And it is only used in the initialization code of renderers.)
- functions:
  - `length()`: Returns the length of replay content in milliseconds.
  - `getTime()`: Returns the current time in milliseconds.
  - `setTime(destinationTime)`: Plays the replay until the `destinationTime`(in milliseconds) or end of replay is reached. Note that it may take some time to reach the destination time(especially if you are trying to rewind time), because the game state data is generated on the fly and not stored in memory. (It would probably use huge amounts of RAM.)
  - `getSpeed()`: Returns the current speed of playing the replay.
  - `setSpeed(coefficient)`: Changes the speed of playing the replay. `coefficient` must be a real number >=0. 
    - `coefficient` = 0 : stop replay.
    - 0 < `coefficient` < 1 : slow-motion replay.
    - `coefficient` = 1 : normal speed replay.
    - `coefficient` > 1 : fast-motion replay.
  - `destroy()`: Releases the resources that are used by this object.
- callbacks:
  - `onDestinationTimeReached()`: Destination time has been reached. Runs after a call to `setTime(destinationTime)`.
  - `onEnd()`: The end of replay data has been reached.

### Example:

```js
try{
  var replayReader = Replay.read(data, {
    onPlayerChat: (id, message) => {
      console.log(id + " : " + message);
    },
    onPlayerTeamChange: (id, teamId, byId) => {
      console.log(id + " was moved to " + teamId + " by " + byId);
    }
  });
  replayReader.onEnd = ()=>{ // the end of replay data is reached.
    replayReader.destroy(); // release the resources
  };
  replayReader.setSpeed(1); // start playing
}
catch(error){ // this is of type HBError
  console.log(error.toString()); // you have to use .toString() to convert it into a message
}
```
