## CollisionFlags

These flags are used internally in Haxball's physics engine. They are designed to act like flags and be used in bitwise operations. Most types of stadium objects have collisionMask and collisionGroup properties that directly uses these flags to decide whether collision check should happen or not.

Let's say discA seemingly collided with discB. The physics engine will just skip the collision without doing any further calculation if the below condition is not satisfied:

```js
((discA.collisionMask & discB.collisionGroup)>0) && ((discB.collisionMask & discA.collisionGroup)>0)
```

Here are the collision flags:

```js
const CollisionFlags = {
  ball: 1,
  red: 2,
  blue: 4,
  redKO: 8,
  blueKO: 16,
  wall: 32,
  kick: 64,
  score: 128,
  free1: 256,
  free2: 512,
  free3: 1024,
  free4: 2048,
  free5: 4096,
  free6: 8192,
  free7: 16384,
  free8: 32768,
  free9: 65536,
  free10: 131072,
  free11: 262144,
  free12: 524288,
  free13: 1048576,
  free14: 2097152,
  free15: 4194304,
  free16: 8388608,
  free17: 16777216,
  free18: 33554432,
  free19: 67108864,
  free20: 134217728,
  c0: 268435456,
  c1: 536870912,
  c2: 1073741824,
  c3: -2147483648
};
```

### Short description for each flag:

`ball`: If defined, the object will accept collisions with other "ball"s.

`red`, `blue`: If defined, the object will accept collisions with other "red"s/"blue"s.

`redKO`, `blueKO`: If defined, the object will accept collisions with other "red"s/"blue"s only until the kick off event happens. 

`wall`: If defined, the object will act as a wall.

`kick`: If defined, the object will become kickable. Haxball makes a player kick some object only if this `kick` flag exists in the object and the object is near enough to the player. (`4` map units, to be precise.)

`score`: If defined, the object will score a goal for the opposite team if it passes a goal line.

The flags after `score` are either never(the `free` ones) or very occasionally(the `c` ones) used and do not really matter. You might use all these values freely if you want to develop custom game mechanics using the current physics engine, but you will need a custom client, and/or a custom website, and/or a custom backend for the other people to be able to join your rooms.
