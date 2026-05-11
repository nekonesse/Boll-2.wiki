'Signals' are the main events used to run code in custom characters. They basically act like functions and can be easily edited by adding a new "#define" with the signal name after it. All code typed under the define will be ran in that signal until you type the next #define. For example: ``#define collide_with_enemy``

#defines can be inserted into the charm's .gml file at any location, they do not have a specific order (though most vanilla characters usually share a similar pattern)

# Data List
``#define datalist``
Used for initialization of charm/skin related things, most notably, Sprite Events and the Sound List.

# Create
``#define create``
Used when the player object is spawned in, usually used for defining charm-specific variables.

# Step
``#define step``
The main event, this runs every frame, this should be used for most of your behavior code, and is where stuff like the common charm functions are called.

# Begin Step
``#define step_begin``
Behaves exactly like the Step event but runs before a frame starts.

# End Step
``#define step_end``
Behaves exactly like the Step event but runs after a frame has ended.

# Draw
``#define draw``
Ran after the End Step event, it behaves very similarly but is specifically used for drawing graphics on the screen, you should try to minimize the amount of unnecessary checks/code ran here as that should be saved for the Step Event.

Keep in mind this is executed *before* the skin's regular graphics are drawn.

> Usually used for a charm's sprite managers. but they should probably get a new event specifically for sprite manager. because running this code in the draw event is kinda bad!

# Update Frame
``#define upd_frame``
Ran after the Draw event, but still before the skin's regular graphics are drawn.

> Updating an animation in the Sprite Manager will reset the frame to 0, but this event allows you to overcome that!

# Stop
``#define stop``
Ran when the stage ends.

# Collide With Enemy
``#define collide_with_enemy``
Ran when the player touches an enemy*. Will not be executed if the Enemy Stomped signal is ran, instead.

> Will not run if the enemy's phaseid is equal to the player's id, or the enemy can be grabbed and the player is available to grab the enemy,.

# Enemy Stomped
``#define enemy_stomped``
Ran when the player jumps onto an enemy*, Will not be ran if the Stomp Failed signal is called instead.

> Will not run if the enemy's ``phaseid`` variable is equal to the player's ``id``, the enemy has the ``damage_on_contact`` variable set to true, the enemy has the ``no_stomping`` variable set to true, the player has their ``can_stomp`` variable set to false, and the player is not under the effects of the starman.

# Stomp Failed
``#define stomp_failed``
Ran under specific circumstances after specific enemies get stomped. Will cancel the execution of the Enemy Stomped signal.

> Will not run under the same circumstances as the Enemy Stomped signal

# Pound Failed
``#define stomp_failed``
Ran under specific circumstances after specific a enemy's ``enemyPounded`` signal gets called.

>>