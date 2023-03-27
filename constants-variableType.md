### VariableType

While writing a plugin/renderer/roomConfig, one might want to define variables whose values can be altered from outside the class. This object defines the type of variable that is defined inside the class. If you have a GUI to alter these values in real-time, you will have to implement the necessary GUI components to be able to edit these data types. Definition below:

```js
const VariableType = {
  Boolean: 0,
  Integer: 1,
  Number: 2,
  String: 3,
  Color: 4,
  CollisionFlags: 5,
  Coordinate: 6,
  Team: 7,
  TeamWihSpec: 8,
  BgType: 9,
  CameraFollow: 10,
  KickOffReset: 11,
  Flag: 12
};
```
