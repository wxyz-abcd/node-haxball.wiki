# Renderer

This class defines a renderer object to be used inside a Haxball room. A renderer is a piece of code that often converts a given state object into an easily understandable image. For Haxball, this is the code that paints the game into a canvas. Different painting mechanisms might be implemented as different Renderers and directly used with the API.

## 1. Renderer.prototype

Defines these functions that has to exist in every plugin:

### 1.1. Renderer.prototype.defineMetadata(metadata)

This function is called internally inside the constructor of all renderers by default. The function body is empty by default. This means that the metadata values are not stored in Renderer objects by default, because they are not useful in a non-GUI node.js environment. If we want to make use of the metadata, we might override this behavior by overriding this method with this code:

```js
Renderer.prototype.defineMetadata = function(metadata){
  this.metadata = metadata;
};
```

Remember that this should be done _after_ initializing the API and _before_ initializing any renderers.

### 1.2. Renderer.prototype.defineVariable(variableObj)

This function defines a variable inside the renderer object that can be changed from outside. The default behavior of this function is as follows:

```js
Renderer.prototype.defineVariable = function(variableObj){
  return variableObj?.value;
};
```

If we want to make use of the metadata that we sent into this function; we can override this function, but have to be careful to always `return variableObj?.value;` in the end.

## 2. `constructor(metadata: object)`

Creates a new `Renderer` instance. 

### 2.1. `metadata`
Any information that we would want to show/update inside a GUI application about this renderer. This is not used by the API by default, but we can reprogram the Renderer's prototype to make use of this value if we want.

#### Example Renderer Definition:
We can define a custom renderer with the following code:

```js
function TestRenderer(API){
  const { Renderer } = API;
  Object.setPrototypeOf(this, Renderer.prototype);
  Renderer.call(this, {
    version: "0.1",
    author: "author",
    description: `This is a test renderer`
  });
  // Renderer codes here...
}
```

## 3. Callbacks

The API can work with the following callback functions inside a `Renderer` object.

### 3.1. `initialize(room: Room)`

If defined, called while creating or joining a room, or during a call to `Room.setRenderer`. We should write all custom initialization logic inside this callback function.

### 3.2. `finalize()`

If defined, called while leaving a room, or during a call to `Room.setRenderer`. We should write all custom finalization logic inside this callback function.

### 3.3. `render(extrapolatedRoomState: RoomState)`

This callback should always be defined, since this function holds the main purpose of the Renderer class. All rendering logic is supposed to reside inside this function. The default renderer code renders the given `extrapolatedRoomState` parameter using a canvas's Context2D object. The callback is used internally by the game engine with the `window.requestAnimationFrame` callback.

### 3.4. Common Callbacks

Renderers call all common callbacks by prepending `on` before the callback's name. As an example; if the common callback is `RoomPropertiesChange(props: object)`, it is called as `customData = onRoomPropertiesChange(props: object, customData: object)` here. 

We have to select the callbacks that we want to use and prepend `on` to their name while defining them in our renderer. All of these callbacks may also take an extra `customData` parameter that is passed from the previously called callback and may also return a new customData object to the next callback in the callback queue. This is done to be able to better communicate between API components. 

NOTE: Renderer classes do not use modifier callbacks. If you need them, define them inside a RoomConfig or a Plugin instead.

You can see the complete list of common callbacks [[here|commonEventCallbacks]].
