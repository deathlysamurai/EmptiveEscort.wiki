All hurtboxes should have "Destructible" collision and ignore other "Destructible" collision.

All hurtboxes have 2 customizable functions, "Secondary Effects" and "Final Collision Trigger"
- Secondary Effects: Triggered immediately before damage.
- Final Collision Trigger: Triggered immediately before it would be destroyed by either PiercingRemaining reaching -1 or it's its Duration running out.

All hurtboxes will decrease the PiercingRemaining integer by 1 on collision. At -1 will destroy self.

### StationaryParentHurtbox

Will not move at all when spawned.

### ProjectileParentHurtbox

Will move in a straight line based on the Direction variable at the speed of the ProjectileSpeed.

### AttachedParentHurtbox

Will constantly update to be at the same location as the instigator.

Will constantly update to face the same direction as the instigator.

### ExplosiveProjectileParentHurtbox

Will move in a straight line based on the Direction variable at the speed of the ProjectileSpeed.
Will not do damage on collision. By default spawns ExplosionParentHurtbox on Final Collision Trigger. Can be overridden to do something else.

### ExplosionParentHurtbox

Remains in place dealing damage to overlapping actors.
Sprite increases in size, but collision does not. Can be modified.