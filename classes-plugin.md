# Plugin

This class defines a Plugin object to be used inside a Haxball room. A Plugin is a piece of code that can be activated/deactivated and, when activated, enchances the current capabilities of the software or does some specific/extra tasks while still being capable of the software's original functionalities.

## 1. `Plugin.prototype`

Defines these functions that has to exist in every Plugin:

* <details>
  <summary><u>Plugin.prototype.defineMetadata(metadata: object): void</u></summary>
  
  This function is called internally inside the constructor of all Plugins by default. The function body is empty by default. This means that the `metadata` values are not stored in Plugin objects by default, because they are not useful in a non-GUI node.js environment. If we want to make use of the `metadata`, we might override this behavior by overriding this method. Remember that this should be done _after_ initializing the API and _before_ initializing any Plugins.

  <u>**Parameters:**</u>

  - `metadata: object`: An object that holds some metadata values. This value might depend on what you want to do with this API. The examples in the GitHub repo are intended to be shown in a web application GUI that can be accessed by anyone. Therefore, they use the following structure for this object:
    - `name: string`: Name of the RoomConfig that will be displayed on the GUI.
    - `version: number`: The current version number of this RoomConfig.
    - `author: string`: The author of this RoomConfig.
    - `description: string`: A detailed description of this RoomConfig.
    - `allowFlags: int`: This value defines whether it is possible to use this RoomConfig while hosting or joining (or both) a room. 

  <u>**Return value:**</u> None.

  <u>**Default definition (in node.js):**</u>
  ```js
  Plugin.prototype.defineMetadata = function(metadata){};
  ```

  <u>**Example (default) definition (in a complex website):**</u>
  ```js
  Plugin.prototype.defineMetadata = function(metadata){
    this.metadata = metadata;
  };
  ```
</details>

* <details>
  <summary><u>Plugin.prototype.defineVariable(variableObj: object): object</u></summary>
  
  This function defines a variable inside the Plugin object that can be changed from outside. The default behavior of this function is as follows:
  ```js
  function defineVariable(x){
    return x?.value;
  };
  ```
  If we want to make use of the metadata that we sent into this function; we can override this function, but have to be careful to always `return variableObj?.value;` in the end.

  <u>**Parameters:**</u>

  - `variableObj: object`: An object that holds some metadata values along with the variable's value. This object might depend on what you want to do with this API. The examples in the GitHub repo are intended to be shown in a web application GUI that can be accessed by anyone. Therefore, the following structure is used for this object:
    - `name: string`: Name of the variable that will be displayed on the GUI.
    - `type: int`: Type of this variable. 
    - `value: object`: The default/initial value of this variable.
    - `description: string`: A detailed description of this variable.
    - `range: object`: The possible range of this variable's value. Should only be applied to numbers(literally) and maybe strings(for min and max length of the string).
      - `min: number`: The minimum value for this variable.
      - `max: number`: The maximum value for this variable.
      - `step: number`: The step increment/decrement for this variable. (for easy increment/decrement via a spinbox)

  <u>**NOTE:**</u>
  This function is called internally inside the constructor of all Plugins just once by default to create the boolean variable `active` using the below code:

  ```js
  this.active = this.defineVariable({
    name: "active",
    description: "Whether this plugin is active or not.", 
    type: VariableType.Boolean,
    value: active
  });
  ```

  <u>**Return value:**</u> The initial value of this variable.

  <u>**Default definition (in node.js):**</u>
  ```js
  Plugin.prototype.defineVariable = function(variableObj){
    return variableObj?.value;
  };
  ```

  <u>**Example (default) definition (in a complex website):**</u>
  ```js
  Plugin.prototype.defineMetadata = function(metadata){
    //...do other stuff...
    this.variables = {}; // define an object that will hold all variable details inside all Plugins.
  };
  Plugin.prototype.defineVariable = function(variable){
    //...do other stuff...
    this.variables[variable.name] = { // store all variable details inside all Plugins, so that you can show them later in your GUI application if you want to.
      type: variable.type, 
      value: variable.value,
      range: variable.range, 
      description: variable.description
    };
    //...do other stuff...
    return variable.value; // Do not forget to return this value.
  };
  ```
</details>

## 2. `constructor(name: string, active: boolean, metadata: object)`

Creates a new `Plugin` instance. 

- `name: string`: Name of the Plugin. Every Plugin should have a unique name, since they can be accessed directly by their names from inside a `Room` object. 
- `active: boolean`: Activation status of the Plugin. If this is true, the Plugin is automatically activated just after initialization, while a `Room` object is being created. 
- `metadata`: Any information that we would want to show/update inside a GUI application about this Plugin. This is not used by the API by default, but we can reprogram the Plugin's prototype to make use of this value if we want.

<u>**Example Plugin definition:**</u>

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

## 3. Properties

- `name: string`: Name of the Plugin. Should be unique and constant.
- `active: boolean`: Activation status of the Plugin. We should use `Room.setPluginActive(plugin, value)` if we need to change this value later.

## 4. Callbacks

The API can work with the following callback functions inside a `Plugin` object.

* <details>
  <summary><u>initialize(room: Room): void</u></summary>

  If defined, called while creating or joining a room, or during a call to `Room.updatePlugin`. You should write all custom initialization logic inside this callback function.

  <u>**Parameters:**</u>
  
  - `room: Room`: The current room instance. Store this object to access its functions from the callbacks later.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>finalize(): void</u></summary>

  If defined, called while leaving a room, or during a call to `Room.updatePlugin`. We should write all custom finalization logic inside this callback function.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>Common Callbacks</u></summary>

  A Plugin calls all common callbacks by prepending `on` before the callback's name. As an example; if the common callback is `RoomPropertiesChange(props: object)`, it is called as `customData = onRoomPropertiesChange(props: object, customData: object)` here. 

  We have to select the callbacks that we want to use and prepend `on` to their name while defining them in our Plugin. All of these callbacks may also take an extra `customData` parameter that is passed from the previously called callback and may also return a new customData object to the next callback in the callback queue. This is done to be able to better communicate between API components. 

  <u>**NOTE:**</u> To use the modifier callbacks(except `onOperationReceived`, which is just like the other callbacks) in Plugin classes, we do not prepend `on`, we directly define them inside Plugin classes.

  <u>**Example:**</u>
  Here is how we can write the code to add a `RoomPropertiesChange` callback to our Plugin:

  ```js
  this.onRoomPropertiesChange = function(props, customData){
    // callback code here...
    // return customData; // you can return whatever you want here
  }
  ```

  You can see the complete list of common callbacks [[here|uncategorized/commonEventCallbacks]].
</details>
