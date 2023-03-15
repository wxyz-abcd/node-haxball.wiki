# Utils

This object consists of several helper utility functions for developers.

## `generateAuth(): Promise([authKey: string, authObj: Auth])`

Generates a new `player_auth_key` along with its companion auth object(`auhObj`) to be used as parameters to the function `Room.join`. We should store the auth key and use it later if we want to be recognized in Haxball rooms.

### Restrictions:
- Any internal error will result in a _rejected_ promise.

### Example:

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

## `authFromKey(authKey): Promise(Auth)`

Recreates the auth object from the given `authKey`. The object is only to be used as parameter to the function `Room.join`.

### Restrictions:
- Bad inputs or any internal error will result in a _rejected_ promise.

### Example:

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

## `getRoomList(): Promise(roomListArray: Array of RoomData)`

Connects to Haxball's backend server, retrieves the current room list and returns it.

### Example:

```js
Utils.getRoomList().then((list)=>{
  list.forEach((room)=>{
    console.log(room);
  });
});
```

## `numberToColor(number: int): string`

Returns the html color string (rgba representation) of the given `number`. This function is mostly intended to be used in renderers and map editors.

### Restrictions: 
- 0 <= `number` <= 16777215
- Bad inputs will return a bad string output.

### Example:

```js
function drawTextWithColor(canvas, x, y, text, color){
  var ctx = canvas.getContext("2d");
  ctx.fillStyle = Utils.numberToColor(color);
  ctx.fillText(text, x, y);
  return canvas;
}
```

## `colorToNumber(color: string): int`

Returns the number representation of the given html color string. (rgba representation) This function is mostly intended to be used in renderers and map editors.

### Restrictions: 
- 0 <= `number` <= 16777215
- Bad inputs will return `undefined`.
- Alpha value of the input color is not used. (The game engine currently assigns `255` to all alpha values by default.)

### Example:

```js
function createCustomSegment(x1, y1, x2, y2, curve, rgbColor){
  return room.roomData.createSegmentFromObj({
    v0: room.roomData.createVertex({x: x1, y: y1}),
    v1: room.roomData.createVertex({x: x2, y: y2}),
    curve: curve, 
    color: Utils.colorToNumber(rgbColor)
  });
}
```

## `keyState(dirX: int, dirY: int, kick: boolean): int`

Returns an integer key state value, only to be used with `Room.setKeyState`. 

### Restrictions: 
- `dirX` = one of \[`-1`:left, `0`:still, `1`:right\], 
- `dirY` = one of \[`-1`:up, `0`:still, `1`:down\], 
- Always returns an integer in the range \[0, 31\]

### Example:

```js
// This will be interpreted as pressing left direction key and kick key, and releasing all other keys.
room.setKeyState(Utils.keyState(-1, 0, true));
```

## `getGeo(): Promise(GeoLocation)`

Connects to Haxball's backend server, retrieves your locatin based on IP address using backend's geolocation API and returns it. The object is mostly to be used as parameter to the function `Room.join`.

### Restrictions: 
- Any error will result in an exception that we have to `catch`.

### Example:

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

## `getDefaultStadiums(): array of Stadium`

Returns the default stadium array.

## `exportStadium(stadium): string`

Generate and return text content from a `stadium` object that can be directly written in a .hbs file.

### Example:

```js
function exportDefaultStadium(index){
  var allDefaultStadiums = Utils.getDefaultStadiums();
  return Utils.exportStadium(allDefaultStadiums[index]);
}
```

## `parseStadium(textDataFromHbsFile: string, onError: Function): Stadium`

Parses text as a Stadium object and return it.

### Restrictions: 
- If any error occurs, the callback parameter `onError` is called and `undefined` is returned from the function.

### Example:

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
