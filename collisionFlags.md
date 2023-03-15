## CollisionFlags

These flags are used internally in Haxball's physics engine to decide whether collision check should happen or not. Note that these values are only string representations, and the names here are only to export stadium files(.hbs) or to show in the GUI. In fact, `2^(array index)` is the real numeric value of collision flag for any string in this array.

Let's say discA seemingly collided with discB. The physics engine will just skip the collision without doing any further calculation if the below condition is not satisfied:

```js
((discA.collisionMask & discB.collisionGrup)>0) && ((discB.collisionMask & discA.collisionGrup)>0)
```

Here are the collision flags:

```js
const CollisionFlags = ["none", "ball", "red", "blue", "redKO", "blueKO", "wall", "kick", "score","free1", "free2", "free3", "free4", "free5", "free6", "free7", "free8", "free9", "free10", "free11", "free12", "free13", "free14", "free15", "free16", "free17", "free18", "free19", "free20", "c0", "c1", "c2", "c3"];
```

### Short description for each flag:

`none`: Empty flag. You do not need this.

`ball`: If defined, the object will accept collisions with balls.

`red`, `blue`: If defined, the object will accept collisions with reds/blues.

`redKO`, `blueKO`: If defined, the object will accept collisions with reds/blues only until the kick off event happens. 

`wall`: If defined, the object will act as a wall.

`kick`: If defined, the object will become kickable. Haxball makes a player kick some object only if this `kick` flag exists in the object and the object is near enough to the player. (`4` map units, to be precise.)

`score`: If defined, the object will score a goal for the opposite team if it passes a goal line.

The flags after `score` are either never(the `free` ones) or very occasionally(the `c` ones) used and do not really matter. You might use all these values freely if you want to develop custom game mechanics using the current physics engine, but you will need a custom client, and/or a custom website, and/or a custom backend for the other people to be able to join your rooms.
