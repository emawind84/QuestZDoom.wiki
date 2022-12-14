## qzd3.88-r11rc10 (2022-12-14)

[a2f0b16c67](https://github.com/emawind84/gzdoom/commit/a2f0b16c676c1a4c43c799585334b0d8a25c1e73) (Emanuele Disco, 2022-12-14)
> fix: fixed indentation for some menu options

[a365afa74c](https://github.com/emawind84/gzdoom/commit/a365afa74cd9e4eaaf67b66a3d9246440fe08520) (Emanuele Disco, 2022-12-14)
> fix: moved the profile menu and other wip options into the experimental menu

[791977353c](https://github.com/emawind84/gzdoom/commit/791977353ca3541de52817b321647f3c82b7d824) (Emanuele Disco, 2022-12-14)
> feat: added menu experimental options and added the setting menu_showexperimental in miscoptions to toggle the menu

[9cafba0ebf](https://github.com/emawind84/gzdoom/commit/9cafba0ebf998e9cdd44c43ae3c98cca3f37be89) (Emanuele Disco, 2022-12-14)
> feat: added new option Experimental to the statement IfOption for menu definition

[8d8f47ac49](https://github.com/emawind84/gzdoom/commit/8d8f47ac49212acbba8e99eb24aa7aec2050fead) (Emanuele Disco, 2022-12-13)
> feat: adding commandline profile to menu

[3b50f320ec](https://github.com/emawind84/gzdoom/commit/3b50f320ecd544bbe85c07aeb6860437ed8304ec) (Emanuele Disco, 2022-12-09)
> Merge from g3.3mgw

[ef0a4b2ab4](https://github.com/emawind84/gzdoom/commit/ef0a4b2ab461a1bfc30d2485c13c6929f61f77e1) (Emanuele Disco, 2022-12-09)
> fix: added new option to misc menu to enable the spawn offset for weapon action functions, disabled by default since it breaks mods using offset based on player height and position.

[e9b0b0438c](https://github.com/emawind84/gzdoom/commit/e9b0b0438ca88faa5814af6b29b4086f95dc1c99) (Emanuele Disco, 2022-12-09)
> fix: made vr option menu a little more concise and clear by removing redundant words

[dc1b4a6890](https://github.com/emawind84/gzdoom/commit/dc1b4a6890fde8f9da864ef0bfc96cbf122918fb) (Emanuele Disco, 2022-12-09)
> fix: wrong label for load brighmap definitions in the misc menu

[08f31089db](https://github.com/emawind84/gzdoom/commit/08f31089db3b2c178d1aa40f6fb629332e83bff5) (Emanuele Disco, 2022-12-09)
> fix: A_ZoomFactor should probably be disabled,  for now I just removed the vr_recoil check since it doesn't make much sense.

[7f06328168](https://github.com/emawind84/gzdoom/commit/7f063281681a8317083028ccadb0e5cc5326a508) (Emanuele Disco, 2022-12-09)
> fix: replaced players[consoleplayer] with self->player for some actions

[ae2f0193fe](https://github.com/emawind84/gzdoom/commit/ae2f0193fe402de98c4c636bcab8091bc02c7ac0) (Emanuele Disco, 2022-12-08)
> fix: small change to the warning for weapon (sprite only) options

[ab6fd10751](https://github.com/emawind84/gzdoom/commit/ab6fd10751b9bea8686c7b2d0733701c536e4a64) (Emanuele Disco, 2022-12-08)
> feat: moved questzdoom info and credits into menudef - I also added myself into the credits

[16de979ded](https://github.com/emawind84/gzdoom/commit/16de979ded8208addc75b55ba916082594c0984b) (Emanuele Disco, 2022-12-08)
> fix: A_FireBullets changed default value for Spawnheight from 32 to 0

[2043cec8b1](https://github.com/emawind84/gzdoom/commit/2043cec8b11d47e2a45e5b0bd4d23489fa49e2ca) (Emanuele Disco, 2022-12-09)
> fix: added missing english label for sv_alwaysspawnmulti

[119cf90ae2](https://github.com/emawind84/gzdoom/commit/119cf90ae203a98f9dd7da9a08b74a0c5e988e78) (Rachael Alexanderson, 2020-10-26)
> - add sv_alwaysspawnmulti to the menu

[40cf21e172](https://github.com/emawind84/gzdoom/commit/40cf21e17233e3c58c040fb6a162f9cc1a99879a) (Rachael Alexanderson, 2020-10-26)
> - add 'sv_alwaysspawnmulti' dmflags2

[72300784cf](https://github.com/emawind84/gzdoom/commit/72300784cffa744b14f6c5192591fa2e294998f7) (Emanuele Disco, 2022-12-08)
> feat: added comment under Weapon (sprite only) section

[06b61fee7a](https://github.com/emawind84/gzdoom/commit/06b61fee7aefeaa52296ca4ecc788130288cd6dc) (Emanuele Disco, 2022-12-06)
> fix: when helding two weapons and one of them is auto firing at fast rate, the other will not be able to fire. The player property attackdown is used for both readyweapon and offhandweapon, this create the issue, added a new property for the offhand weapon and refactored the method CheckWeaponFire. Also fixed mugshot tick function so both readyweapon and offhandweapon are checked for the rampagetimer.

[bf307cb8c2](https://github.com/emawind84/gzdoom/commit/bf307cb8c297755707878b7006748a3d31c5298a) (Emanuele Disco, 2022-12-06)
> fix: added flags and channel to P_PlaySpawnSound so we can call the function passing the right weapon channel from P_SpawnPlayerMissile with flag CHANF_OVERLAP

[6fd9189317](https://github.com/emawind84/gzdoom/commit/6fd918931703e5919a139c249b74942aa35cf948) (Emanuele Disco, 2022-12-06)
> fix: A_SoundPitch and A_SoundVolume replace weapon channel with offhand channel if invoker is the offhand weapon

[fb81c20d27](https://github.com/emawind84/gzdoom/commit/fb81c20d27ab470981866bf59b7a88ccbec452bf) (Emanuele Disco, 2022-12-05)
> - moved some dynamic light options in the advanced section

[89f7efac08](https://github.com/emawind84/gzdoom/commit/89f7efac08c426f84336d46996753ae8d8797136) (Emanuele Disco, 2022-12-05)
> - A_ChangeVelocity don't alter player velocity if vr_recoil is false

[d9c486663c](https://github.com/emawind84/gzdoom/commit/d9c486663c5db3fa66cd3040159e74c95b27174d) (Emanuele Disco, 2022-12-05)
> - A_FireProjectile fixed wrong angle and pitch when called from weapon (will use the correct orientation of the weapon in vr)

[c99ad361a3](https://github.com/emawind84/gzdoom/commit/c99ad361a3fc900711ba058d80d450e08c3be0d2) (Emanuele Disco, 2022-12-05)
> - added three options under vr menu to offset the weapon position in vr

[5873990c08](https://github.com/emawind84/gzdoom/commit/5873990c08deb2e841e564c2706ccb9ec909c115) (Emanuele Disco, 2022-12-03)
> - added rollsprite flag to PhoenixFX2 projectile and also set the roll based on the weapon orientation

[7744df87de](https://github.com/emawind84/gzdoom/commit/7744df87ded81cc0470e75c893fb9e65c66174a9) (Emanuele Disco, 2022-12-02)
> - added three options to misc menu, since we can not change them from the launcher on qzd. load lights, load brightmaps and disable autoload. - removed option for IWAD selection from the menu since it doesn't work on qzd.

[58505e4f59](https://github.com/emawind84/gzdoom/commit/58505e4f59b5375f642c78f7bb93f0c879d659bd) (Emanuele Disco, 2022-12-01)
> - A_FirePhoenixPL2 will use weapon orientation for x y offset

[8eaf3edd04](https://github.com/emawind84/gzdoom/commit/8eaf3edd04ee174aa969bf83b13e4fa80cf47820) (Emanuele Disco, 2022-12-01)
> - A_ThrowGrenade will use weapon orientation to calculate grenade position and velocity

[0a8713657d](https://github.com/emawind84/gzdoom/commit/0a8713657d0b8c76e1a6ae10a050b28f85304915) (Emanuele Disco, 2022-11-29)
> - P_RailAttack will use weapon position, yaw, pitch and roll for the offset_xy and offset_z properties.

[bbc90b9a47](https://github.com/emawind84/gzdoom/commit/bbc90b9a47a29824ca9c91b337e30499e23e803f) (Emanuele Disco, 2022-11-29)
> - changed LineAttack to handle offset x, y and z properties using yaw, pitch and roll from vr weapon. LAF_ABSPOSITION and LAF_ABSOFFSET flags are not affected by the new logic and mantain the original behavior.

[429e3b9d6c](https://github.com/emawind84/gzdoom/commit/429e3b9d6c655d2e249af49d0ebebd8e1b87a3c1) (Emanuele Disco, 2022-11-29)
> - added new flag CVF_RELATIVETOWEAPON to A_ChangeVelocity. When using this flag the velocity vector will be changed in relation to the weapon angle, yaw and roll. The default behavior is retained when this new flag is not passed. CVF_RELATIVE will override the new flag and player angle will be used instead so it should not be used together with the new flag.

[eb51d36f20](https://github.com/emawind84/gzdoom/commit/eb51d36f203f39c5f58e4a0b05b7472b2f7fbdb3) (Emanuele Disco, 2022-11-29)
> - A_SpawnItemEx added new flag SXF_RELATIVETOWEAPON. When this flag is passed to the action, current weapon position, yaw, pitch and roll will be used for the position offset and velocity calculation. The default behavior is retained and player angle will be used to calculate the offset and velocity when this new flag is not passed. SXF_ABSOLUTEPOSITION, SXF_ABSOLUTEVELOCITY and SXF_ABSOLUTEANGLE are ignored when sending the new flag.

[d00ef69f58](https://github.com/emawind84/gzdoom/commit/d00ef69f5881724936ae8a12c5322dbf610affd8) (Emanuele Disco, 2022-11-29)
> - changed A_FireBullets, A_FireProjectile to work with new SpawnPlayerMissile handling offset internally when using vr weapons.

[7ec7e1cbab](https://github.com/emawind84/gzdoom/commit/7ec7e1cbabb93b8b7bf2e83d02cd27b4744d7402) (Emanuele Disco, 2022-11-29)
> - P_SpawnPlayerMissile will use weapon position, yaw, pitch and roll for the x, y and z offset.

[11470adf53](https://github.com/emawind84/gzdoom/commit/11470adf5397990e69afc69fdcebe7b864d0dde2) (Emanuele Disco, 2022-12-02)
> - added missing sounds for Grenade actor (converted in ogg from Skulltag)

[5bd5baea00](https://github.com/emawind84/gzdoom/commit/5bd5baea00b896ef6fbdbf4c1f564fc89130937c) (Emanuele Disco, 2022-11-29)
> - added new pitch parameter to SpawnPlayerMissile, if left empty the player pitch will be used. This change is for fixing A_FireProjectile pitch parameter not being used by SpawnPlayerMissile when calculating the new pitch and angle from vr weapon. The angle or pitch need to be passed without changing the current player angle or pitch in order to calculate the correct new weapon position. These two angles need to be passed as player angle + offset.

[4f44d43173](https://github.com/emawind84/gzdoom/commit/4f44d431730f794da4a044ba8aa61083be3d4fc9) (Emanuele Disco, 2022-11-29)
> - A_FireGrenade will use weapon position and angle for grenade offset and velocity. also added player velocity to the final grenade velocity.

[caefcd3f2f](https://github.com/emawind84/gzdoom/commit/caefcd3f2fe32c69f25eb2e36be6c0d76cfc3d9d) (Emanuele Disco, 2022-11-27)
> - fixed P_AimLineAttack returning wrong target found from player angle instead of weapon angle. The returned pitch will still be the player pitch since we need this angle for the next lineattack call, returning the weapon pitch might be the best thing but we need to change how the next lineattack handle this value), since autoaim is disabled in vr we don't really care about it at the moment.

[04b8e04fed](https://github.com/emawind84/gzdoom/commit/04b8e04fed89c8a239e8bb03c321f811004a1462) (Emanuele Disco, 2022-11-27)
> - fixed sigil weapon third form attack wrong angle and pitch causing all the missile to fire with the same angle and pitch

[c223bb0c4f](https://github.com/emawind84/gzdoom/commit/c223bb0c4f40850fae1f86f57ee7ccdf41e72c0e) (Emanuele Disco, 2022-11-26)
> - fixed crash just before death, caused by missing nullpointer check on player object (happening on Strife map27)

[e34ed9a4ca](https://github.com/emawind84/gzdoom/commit/e34ed9a4ca6f64baafe4be48b7a3ec753404ee7c) (Emanuele Disco, 2022-11-25)
> - fixed A_SpawnItemEx - the player velocity has to be added after the product for the actor speed

[766b8042f6](https://github.com/emawind84/gzdoom/commit/766b8042f650207c6c18868b093d14940b690132) (Emanuele Disco, 2022-11-25)
> - removed unnecessary invocation of OffhandDir and AttackDir from A_Recoil

[c550d38f90](https://github.com/emawind84/gzdoom/commit/c550d38f903c85de13d4b5b053edf8508d49e07f) (Emanuele Disco, 2022-11-25)
> - removed aimflags from P_SpawnMissileAngleZSpeed, SpawnMissileAngle and SpawnMissileAngleZ (these are not player actions, so we don't need to send the offhand flag) - P_SpawnMissileAngleZSpeed restored the function and removed the overrideattackpos for vr weapon, this is an npc action. - A_FireGoldWandPL2 replaced invocation of SpawnMissileAngle with SpawnPlayerMissile

[cd7429add9](https://github.com/emawind84/gzdoom/commit/cd7429add9c41cfef13a591c9e7c2f96f433eb92) (Emanuele Disco, 2022-11-25)
> - fixed A_FireMacePL1 and A_FireMacePL2 to work with weapon pos, angle and pitch

[ef5fa00aa9](https://github.com/emawind84/gzdoom/commit/ef5fa00aa935927301dc5964cda2cfff5d821907) (Emanuele Disco, 2022-11-25)
> - added missing alflags to AimLineAttack for: A_CustomPunch, A_Saw, A_FAxeAttack, A_Punch

[2877717bcf](https://github.com/emawind84/gzdoom/commit/2877717bcffe3fe71a11e654d317dac050b2dbf5) (Emanuele Disco, 2022-11-24)
> - fixed movement on lift when going down airfriction is applied to velocity making the player sliding (the issue is present with momentum enabled) - smothed the vertical movement when on lift, the platform should be more stable when moving on the lift

[9a43b8511d](https://github.com/emawind84/gzdoom/commit/9a43b8511d98e4fca6fee01e8ccc3933baefb136) (Emanuele Disco, 2022-11-23)
> - fixed bug when moving a weapon to the other hand, don't pick the next weapon if it has twohanded flag A twohanded weapon was still picked up causing the immediate deselection of the moved weapon. If I am moving a weapon to the other hand I would like to use it right away.

[662bd6b646](https://github.com/emawind84/gzdoom/commit/662bd6b64699510fcef10e9d18a59cf459dee101) (Emanuele Disco, 2022-11-23)
> - replaced OffhandDir and AttackDir where possible

[c17286220f](https://github.com/emawind84/gzdoom/commit/c17286220f61c8ffc68e76f2100a62a103ffec5d) (Emanuele Disco, 2022-11-22)
> - fixed bug when momentum is disabled, the player vertical velocity is zeroed before touching the floor, this prevent lava and such floors from inflicting damage to the player.

[774689619e](https://github.com/emawind84/gzdoom/commit/774689619e7a0dc3fda0fcb2e7da822ba43902e1) (Emanuele Disco, 2022-11-22)
> - fixed A_Recoil and A_ChangeVelocity not being able to change the player velocity when the vr_momentum is false. Added a new property to player_t called keepmomentum that can be used when changing the player velocity. When vr_momentum is true the velocity is kept to 0 to prevent the momentum but some actions like A_Recoil and A_ChangeVelocity will not work correctly since the velocity get immedately reset to 0. When keepmomentum is true the momentum will work as intended until the velocity go back to 0.

[a067ccaca9](https://github.com/emawind84/gzdoom/commit/a067ccaca9df5a184864253fda20661b8fe5d218) (Emanuele Disco, 2022-11-22)
> - replaced nullpointer check for A_StopSound, A_PlaySound and A_StartSound with ACTION_CALL_FROM_PSPRITE definition

[924860c4ab](https://github.com/emawind84/gzdoom/commit/924860c4ab742ffc0c809d897c27bae9e0a6c216) (Emanuele Disco, 2022-11-22)
> - disabled A_SetPitch and A_SetAngle for the player In vr these two actions just make sick the player

[722c225a69](https://github.com/emawind84/gzdoom/commit/722c225a69732c85df294a9a728227c60549a452) (Emanuele Disco, 2022-11-22)
> - fixed A_Recoil use the weapon angle to correct the player position

[f82fa3dc1e](https://github.com/emawind84/gzdoom/commit/f82fa3dc1e5e217ad1ec3e810a1a5acc47f5bdbd) (Emanuele Disco, 2022-11-22)
> - fixed A_ChangeVelocity when called from a weapon use the weapon angle to correct the velocity of the player

[88596f757a](https://github.com/emawind84/gzdoom/commit/88596f757ae53fd7122690808c7e991e4719d17a) (Emanuele Disco, 2022-11-20)
> - added missing nullpointer check for DPSprite object (degression f70642c9bab5ce3fd6fb27f6aed330eacdd32e35)

[68fe4b4d6c](https://github.com/emawind84/gzdoom/commit/68fe4b4d6c78b1263e6b8fb6b3950a6cea5279df) (Emanuele Disco, 2022-11-20)
> - RailAttack will use offset_xy (weapon roll is not used to calculate the offset) - Added controller vibration and haptic event to RailAttack - A_FireProjectile spawnofs_xy will be calculated with the weapon yaw angle - A_FireBullets Spawnofs_xy will be calculated with the weapon yaw angle

[3996993116](https://github.com/emawind84/gzdoom/commit/399699311618df9172c05d412ae4bfbfd8c31bef) (Emanuele Disco, 2022-11-19)
> - fixed A_CustomPunch not sending offhand flag to LineAttack

[cb52cabc74](https://github.com/emawind84/gzdoom/commit/cb52cabc745aab66a6a9281407974ad5a2da49ea) (Emanuele Disco, 2022-11-19)
> - SpawnPlayerMissile will properly handle x, y offset parameters (these values are applied to the missile position as they are without any recalculation based on the actor angle, so relative offset position need to be calculated before calling the function) - Changed A_SpawnItemEx to spawn actor from weapon position instead of player position when called by a weapon (VR fix)

[c2daaa36ae](https://github.com/emawind84/gzdoom/commit/c2daaa36ae545b70322603dece6f4e3d16a92e41) (Emanuele Disco, 2022-11-17)
> Revert "- separated sound channel between left and right weapon, this should prevent random sound cut originated from the offhand weapon when using dual wield." Many changes are not necessary since I changed the A_StartSound function directly. This is not a complete revert of this commit since some changes are still valid. What remain are reorder of A_StartSound call after the DepleteAmmo call.

[02e9c340b0](https://github.com/emawind84/gzdoom/commit/02e9c340b099ee5678bb7e7f595fe59774f9887c) (Emanuele Disco, 2022-11-15)
> - cleaned default bind files (removed most of the binds that are not used with controllers) - added binds profile for dualwield gameplay (default) - added binds profile classic for vanilla gameplay - added binds profile pre 1.3.0 for reference

[d76b4c3b54](https://github.com/emawind84/gzdoom/commit/d76b4c3b54d06d744bb3e1e6ecab559bf07217f7) (Emanuele Disco, 2022-11-15)
> - added useflechette key binding to inventory options for Hexen - show popup screens controls on Strife only

[d68fdc0c97](https://github.com/emawind84/gzdoom/commit/d68fdc0c9785007ad7493c15b9345c57d55baea9) (Emanuele Disco, 2022-11-15)
> Merge remote-tracking branch 'origin/g3.3mgw' into questzdoom-v3.88-r11

[6848f21a28](https://github.com/emawind84/gzdoom/commit/6848f21a282d5377d42f1f19cd47b85a91cedd2c) (Emanuele Disco, 2022-09-01)
> - added three options under vr options menu to move and scale a weapon sprite, usefull with mods that don't have 3d weapons available, when the weapon sprite is too big and not centered on the controller.

[f521284d45](https://github.com/emawind84/gzdoom/commit/f521284d45d903fcf69bd745dcc71d5350e40478) (Christoph Oelckers, 2021-06-29)
> - MBF21: implemented thing flags.

[353f130904](https://github.com/emawind84/gzdoom/commit/353f130904a07076d098dfaa4ae17f8ac7d8f7cc) (Emanuele Disco, 2022-11-15)
> - fixed nightvision not affecting skydome and global fade effect - removed uGlobalFadeMode value 3 not used anymore

[2225991ac0](https://github.com/emawind84/gzdoom/commit/2225991ac0ece6ba65dce3c6b53ff6241af0b10b) (Emanuele Disco, 2022-11-10)
> - disabled clock and unclock on android portals have issues when using this functions, other classes might have similar problems so I am just disabling the execution. No clues where is the problem. Clock and Unclock are used to benchmark render time.

[be2e382223](https://github.com/emawind84/gzdoom/commit/be2e382223162307e42241bfae85a3297bb0c822) (Emanuele Disco, 2022-11-10)
> - the player sprite on mirror will not rotate and will always face the player. In VR when looking in a mirror the sprite of the player turns in an inconsistent way. We don't really need to see us rotate in the mirror right?

[05518ac00d](https://github.com/emawind84/gzdoom/commit/05518ac00dba8fc5b5c39f4a5af2684492008d0d) (Emanuele Disco, 2021-08-05)
> - fixed profiling time for portal

[5e75759cea](https://github.com/emawind84/gzdoom/commit/5e75759ceafcf2e25181ff263d43c99bf9167724) (Emanuele Disco, 2022-11-09)
> - scaled down default values for dynamic lights

[f5081d8e49](https://github.com/emawind84/gzdoom/commit/f5081d8e497afbca8718a3438d30d2b5c2eab888) (Emanuele Disco, 2022-11-10)
> Merge from g3.3mgw

[dd296e274f](https://github.com/emawind84/gzdoom/commit/dd296e274f7346078e302fc34eab4663f449d740) (Emanuele Disco, 2021-07-27)
> - changed the out of buffer message to debug log change the option developer to see debug logs

[f041bd3835](https://github.com/emawind84/gzdoom/commit/f041bd3835fc062e469880d1d8e9f2846e444534) (Emanuele Disco, 2022-03-23)
> - restored label noautoaim since still present in gameplay options - changed UBO and SSBO labels

[0270c8cdd9](https://github.com/emawind84/gzdoom/commit/0270c8cdd9f34f60752457c61a33a0b49e079d91) (Emanuele Disco, 2022-11-09)
> - fixed compilation errors from previous commits

[515fe8fa4f](https://github.com/emawind84/gzdoom/commit/515fe8fa4f2173b5ea9b6df27e8944e8a0cacf1a) (Emanuele Disco, 2021-07-17)
> - moved gl_buffer_size to global config

[58d1c591aa](https://github.com/emawind84/gzdoom/commit/58d1c591aa0f91c8ca9186b16a5e3adf4e43fe4d) (Emanuele Disco, 2021-07-16)
> - added separate stats command for buffers

[a3d3800be3](https://github.com/emawind84/gzdoom/commit/a3d3800be38ee50182f6bfc74ae98535fa1f1139) (Emanuele Disco, 2021-07-16)
> - added buffer stats to renderstats

[0798d2d83b](https://github.com/emawind84/gzdoom/commit/0798d2d83b46a145729f1b49284cc938d86add09) (Emanuele Disco, 2021-07-16)
> - reverted gl_buffer_size to previous value some custom maps can fill the buffer easily

[40f77efb38](https://github.com/emawind84/gzdoom/commit/40f77efb3877f87d6382a0125de2a0d9579a865a) (Emanuele Disco, 2021-07-16)
> - reduced the vertex buffer size - added config option gl_max_lights to change the max number of dynamic lights, the default is 10000 - reduced the blocksize of UBO during binding

[dfaf5066cf](https://github.com/emawind84/gzdoom/commit/dfaf5066cff6b5b1a9051f5ea3be651fbe8b7439) (Emanuele Disco, 2021-07-11)
> - removed mobile condition for light buffer

[d6e1c18b02](https://github.com/emawind84/gzdoom/commit/d6e1c18b0296ad0cb7d9c5857aeece43cca50f9f) (Emanuele Disco, 2021-07-11)
> - Added menu option to switch between light buffer Can be selected UBO or SSBO, the default is UBO, SSBO is recommended for the Quest 2 to prevent crash with some mods. From my test UBO is faster by ~5fps.

[79918494cf](https://github.com/emawind84/gzdoom/commit/79918494cfd9f5e612123a3c146ace0013ef06c6) (Emanuele Disco, 2021-07-08)
> - fixed random crashes on Oculus Quest 2 due to lightbuffer implementation of UBO, switched to SSBO - refactored lightbuffer with changes from gzdoom - added bind to gl_scene.cpp to fix dynamic lights flickering

[1b998fc484](https://github.com/emawind84/gzdoom/commit/1b998fc484c3ca0d46b9ed1d089f8e1fe394415f) (Emanuele Disco, 2022-11-09)
> - added mirrors options

[9995795e4e](https://github.com/emawind84/gzdoom/commit/9995795e4e406b1ccfda9b1e5461d69e079fd6cc) (Emanuele Disco, 2022-11-09)
> - added option to toggle player visible on mirrors

[f06a906a00](https://github.com/emawind84/gzdoom/commit/f06a906a00d36b0309476bf33bd8ff05634be914) (Emanuele Disco, 2022-11-08)
> - fixed missing reflection when skybox is disabled or when using global fade effect

[54d6a99f82](https://github.com/emawind84/gzdoom/commit/54d6a99f821e128a0abc340cb900c0962f55ad68) (Emanuele Disco, 2022-11-07)
> - update dynamic lights after render mode is changed After changing resolution or other specific video settings, dynamic lights are not recreated

[11c5acf46c](https://github.com/emawind84/gzdoom/commit/11c5acf46c3d27fbf584fec772e07d3e4fbdbf43) (Emanuele Disco, 2022-11-07)
> - improving performance with dynamic lights


