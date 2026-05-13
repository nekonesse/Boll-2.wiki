'Signals' are the main events used to run code in custom characters. They basically act like functions and can be easily edited by adding a new "#define" with the signal name after it. All code typed under the define will be ran in that signal until you type the next #define. For example: ``#define collide_with_enemy``

You can emit another signal from a charm using the ``signal_emit`` function, either another signal from the charm, or another object's signals.
If you want to emit a signal from the player, use ``sig`` as the variable, the signal name as a string as the second argument, and then the ``charmName`` variable from same player as the third argument.

## Examples:
### Emit the signal that will kill the player

```gml
signal_emit(sig, "on_kill", charmName);
```

### Rolling into a collided enemy

```gml
var coll = check_hitbox_on_hitbox(id, oEnemy); 
signal_emit(coll.enemyRolledInto, id);
```

#defines can be inserted into the charm's .gml file at any location, they do not have a specific order (though most vanilla characters usually share a similar pattern)

You can also create your own custom signals! You can either use ``signal_create`` to make a new signal constructor tied to a variable, and emit that like you would with the regular ``sig`` variable, or you can just call ``signal_emit`` with the regular ``sig`` variable and the string argument set to whatever event you want to!

It's not restricted to all the things listed below, that's the beauty of it! There's no need to initialize every #define for charms, they just need to have them listed in the .gml file and you can just call them at any time, and it doesn't cause an error if it doesn't exist! (meaning custom charm creators dont need to have every define listed, since not all of them are nessecary.)

# Data List
``#define datalist``
Used for initialization of charm/skin related things, most notably, Sprite Events and the Sound List.

# Create
```
#define create
```
Used when the player object is spawned in, usually used for defining charm-specific variables.

# Step
```
#define step
```
The main event, this runs every frame, this should be used for most of your behavior code, and is where stuff like the common charm functions are called.

# Begin Step
```
#define step_begin
```
Behaves exactly like the Step event but runs before a frame starts.

# End Step
```
#define step_end
```
Behaves exactly like the Step event but runs after a frame has ended.

# Draw
```
#define draw
```
Ran after the End Step event, it behaves very similarly but is specifically used for drawing graphics on the screen, you should try to minimize the amount of unnecessary checks/code ran here as that should be saved for the Step Event.

Keep in mind this is executed *before* the skin's regular graphics are drawn.

> Usually used for a charm's sprite managers. but they should probably get a new event specifically for sprite manager. because running this code in the draw event is kinda bad!

# Draw
```
#define draw_over
```
Ran after the Draw event, Keep in mind this is executed *after* the skin's regular graphics are drawn.

# Update Frame
```
#define upd_frame
```
Ran after the Draw event, but still before the skin's regular graphics are drawn.

> Changing to a different animation in the Sprite Manager will reset the frame to 0, but this event allows you to overcome that!

# Stop
```
#define stop
```
Ran when the stage ends.

# Collide With Enemy
```
#define collide_with_enemy
```
Ran when the player touches an enemy*. Will not be executed if the Enemy Stomped signal is ran, instead.

> Will not run if the enemy's phaseid is equal to the player's id, or the enemy can be grabbed and the player is available to grab the enemy,.

# Enemy Stomped
```
#define enemy_stomped
```
Ran when the player jumps onto an enemy*, Will not be ran if the Stomp Failed signal is called instead.

> Will not run if the enemy's ``phaseid`` variable is equal to the player's ``id``, the enemy has the ``damage_on_contact`` variable set to true, the enemy has the ``no_stomping`` variable set to true, the player has their ``can_stomp`` variable set to false, or the player is under the effects of the starman.

# Stomp Failed
```
#define stomp_failed
```
Ran under specific circumstances after specific enemies get stomped. Will cancel the execution of the Enemy Stomped signal.

> Will not run under the same circumstances as the Enemy Stomped signal

# Pound Failed
```
#define stomp_failed
```
Ran under specific circumstances after specific a enemy's ``enemyPounded`` signal gets called.

# Hurt By Spike
```
#define hurt_by_spike
```
Ran when the player collides with an object that deems itself "spiky"

> Hurt signals are split into different types, Good if you want to add something like a spike immunity to your character!

# Electrocute
```
#define electrocute
```
Ran when the player first gets electrocuted by an object (i.e Amp)
This is NOT the function for getting *hurt* by electrocution, for that, view the "Hurt By Electrocution" signal below.

> Mainly used for setting up animation stuff

# Hurt By Electrocution
```
#define hurt_by_electrocution
```
Ran when the player's electrocution animation (defined in the "Electrocute" signal) finishes.

> Hurt signals are split into different types, Good if you want to add something like an electrocution immunity to your character!

# On Kill
```
#define on_kill
```
Ran when the player first dies.

# Death
```
#define death
```
Ran while the player is dead. Replaces the step event.

# Ramped
```
#define ramped
```
Ran when the player ramps off of a slope collider with the ``ramp`` property checked.
This signal can technically happen, but is basically unused in the main game currently. (Due to the ``ramp`` property bugging out collision with slopes)

# Floor Land
```
#define floor_land
```
Ran when the player touches the ground for the first time after being midair.

> This is used for resetting the player's vsp to 0 and other similar conditions (like resetting combo and creating dust particles)

# Ceiling Bonk
```
#define ceil_bonk
```
Ran when the player hits the ceiling while travelling upward.

# Wall Hit
```
#define wall_hit
```
Ran when the player hits a wall and they are moving.

# Sprung Up
```
#define sprung_up
```
Ran when the player gets sprung by an upwards facing spring.

# Sprung Down
```
#define sprung_down
```
Ran when the player gets sprung by a downwards facing spring.

# Sprung Sideways
```
#define sprung_side
```
Ran when the player gets sprung by a sideways facing spring.

# Enter Pipe
```
#define enter_pipe
```
Ran when the player first enters a pipe.

> Mainly used for configuring animation related stuff. There is no need to include this in your charm if you don't want to.

# Exit Pipe
```
#define exit_pipe
```
Ran when the player first exits from a pipe.

> Mainly used for configuring animation related stuff. There is no need to include this in your charm if you don't want to.

# Throw Object
```
#define throw_object
```
Ran when the player throws a held object in their hand.

> Mainly used for configuring animation related stuff. But you can also use the ``grabbed_obj`` variable to access the instance id of the thrown object, which can be useful.

# On Freeze
```
#define on_freeze
```
Ran when the player gets frozen into an ice cube by a hazard. (i.e Ice Snifit)

> This should be used to reset state-specific things.

# Start Boarding
```
#define start_boarding
```
Ran when the player first enters a Skateboard or Snowboard.

> This should be used to reset state-specific things.

# Mushroom (Item)
```
#define mushroom
```
Ran when the player collects a Super Mushroom.

# Fire Flower (Item)
```
#define fireflower
```
Ran when the player collects a Fire Flower.

# Thunder Flower (Item)
```
#define thunderflower
```
Ran when the player collects a Thunder Flower.

# Star (Item)
```
#define star
```
Ran when the player collects a Super Star.

# 1up (Item)
```
#define 1up
```
Ran when the player collects a 1UP Mushroom.

# 3up (Item)
```
#define 3up
```
Ran when the player collects a 3UP Moon.

# Poison Mushroom (Item)
```
#define poison
```
Ran when the player collects a Poison Mushroom.