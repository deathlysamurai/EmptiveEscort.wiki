# Attack Parent Class
Gets stats from the WeaponData data table.

By default is uses the "ammo" type resource. Its child, EnergyAttackParentClass uses the "energy" type resource.

Override the "Attack" function to define what the attack does.

Should cast the owner of the attack to pawn, allowing the attack to be used by the player or enemies.

When spawning hurtboxes; set the Z Spawn Transform to 10 and attach the following - Damage, ProjectileSpeed, Direction, PiercingRemaining, Duration, and Instigator

 ### Variables
AttackName: The unique identifier used in the data table.

AttackNameText: The name of the attack displayed in game.

Damage: The damage used on collision.

PiercingCount: Determines how many additional targets a hurtbox will collide with before destroying itself. 0 will only hit 1 target, etc.

ProjectileSpeed: Determines how quickly a projectile will move.

HurtboxDuration: Determines how long the hurtbox will last before destroying itself.

AmmoMax: Determines the maximum ammo/energy.

AmmoShotCost: Determines how much ammo/energy is used per attack.

CooldownTime: Determines how much time must pass between attacks.

CanReload: Allows the attack to replenish it's ammo after a time when running out of ammo.

ReloadTime: The amount of time that must pass to reload.

HoldtoAttackEnabled: If true, allows you to continually attack by holding the attack button. If false you must repress the button for each attack.

EnergyRechargeSpeed: If the attack is an energy attack, this modifies the speed that the energy resource replenishes.


## Templates
These can be copied/pasted to be used as a reference for new attacks.

### GenericProjectileAttackHold
Uses ammo and has hold attack enabled.
### GenericProjectileAttack
Uses ammo and has hold attack disabled.
### GenericEnergyProjectileAttackHold
Uses energy and has hold attack enabled.
### GenericEnergyProjectileAttack
Uses energy and has hold attack disabled.


