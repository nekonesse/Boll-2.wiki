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
    //enemyShelled takes in two arguments,
    //the id of the object that collides with the enemy, 
    //and the id of the player who threw the object
    //kickedplayer is a variable inside the object referencing the player's id
    enemy.enemyShelled.Emit(id, kickedplayer);
}
```
