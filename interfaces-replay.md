# Replay

This object consists of functions related to replay files.

* <details>
  <summary><u>read(data: Uint8Array, callbacks: object, options?: object): ReplayReader</u></summary>

  Creates and returns a non-blocking replay reader object. You can look at <a href="https://github.com/wxyz-abcd/node-haxball/blob/main/examples/api_structure/replayReader.js">examples/api_structure/replayReader.js</a> for all supported callbacks and example usage.

  <u>**Parameters:**</u>

  - `data`: Must be an Uint8Array containing the binary contents of a .hbr file. (Currently, only version 3 is supported.)
  - `callbacks`: An object that may have all callbacks defined in sections `2`, `3.1` and `4` of our event callbacks [[documentation|uncategorized/commonEventCallbacks]]. In addition, it is possible to use a render callback that has the same signature as defined in section `3` of our `Renderer` [[documentation|classes/renderer]].
  - `options`: An object that may contain the following keys:
    - `requestAnimationFrame`: Override function for `requestAnimationFrame`. (`null` = use library's default `requestAnimationFrame`.)
    - `cancelAnimationFrame`: Override function for `cancelAnimationFrame`. (`null` = use library's default `cancelAnimationFrame`.)
    - `fps_limit`: Any positive number that will be used as the fps limit. (`null` = no limit)

  <u>**Caution:**</u> Any internal error will be thrown and should be caught using a try-catch block.

  <u>**Return value:**</u> An instance of the [[(ReplayReader)|uncategorized/replayReader]] structure.

  <u>**Example:**</u>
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
    console.log(error.toString()); // you have to use .toString() to convert it into a readable string
  }
  ```
</details>

* <details>
  <summary><u>readAll(data: Uint8Array): ReplayData</u></summary>

  Reads all of the given binary replay data into a new `ReplayData` structure and returns it.

  <u>**Parameters:**</u>

  - `data`: Must be an Uint8Array containing the binary contents of a .hbr file. (Currently, only version 3 is supported.)

  <u>**Caution:**</u> Any internal error will be thrown and should be caught using a try-catch block.

  <u>**Return value:**</u> An instance of the [[(ReplayData)|uncategorized/replayData]] structure.

  <u>**Example:**</u>
  ```js
  try{
    var replayData = Replay.readAll(data);
    // ...
    // Do something with the replay data.
  }
  catch(error){ // this is of type HBError
    console.log(error.toString()); // you have to use .toString() to convert it into a readable string
  }
  ```
</details>

* <details>
  <summary><u>writeAll(data: ReplayData): Uint8Array</u></summary>

  Writes the contents of a `ReplayData` structure into a new `Uint8Array` and returns it.

  <u>**Parameters:**</u>

  - `data`: Must be an instance of the [[(ReplayData)|uncategorized/replayData]] structure.

  <u>**Caution:**</u> Any internal error will be thrown and should be caught using a try-catch block.

  <u>**Return value:**</u> A new Uint8Array that contains the binary representation of the given ReplayData instance.

  <u>**Example:**</u>
  ```js
  try{
    var data = Replay.readAll(replayData);
    // ...
    // Do something with the data.
  }
  catch(error){ // this is of type HBError
    console.log(error.toString()); // you have to use .toString() to convert it into a readable string
  }
  ```

* <details>
  <summary><u>[[(ReplayData)|uncategorized/replayData]]</u></summary>
</details>
