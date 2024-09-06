# RoomConfig

This class defines a RoomConfig object to be used inside Haxball rooms. A RoomConfig is the backbone of all Haxball bots. Every room has an internal (and initially empty) RoomConfig object built inside.

## 0. Static Properties:

- `RoomConfig.addonType`: This will always return the value of `AddonType.RoomConfig`. This value can be useful for checks while importing addons from files etc. Example workflow of importing addons:

  1- Read the file contents.
  2- Execute it and expect a function as the result.
  3- Execute the function with the `new` keyword and get an instance of the addon.
  4- Check `addonInstance.__proto__.constructor.addonType` value to see whether the type of addon is correct.
  5- Store the object somewhere and use it when you are creating/joining a room.

## 1. `RoomConfig.prototype`

Defines these functions that has to exist in every RoomConfig:

* <details>
  <summary><u>RoomConfig.prototype.defineMetadata(metadata: object): void</u></summary>
  
  This function is called internally inside the constructor of all RoomConfigs by default. The function body is empty by default. This means that the `metadata` values are not stored in RoomConfig objects by default, because they are not useful in a non-GUI node.js environment. If we want to make use of the `metadata`, we might override this behavior by overriding this method. Remember that this should be done _after_ initializing the API and _before_ initializing any RoomConfigs.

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
  RoomConfig.prototype.defineMetadata = function(metadata){};
  ```

  <u>**Example (default) definition (in a complex website):**</u>
  ```js
  RoomConfig.prototype.defineMetadata = function(metadata){
    this.metadata = metadata;
  };
  ```
</details>

* <details>
  <summary><u>RoomConfig.prototype.setVariableGUIProps(varName: string, ...vals: ({name: string, value: any})[]): void</u></summary>
  
  This function might be used to modify some GUI properties regarding a specific variable called `varName`. The function body is empty by default, since we do not have a GUI in a non-GUI node.js environment. All other parameters after the first parameter should be structured as `{name: propName, value: propValue}`. Here, each property named `propName` is requested to set its new value to `propValue`. For example; in a GUI environment, `setVariableGUIProps("testVariable", {name: "visible", value: false})` could make the `testVariable` disappear from the GUI.

  <u>**Parameters:**</u>

  - `varName: string`: The name of the variable whose GUI properties are desired to be modified.
  - `...vals: ({name: string, value: any})[]`: The property name/value pairs.

  <u>**Return value:**</u> None.
</details>

* <details>
  <summary><u>RoomConfig.prototype.defineVariable(variableObj: Variable): void</u></summary>
  
  This function defines a variable inside the Addon object that can be changed 
  from outside. If we want to make use of the metadata that we sent into this 
  function, we can override this function. Only name and value fields are used
  by the default implementation. The implementation also depends on the API's
  global `config.noVariableValueChangeEvent` variable.
   
  <u>**Parameters:**</u>

  - `variableObj: Variable`: An object that might hold some metadata values along with the variable's 
  name and value. This object might depend on what you want to do with this API. The examples 
  in the GitHub repo are intended to be shown in a web application GUI that can be accessed by 
  anyone. Therefore, the following structure is used for this object:
    - `name: string`: Name of the variable.
    - `value: any`: The default/initial value of this variable.
    - `type: VariableType`: Type of this variable. (omittable)
    - `description: string`: A detailed description of this variable. (omittable)
    - `range: object`: The possible range of this variable's value. Should only be applied to numbers(literally) and maybe strings(for min and max length of the string). (omittable)
      - `min: number`: The minimum value for this variable. (omittable)
      - `max: number`: The maximum value for this variable. (omittable)
      - `step: number`: The step increment/decrement for this variable. (for easy increment/decrement via a spinbox) (omittable)

  <u>**Return value:**</u> The initial value of this variable.

  <u>**Example (default) definition (in a complex website):**</u>
  ```js
  RoomConfig.prototype.defineMetadata = function(metadata){
    //...do other stuff...
    this.variables = {}; // define an object that will hold all variable details inside all RoomConfigs.
  };
  var originalDefineVariable = RoomConfig.prototype.defineVariable;
  RoomConfig.prototype.defineVariable = function(variable){
    //...do other stuff...
    originalDefineVariable(variable);
    this.variables[variable.name] = { // store all variable details inside all RoomConfigs, so that you can show them later in your GUI application if you want to.
      type: variable.type, 
      range: variable.range, 
      description: variable.description
    };
    //...do other stuff...
  };
  ```
</details>

## 2. `constructor(metadata: object): void`

Creates a new `RoomConfig` instance. 

- `metadata: object`: Any information that we would want to show/update inside a GUI application about this RoomConfig. This is not used by the API by default, but we can reprogram the RoomConfig's prototype to make use of this value if we want. (For instructions, see section 1.)

<u>**Example RoomConfig definition:**</u>

```js
// If you are using require.js library or in node.js, 
// API might also be defined via var API = require("node-haxball");
function TestRoomConfig(API){ 
  const { RoomConfig } = API;
  Object.setPrototypeOf(this, RoomConfig.prototype);
  RoomConfig.call(this, { // this is the call to the constructor.
    version: "0.1",
    author: "author",
    description: `This is a test roomConfig`
  });
  // Custom RoomConfig codes here...
}
```

## 3. Properties

- `room: Room`: The Room object that this RoomConfig is attached to.

## 4. Callbacks

The API can work with the following callback functions inside a `RoomConfig` object.

* <details>
  <summary><u>initialize(): void</u></summary>

  If defined, called while creating or joining a room, or during a call to `Room.setConfig`. You should write all custom initialization logic inside this callback function.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>finalize(): void</u></summary>

  If defined, called while leaving a room, or during a call to `Room.setConfig`. We should write all custom finalization logic inside this callback function.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>Common Callbacks</u></summary>

  A RoomConfig calls all common callbacks by prepending `onBefore`, `on`, and `onAfter` before the callback's name. As an example; if the common callback is `RoomPropertiesChange(props: object)`, there are 3 different callbacks related to it in the RoomConfig class: 

    - `customData = onBeforeRoomPropertiesChange(props: object)`: This is called as soon as the event happens at first, before all plugin and renderer callbacks for the same event. We can use this to initialize a `customData` object and return it from the function. The customData object is automatically passed to the next callback for the same event.
    - `customData = onRoomPropertiesChange(props: object, customData: object)`: This is called just before the other plugin and renderer callbacks for the same event.
    - `customData = onAfterRoomPropertiesChange(props: object, customData: object)`: This is called in the end, after all plugin and renderer callbacks for the same event have finished running.

  We have to select the callbacks that we want to use and transform the callback signature to one of the above depending on when we want it to run while defining them in our RoomConfig. All of these callbacks may also take an extra `customData` parameter that is passed from the previously called callback and may also return a new customData object to the next callback in the callback queue. This is done to be able to better communicate between API components. 

  <u>**NOTE:**</u> To use the modifier callbacks(except `onOperationReceived`, which is just like the other callbacks) in RoomConfig classes, we do not prepend `onBefore`, `on`, and `onAfter`. Instead, we append `Before`, nothing and `After`. The `before` callback has to return an array with two objects, the last one being the `customData`. So for example, the modifier callback `newFrameNo = modifyFrameNo(frameNo: int)` has 3 callbacks in a RoomConfig: `[newFrameNo, customData] = modifyFrameNoBefore(frameNo: int)`, `newFrameNo = modifyFrameNo(frameNo: int, customData: any)` and `newFrameNo = modifyFrameNoAfter(frameNo: int, customData: any)`.

  <u>**NOTE:**</u> All callbacks are also accessible through all room objects directly. For example; we can write the code to add an `onRoomPropertiesChange` callback to room's config in two different ways:

    - Inside a RoomConfig:
      
      ```js
      this.onRoomPropertiesChange = function(props, customData){
        // callback code here...
        // return customData; // you can return whatever you want here
      }
      ```

    - By modifying the RoomConfig inside a Room object indirectly:
      
      ```js
      room.onRoomPropertiesChange = function(props, customData){
        // callback code here...
        // return customData; // if you need it
      }
      ```

  You can see the complete list of common callbacks [[here|uncategorized/commonEventCallbacks]].
</details>
