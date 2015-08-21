Welcome to the UramuEdit wiki!

The Uramu Editor is intended for use in the creation of enemy/projectile scripts related to danmaku/bullet-hell games.

It basic designer of such games would visually graph out movement and events the enemy/projectile (here on collectively called 'entity') would take on.
By initially drawing and planning the events/actions - exporting the behavioral script and wrapping it to the entity in the game code one should be able to create a fully functioning (basic) danmaku.

The advanced user will delve into the interpreter.

The interpreter is what actually converts the general purpose script into usable code for the designers game.
In a sense, the exported behavioral script is in a language where there are written instructions - the interpreter reads this and then allows the end game to follow the instructions where possible.

Building and interpreter for ones game allows for more compatible and complex results.

For instance :

A basic Game uses Love2D physics module 'love.physics'
The game uses the standardized interpreter.
An Entity (say enemy) is given a script, 
this script performs a action named 'addForce" with variables {x=100,y=50} at time 5s within the entities lifetime.

The standard interpreter ,when properly setup, will read the event and attempt to call Entity.body:addForce(100,50)

Now take a more advanced game designer. This designer has implemented his own physics implementation with its own addForce (or equivalent) implementation.

The designer would then write a interpreter to read the event and call his/her own implemented addForce method.


Thus its entirely possible for nearly any behavior to be used on any game, provided the interpreter is given the ability to read the event. Any events not precoded for are simply discarded. Thus a game which does not require handling an "spawn-powerup" event will not need to worry.

The next Major feature is the Editor itself. Since the interpreter used is key - the Editor can specify a interpreter to use when previewing a WIP script.

Design of this application is subject to change (often as the design itself is still WIP)
