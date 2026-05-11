'Signals' are the main events in Boll 2's objects to create new events that can be easily executed and inherited or overwritten.

You can emit another signal from a charm using the signal_emit function, using the object's specific variable that references the signal function, and calling any additional arguments afterwards. If you want to call it from another object (inside of the gamemaker project) then you can instead just use the .Emit function tied to the signal constructor and use that instead.

## Examples
### Emit the signal to collide with an enemy (from a Charm)

```gml
var coll = check_hitbox_on_hitbox(id, oEnemy);
if (coll) {
    signal_emit(coll.enemyCollidePlayer, id);
}
```

### Emit the signal to hit an enemy with a shell (from an Object)

```gml
var enemy = check_hitbox_on_hitbox(id, oEnemy);
if (enemy) {
    //kickedplayer is a variable inside the object referencing the player's id
    enemy.enemyShelled.Emit(id, kickedplayer);
}
```

> Please note the listed features of signals below do not apply to objects made through the modded Custom Objects system, these will only work on objects made through the Gamemaker project.

You can create a new signal inside of an object by calling ``new Signal()`` and assigning it to a variable.

To connect a signal to a function, use the ``.Connect()`` function tied to the variable. You must use ``self`` as the first argument, and your function as the second argument. You can connect multiple functions to a single signal. (Good for objects that inherit signals!)

To disconnect a signal (say, for overriding an inherited signal), use the ``.Destroy()`` function tied to the variable. This function takes in no arguments and will disconnect all previously connected functions. You can still connect new functions *after* the destroy function is called.

# Object Signals
## Enemies (global)
* ``enemyStomped``
    > Arguments:

          - ``hit_p`` The instance ID of the player who stomped the enemy.
* ``enemyCollideplayer``
    > Arguments:

          - ``hit_p`` The instance ID of the player who collided with the enemy.
* ``enemyFireballed``
> Arguments:
   - ``proj`` The instance ID of the projectile that hit the enemy.
   - ``hit_p`` The instance ID of the player who threw the projectile.
* ``enemyKilled``
* ``enemyTurnAround``
* ``enemyShelled``
* ``enemyRolledInto``
* ``enemyPounded``
* ``enemyRespawn``
* ``onThrown``
* ``onPickup``