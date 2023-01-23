
![image](https://c.tenor.com/gNAA3BbLFEIAAAAC/tomb-raider-tomb-raider-gifs.gif)

**I recommend to disable `Two Handed Weapons` when using offhand weapon to have a better experience.
If you want to keep the option on, you might want to bind the speed key to another button (default to offhand grip)**

## Controls

Under the controls menu you find a new command named `Update missing defaults`, just below the reset command, this will update the missing bindings to default state, use it to update the new missing default bindings!

`offhand trigger` - Offhand fire
`main grip + offhand trigger` - Offhand alternate fire

`main grip + joy up / down` - Switch between offhand weapons

`main grip + main joystick left` - Bring the main weapon to the off hand
`main grip + main joystick right` - Bring the offhand weapon to the main hand

`offhand grip` - The new default speed key, previously set to `offhand trigger`

## Mob Compatibility

💡 Brutal Doom and similar mods, dual wield will work with quirks. State jump depending on inventory items will not work well with dual wield.

💡 Sharing the same overlay layer on multiple weapons will not work with dual wield.

💡 When using A_PlaySound or A_StartSound, 0 and 1 are the most safe channels to use, when using other channels you need to be aware that a second weapon held in the off hand might start a sound on that same channel at the same time.


## API Changes

### PlayerInfo:

`bool OverrideAttackPosDir`

`vector3 AttackPos`

`double AttackAngle`

`double AttackPitch`

`double AttackRoll`

`vector3 AttackDir`

`vector3 OffhandPos`

`double OffhandAngle`

`double OffhandPitch`

`double OffhandRoll`

`vector3 OffhandDir`

### Weapon flags:

`WEAPON.OFFHANDWEAPON` - The weapon will be placed on the offhand

`WEAPON.NOHANDSWITCH` - The weapon can not be moved from one hand to the other

`WEAPON.TWOHANDED` - The weapon is a two hand weapon so it can not be used together with other weapons, switching to this weapon remove the other weapon currently wield.

`WEAPON.NOAUTOREVERSE` - The model will not be reversed when moving the weapon to the offhand.

The following flags can be used to tell to shoot from the offhand instead of mainhand when using the following functions:

### LineAttack flags:
`LAF_ISOFFHAND`

### SpawnPlayerMissile flags:
`ALF_ISOFFHAND`

### AimLineAttack flags
`ALF_ISOFFHAND`

### RailAttack flags
`RAF_ISOFFHAND`


### SpawnSubMissile

Actor **SpawnSubMissile**(Class<Actor> type, Actor target, int aimflags = 0, double angle = 1e37)
> _New parameters:_
  * **aimflags**:  the following flags are available:
    - `ALF_ISOFFHAND` - the weapon should be considered as offhand weapon.
  * **angle**: change the angle of the missile velocity vector (default to player angle).

### SpawnPlayerMissile

Actor, Actor **SpawnPlayerMissile**(class<Actor> type, double angle = 1e37, double x = 0, double y = 0, double z = 0, out FTranslatedLineTarget pLineTarget = null, bool nofreeaim = false, bool noautoaim = false, int aimflags = 0, double pitch = 1e37)
> _New parameters:_
  * **aimflags**:  the following flags are available:
    - `ALF_ISOFFHAND` - the weapon should be considered as offhand weapon.
  * **pitch**: can be used to change the pitch of the missile, default to player pitch.



---
[🍕Buy me a piece of pizza!](https://www.paypal.com/donate?hosted_button_id=H7FB732TM4L5L)