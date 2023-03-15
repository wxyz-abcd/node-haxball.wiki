# Plugin

This class defines a plugin object to be used inside a Haxball room. A plugin is a piece of code that can be activated/deactivated and, when activated, enchances the current capabilities of the software or does some specific/extra tasks while still being capable of the software's original functionalities.

## 1. Plugin.prototype

Defines these functions that has to exist in every plugin:

### 1.1. Plugin.prototype.defineMetadata(metadata)

This function is called internally inside the constructor of all plugins by default. The function body is empty by default. This means that the metadata values are not stored in Plugin objects by default, because they are not useful in a non-GUI node.js environment. If we want to make use of the metadata, we might override this behavior by overriding this method with this code:

```js
Plugin.prototype.defineMetadata = function(metadata){
  this.metadata = metadata;
};
```

Remember that this should be done _after_ initializing the API and _before_ initializing any plugins.

### 1.2. Plugin.prototype.defineVariable(variableObj)

This function defines a variable inside the plugin object that can be changed from outside. This function is called internally inside the constructor of all plugins just once by default to create the boolean variable `active` using the below code:

```js
this.active = this.defineVariable({
  name: "active",
  description: "Whether this plugin is active or not.", 
  type: VariableType.Boolean,
  value: active
});
```

The default behavior of this function is as follows:

```js
Plugin.prototype.defineVariable = function(variableObj){
  return variableObj?.value;
};
```

If we want to make use of the metadata that we sent into this function; we can override this function, but have to be careful to always `return variableObj?.value;` in the end.

## 2. Properties

### 2.1. `name`
Name of the plugin. Should be unique and constant.

### 2.2. `active`
Activation status of the plugin. We should use `Room.setPluginActive(plugin, value)` if we need to change this value.

## 3. `constructor(name: string, active: boolean, metadata: object)`

Creates a new `Plugin` instance. 

### 3.1. `name`
Name of the plugin. Every plugin should have a unique name, since they can be accessed directly by their names from inside a `Room` object. 

### 3.2. `active`
Activation status of the plugin. If this is true, the plugin is automatically activated just after initialization, while a `Room` object is being created. 

### 3.3. `metadata`
Any information that we would want to show/update inside a GUI application about this plugin. This is not used by the API by default, but we can reprogram the Plugin's prototype to make use of this value if we want.

#### Example Plugin Definition:
We can define a custom plugin with the following code:

```js
function TestPlugin(API){
  const { Plugin, AllowFlags } = API;
  Object.setPrototypeOf(this, Plugin.prototype);
  Plugin.call(this, "template", true, {
    version: "0.1",
    author: "author",
    description: `This is a test plugin`,
    allowFlags: AllowFlags.CreateRoom|AllowFlags.JoinRoom
  });
  // Plugin codes here...
}
```

## 4. Callbacks

The API can work with the following callback functions inside a `Plugin` object.

### 4.1. `initialize(room: Room)`

If defined, called while creating or joining a room, or during a call to `Room.updatePlugin`. We should write all custom initialization logic inside this callback function.

### 4.2. `finalize()`

If defined, called while leaving a room, or during a call to `Room.updatePlugin`. We should write all custom finalization logic inside this callback function.

### 4.3. Common Callbacks

Plugins call all common callbacks by prepending `on` before the callback's name. As an example; if the common callback is `RoomPropertiesChange(props: object)`, it is called as `customData = onRoomPropertiesChange(props: object, customData: object)` here. 

We have to select the callbacks that we want to use and prepend `on` to their name while defining them in our plugin. All of these callbacks may also take an extra `customData` parameter that is passed from the previously called callback and may also return a new customData object to the next callback in the callback queue. This is done to be able to better communicate between API components. 

NOTE: For only modifier callbacks; we do not prepend `on`, we directly define them inside Plugin classes. 

You can see the complete list of common callbacks [[here|commonEventCallbacks]].
