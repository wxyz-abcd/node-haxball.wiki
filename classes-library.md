# RoomConfig

This class defines a Library object to be used inside a Haxball room. You may use the Library objects from inside other Addons.

## 1. `Library.prototype`

Defines these functions that has to exist in every Library:

* <details>
  <summary><u>Library.prototype.defineMetadata(metadata: object): void</u></summary>
  
  This function is called internally inside the constructor of all Library's by default. The function body is empty by default. This means that the `metadata` values are not stored in Library objects by default, because they are not useful in a non-GUI node.js environment. If we want to make use of the `metadata`, we might override this behavior by overriding this method. Remember that this should be done _after_ initializing the API and _before_ initializing any RoomConfigs.

  <u>**Parameters:**</u>

  - `metadata: object`: An object that holds some metadata values. This value might depend on what you want to do with this API. The examples in the GitHub repo are intended to be shown in a web application GUI that can be accessed by anyone. Therefore, they use the following structure for this object:
    - `version: number`: The current version number of this Library.
    - `author: string`: The author of this Library.
    - `description: string`: A detailed description of this Library.

  <u>**Return value:**</u> None.

  <u>**Default definition (in node.js):**</u>
  ```js
  Library.prototype.defineMetadata = function(metadata){};
  ```

  <u>**Example (default) definition (in a complex website):**</u>
  ```js
  Library.prototype.defineMetadata = function(metadata){
    this.metadata = metadata;
  };
  ```
</details>

* <details>
  <summary><u>Library.prototype.defineVariable(variableObj: object): object</u></summary>
  
  This function defines a variable inside the Library object that can be changed from outside. The default behavior of this function is as follows:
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

  <u>**Return value:**</u> The initial value of this variable.

  <u>**Default definition (in node.js):**</u>
  ```js
  RoomConfig.prototype.defineVariable = function(variableObj){
    return variableObj?.value;
  };
  ```

  <u>**Example (default) definition (in a complex website):**</u>
  ```js
  RoomConfig.prototype.defineMetadata = function(metadata){
    //...do other stuff...
    this.variables = {}; // define an object that will hold all variable details inside all RoomConfigs.
  };
  RoomConfig.prototype.defineVariable = function(variable){
    //...do other stuff...
    this.variables[variable.name] = { // store all variable details inside all RoomConfigs, so that you can show them later in your GUI application if you want to.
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

## 2. `constructor(name: string, metadata: object): void`

Creates a new `Library` instance. 

- `name: string`: Name of the Library. Every Library should have a unique name, since they can be accessed directly by their names from inside a `Room` object. 
- `metadata: object`: Any information that we would want to show/update inside a GUI application about this Library. This is not used by the API by default, but we can reprogram the Library's prototype to make use of this value if we want. (For instructions, see section 1.)

<u>**Example Library definition:**</u>

```js
// If you are using require.js library or in node.js, 
// API might also be defined via var API = require("node-haxball");
function TestLibrary(API){ 
  const { Library } = API;
  Object.setPrototypeOf(this, Library.prototype);
  Library.call(this, "testLibrary", { // this is the call to the constructor.
    version: 0.1,
    author: "author",
    description: `This is a test library`
  });
  // Custom Library codes here...
}
```

## 3. Callbacks

The API can work with the following callback functions inside a `Library` object.

* <details>
  <summary><u>initialize(room: Room): void</u></summary>

  If defined, called while creating or joining a room, or during a call to `Room.updateLibrary`. You should write all custom initialization logic inside this callback function.

  <u>**Parameters:**</u>
  
  - `room: Room`: The current room instance. Store this object to access its functions from the callbacks later.

  <u>**Return value:**</u> void
</details>

* <details>
  <summary><u>finalize(): void</u></summary>

  If defined, called while leaving a room, or during a call to `Room.updateLibrary`. We should write all custom finalization logic inside this callback function.

  <u>**Parameters:**</u> None

  <u>**Return value:**</u> void
</details>
