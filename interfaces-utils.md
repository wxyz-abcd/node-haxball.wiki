# Utils

This object consists of several helper utility functions for developers.

## 1. Functions

* <details>
  <summary><u>generateAuth(): Promise([authKey: string, authObj: Auth])</u></summary>

  Generates a new `player_auth_key` along with its companion auth object(`auhObj`) to be used as parameters to the function `Room.join`. We should store the auth key and use it later if we want to be recognized in Haxball rooms. Any internal error will result in a _rejected_ promise.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> Promise([authKey: string, authObj: Auth]).

  <u>**Example:**</u>

  ```js
  function joinRoomWithNewAuth(roomId, playerName, playerAvatar){
    Utils.generateAuth().then(([authKey, authObj])=>{
      Room.join({
        id: roomId,
      }, {
        storage: {
          player_name: playerName,
          avatar: playerAvatar,
          player_auth_key: authKey,
          // ...
        }, 
        authObj: authObj,
        /*
        ...
        other parameters here
        ...
        */
      });
    }
  }
  ```
</details>

* <details>
  <summary><u>authFromKey(authKey: string): Promise(Auth)</u></summary>

  Recreates the auth object from the given `authKey`. The returned object is only to be used as parameter to the function `Room.join`.

  - Bad inputs or any internal error will result in a _rejected_ promise.

  <u>**Parameters:**</u>

  - `authKey: string`: A simplified string that represents an auth object.

  <u>**Return value:**</u> The Auth object that was generated from the given `authKey`.

  <u>**Example:**</u>

  ```js
  function joinRoomWithOldAuth(roomId, authKey, playerName, playerAvatar){
    Utils.authFromKey(authKey).then((authObj)=>{
      Room.join({
        id: roomId,
      }, {
        storage: {
          player_name: playerName,
          avatar: playerAvatar,
          player_auth_key: authKey,
          // ...
        }, 
        authObj: authObj,
        /*
        ...
        other parameters here
        ...
        */
      });
    }, (error)=>{
      console.error("Wrong auth key.");
    });
  }
  ```
</details>

* <details>
  <summary><u>getRoomList(): Promise(roomListArray: RoomData[])</u></summary>

  Connects to Haxball's backend server, retrieves the current room list and returns it.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> A promise that returns the current list of open rooms returned from the Haxball's backend server.

  <u>**Example:**</u>

  ```js
  Utils.getRoomList().then((list)=>{
    list.forEach((room)=>{
      console.log(room);
    });
  });
  ```
</details>

* <details>
  <summary><u>calculateAllRoomDistances(geo: GeoLocation, roomList: RoomData[]): void</u></summary>

  Calculates the distances to the given GeoLocation `geo` of all rooms in given `roomList` and stores them inside each room's `dist` property.

  <u>**Parameters:**</u>

  - `geo: GeoLocation`: The location to calculate the distances to.
  - `roomList: RoomData[]`: The room list to update.

  <u>**Return value:**</u> void.

  <u>**Example:**</u>

  ```js
  function getRoomListSortedByDistanceToGeoLocation(geoLocation){
    return Utils.getRoomList().then((list)=>{
      calculateAllRoomDistances(geoLocation, list);
      list.sort((a, b) => (a.dist - b.dist));
      return list;
    });
  }
  ```
</details>

* <details>
  <summary><u>numberToColor(number: int): string</u></summary>

  Returns the html color string (rgba representation) of the given `number`. This function is mostly intended to be used in renderers and map editors. Bad inputs will return a bad string output.

  <u>**Parameters:**</u>

  - `number: int`: A number in the range [0, 16777215].

  <u>**Return value:**</u> The rgba representation of the color that was generated from the given `number`.

  <u>**Example:**</u>

  ```js
  function drawTextWithColor(canvas, x, y, text, color){
    var ctx = canvas.getContext("2d");
    ctx.fillStyle = Utils.numberToColor(color);
    ctx.fillText(text, x, y);
    return canvas;
  }
  ```
</details>

* <details>
  <summary><u>colorToNumber(color: string): int</u></summary>

  Returns the number representation of the given html color string. (rgba representation) This function is mostly intended to be used in renderers and map editors.
  
  - Bad inputs will return `undefined`.
  - Alpha value of the input color is not used. (The game engine currently assigns `255` to all alpha values by default.)

  <u>**Parameters:**</u>

  - `color: string`: The rgba representation of a color.

  <u>**Return value:**</u> An integer that represents the given `color`.

  <u>**Example:**</u>

  ```js
  function createCustomSegment(x1, y1, x2, y2, curve, rgbColor){
    return room.state.createSegmentFromObj({
      v0: room.state.createVertex({x: x1, y: y1}),
      v1: room.state.createVertex({x: x2, y: y2}),
      curve: curve, 
      color: Utils.colorToNumber(rgbColor)
    });
  }
  ```
</details>

