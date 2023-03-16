# node-haxball

Welcome to the documentation for node-haxball, the most powerful API to interact with [[Haxball|https://www.haxball.com]].

### Flash Features:
  - Can run everywhere. (browsers, node.js, NW.js, electron, etc.)
  - Create rooms in normal/headless modes.
    - Change received event message contents before processing.
    - Create fake events.
    - CustomEvents.
  - Join rooms.
  - Render the game to a canvas.
    - Open source customizable renderer.
    - Ready-to-use mouse wheel zoom, pan, etc.
    - "Layer" mechanism.
    - Coordinate transformations.
  - Stadium query functions.
    - Find all stadium objects at a given pixel/stadium coordinate.
  - Replay reader/writer.
  - Sandbox mode.
    - Implemented physics engine abilities:
      - Slow down, speed up, freeze.
      - Step by step mode.
      - Take snapshot / go to snapshot.
    - Insert/update/delete all kinds of stadium objects using mouse while the engine is active.
    - Update all stadium properties while the engine is active.
  - Collision events.
  - Bugs fixed:
    - Camera bug.
    - Load stadium bug.
  - Language support.
  - Error codes.
  - Ability to update renderer/plugin/roomConfigs on the fly.
  - Lots of example plugins:
    - controlOtherPlayers
    - autoPlayDefensive
    - balanceTeams
    - opMode/anti-opMode
  - more features incoming...

### List of contents:

  - [[Installing the library|installing]]
  - [[Initialization|initialization]]
  - [[API Overview|overview]]