* <details>
  <summary><u>keyState(dirX: int, dirY: int, kick: boolean): int</u></summary>

  Returns an integer key state value, only to be used with `Room.setKeyState`. 

  <u>**Parameters:**</u>

  - `dirX: int`: Desired x direction. One of \[`-1`:left, `0`:still, `1`:right\].
  - `dirY: int`: Desired y direction. One of \[`-1`:up, `0`:still, `1`:down\].
  - `kick: boolean`: Desired pressed state of the kick button.

  <u>**Return value:**</u> An integer in the range \[0, 31\].

  <u>**Example:**</u>

  ```js
  // This will be interpreted as pressing left direction key and kick key, and releasing all other keys.
  room.setKeyState(Utils.keyState(-1, 0, true));
  ```
</details>

* <details>
  <summary><u>reverseKeyState(state: int): object</u></summary>

  Returns the explanation of the given key state.

  <u>**Parameters:**</u>

  - `state: int`: An integer in the range \[0, 31\].
  
  <u>**Return value:**</u> 

  An object that has the following keys:
    - `dirX: int`: X direction. One of \[`-1`:left, `0`:still, `1`:right\].
    - `dirY: int`: Y direction. One of \[`-1`:up, `0`:still, `1`:down\].
    - `kick: boolean`: State of the kick button.

  <u>**Example:**</u>

  ```js
  console.log(Utils.reverseKeyState(3));
  ```
</details>

* <details>
  <summary><u>runAfterGameTick(state: int): object</u></summary>

  Runs a `callback` function after `ticks` game ticks.

  <u>**Parameters:**</u>

  - `callback: Function<void>`: The function to run.
  - `ticks: int`: Number of ticks to wait before running the callback function. Defaults to `1`.
  
  <u>**Return value:**</u> void.

  <u>**Example:**</u>

  ```js
  Utils.runAfterGameTick(()=>{
    console.log("This code will run after 3 game ticks.");
  }, 3);
  ```
</details>

* <details>
  <summary><u>getGeo(): Promise(GeoLocation)</u></summary>

  Connects to Haxball's backend server, retrieves your location based on IP address using backend's geolocation API and returns it.

  - Might throw errors.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> A promise that returns a GeoLocation object that has your location data retrieved from the backend server.

  <u>**Example:**</u>

  ```js
  function joinRoomWithNewAuthAndBackendGeo(roomId, playerName, playerAvatar){
    Utils.getGeo().then((geo)=>{
      Utils.generateAuth().then(([authKey, authObj])=>{
        Room.join({
          id: roomId,
        }, {
          storage: {
            player_name: playerName,
            avatar: playerAvatar,
            player_auth_key: authKey,
            geo: geo,
            // ...
          }, 
          authObj: authObj,
          /*
          ...
          other parameters here
          ...
          */
        });
      }
    }).catch((ex)=>{
      console.error("Error:", ex);
    });
  }
  ```
</details>

* <details>
  <summary><u>getDefaultStadiums(): Stadium[]</u></summary>

  Returns the default stadium array.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> All of the default stadiums as an array.
</details>

* <details>
  <summary><u>exportStadium(stadium: Stadium): string</u></summary>

  Generate and return text content from a `stadium` object that can be directly written in a .hbs file.

  <u>**Return value:**</u> string.

  <u>**Example:**</u>

  ```js
  function exportDefaultStadium(index){
    var allDefaultStadiums = Utils.getDefaultStadiums();
    return Utils.exportStadium(allDefaultStadiums[index]);
  }
  ```
</details>

* <details>
  <summary><u>parseStadium(textDataFromHbsFile: string, onError: Function): Stadium | undefined</u></summary>

  Parses a string as a Stadium object. 
  
  <u>**Parameters:**</u>

  `textDataFromHbsFile: string`: The string representation of a `Stadium` object.
  `onError: Function`: A callback that is called if any error occurs.

  <u>**Return value:**</u> The generated `Stadium` object, or `undefined` if an error occurs.

  <u>**Example:**</u>

  ```js
  function changeStadium(room, fileObj){
    var fr = new FileReader();
    fr.onload = function () {
      var stadium = Utils.parseStadium(fr.result, console.warn);
      if (!stadium)
        return;
      room.setCurrentStadium(stadium);
    };
    fr.readAsText(fileObj);
  }
  ```
</details>

* <details>
  <summary><u>stadiumChecksum(stadium: Stadium): string | null</u></summary>

  Returns the checksum for the given stadium.

  <u>**Parameters:**</u>

  - `stadium: Stadium`: The stadium object whose checksum is to be calculated.

  <u>**Return value:**</u> The checksum string of the given `stadium`, or `null` for default stadiums.
</details>

* <details>
  <summary><u>geoFromJSON(json: object): GeoLocation</u></summary>

  Creates and returns a `GeoLocation` object from a json object.

  <u>**Parameters:**</u>

  - `json: object`: An object that has the following keys:
    - `lat`: Latitude value.
    - `lon`: Longitude value.
    - `flag`: Country code.

  <u>**Return value:**</u> A `GeoLocation` object.
</details>

* <details>
  <summary><u>geoFromString(jsonStr: string): GeoLocation</u></summary>

  Creates and returns a `GeoLocation` object from a stringified json object.

  <u>**Parameters:**</u>

  - `jsonStr: string`: _Stringified version_ of an object that has the following keys:
    - `lat`: Latitude value.
    - `lon`: Longitude value.
    - `flag`: Country code.

  <u>**Return value:**</u> A `GeoLocation` object.
</details>
