## qzd3.88-r11 (2022-12-15)

[527b052](https://github.com/emawind84/gzdoom/commit/527b0527ee7ad9f8c164a689b6b260c12f769adf) (Emanuele Disco, 2022-12-17)
> feat: merry christmas! Added a temporary mod to experience Christmas in hell!

[b3794e0](https://github.com/emawind84/gzdoom/commit/b3794e0b4e9c9b4a52962a6c827a2acea55b9383) (Emanuele Disco, 2022-12-14)
> feat: added PrepareEnvironment JNI callback that prepare the environment - removed the chdir call and moved inside the new method where we also set the progdir variable used by ExpandEnvVars - refactored and cleaned up the activity create method

[ee42913](https://github.com/emawind84/gzdoom/commit/ee4291310c391c6af61526449809c26ef5b156f5) (Emanuele Disco, 2022-12-14)
> feat: added a reload function to the main activity that can be used to restart the game

[70c1313](https://github.com/emawind84/gzdoom/commit/70c131378def3646ee34ea6ec40b94cdb38e1483) (Emanuele Disco, 2022-12-08)
> fix: request storage permission without the need of closing the app, if it is the first time installing the app it will crash since it can't find any iwad to start the game.

[95babe9](https://github.com/emawind84/gzdoom/commit/95babe9607431d79d399a9d9fe50d9e81decbc74) (Emanuele Disco, 2022-12-08)
> feat: removed questzdoom info and credits from the cheat menu mod, moved into main menudef - also added the give all cheat under the command 'Give me everything!'

[ce1aa8a](https://github.com/emawind84/gzdoom/commit/ce1aa8ab1b0ff56d445904cb01e6a4dd9e55648a) (Emanuele Disco, 2022-12-05)
> - added three variables to offset the position of the weapon in vr

[23026e9](https://github.com/emawind84/gzdoom/commit/23026e9b5f9f81d4961e075621859cffc0216afe) (Emanuele Disco, 2022-11-26)
> Revert "- copy cheat-menu and laser-sight mods only if they are not present in the mods folder"

[570bf49](https://github.com/emawind84/gzdoom/commit/570bf494c69a762abae3fd396b93efc2797930c2) (Emanuele Disco, 2022-11-19)
> - changed event for main controller btn 2 to key BACKSPACE when dominant grip pushed


[7ebfcfe546](https://github.com/emawind84/gzdoom/commit/7ebfcfe5467b8982585df7ad7c45b95ea5522471) (Emanuele Disco, 2022-12-15)
> fix: fixed description for profile menu and moved the experimental menu after video options

[e0d781d388](https://github.com/emawind84/gzdoom/commit/e0d781d388f3b6969e4833bf8e03e8037074a3d7) (Emanuele Disco, 2022-12-14)
> feat: experimental menu can be enabled without restarting the game, by turning on the respective option in the misc menu

[94846ceef6](https://github.com/emawind84/gzdoom/commit/94846ceef6e2b49827dbee124306337fd99f9b28) (Emanuele Disco, 2022-12-14)
> fix: moved the profile menu and other wip options into the experimental menu

[ee98aeb319](https://github.com/emawind84/gzdoom/commit/ee98aeb319ffdc12cccee1ea36370130aaf545e2) (Emanuele Disco, 2022-12-14)
> feat: added menu experimental options and added the setting menu_showexperimental in miscoptions to toggle the menu

[dc425a7231](https://github.com/emawind84/gzdoom/commit/dc425a7231dde9c7213028ec553496b8e24fc18f) (Emanuele Disco, 2022-12-14)
> feat: added new option Experimental to the statement IfOption for menu definition

[1f1c1e15bd](https://github.com/emawind84/gzdoom/commit/1f1c1e15bdba17e558228ec1e647c654c7a96a4a) (Emanuele Disco, 2022-12-17)
> feat: - PrepareEnvironment is used by the java activity on start up to prepare the environment, change the current directory and set the progdir variable. - M_GetActiveProfile is used to get the active profile used before the reloading of the application.

[9dee575f16](https://github.com/emawind84/gzdoom/commit/9dee575f16b5df73dc3fad34cf7968252bb9eead) (Emanuele Disco, 2022-12-17)
> feat: Added a profile submenu to the options menu (WIP) the location will change on next commits.

[2d59a5ef44](https://github.com/emawind84/gzdoom/commit/2d59a5ef44ca16a28d72be9085e7aa9b78fa3042) (Emanuele Disco, 2022-12-17)
> feat: - added new cvar cmdlineprofile - added new CommandLineProfileMenu to list all profiles availables. - InitCommandLineProfileMenu will search for profiles availables through FileSearch.Directories and program root directory. The current implementation search for commandline.txt files properly named

[9b95cef8a3](https://github.com/emawind84/gzdoom/commit/9b95cef8a37a63738ce6a3702a4fda79f050e12c) (Emanuele Disco, 2022-12-14)
> fix: fixed indentation for some menu options

[34a8358c95](https://github.com/emawind84/gzdoom/commit/34a8358c955b7ad551f5eda0b4b85e1ecc6377f4) (Emanuele Disco, 2022-12-14)
> feat: added color parameter to Submenu option menu command

[3dec8520ac](https://github.com/emawind84/gzdoom/commit/3dec8520ac8e259bfa528df34e69ea7d9dfccc35) (Emanuele Disco, 2022-12-17)
> feat: added christmas mod just for the end of the year!

[107cb1ff8c](https://github.com/emawind84/gzdoom/commit/107cb1ff8c9114088e6f8dc0d4c6cb04cb36cffe) (Emanuele Disco, 2022-12-15)
> fix: renamed some of the menus added for questzdoom and cleaned up a little bit

[f40338e662](https://github.com/emawind84/gzdoom/commit/f40338e66281310d80e6d9a1379dec97c8d88620) (Emanuele Disco, 2022-12-17)
> fix: added missing action modifier to A_SoundVolume and A_SoundPitch degression added at commit 736acabc3a7b90e95ddd3127efffab9f2784ff7b

[888e696bb9](https://github.com/emawind84/gzdoom/commit/888e696bb9a1173cfe13315dac9802c721713fe1) (Emanuele Disco, 2022-12-16)
> feat: added questzdoom logo to info and credits menus

[3e052987b0](https://github.com/emawind84/gzdoom/commit/3e052987b064c06b11fe00a632d73103923900cd) (Emanuele Disco, 2022-12-17)
> Merge branch 'g3.3mgw'

[2c198d128b](https://github.com/emawind84/gzdoom/commit/2c198d128b4409cd3fdddb802aa8140d96434ee4) (Emanuele Disco, 2022-12-16)
> feat: moved weapons options to a separate menu under vr options menu

[ad87f31768](https://github.com/emawind84/gzdoom/commit/ad87f31768d8069ccbede90f346e1c21ecfc1314) (Emanuele Disco, 2022-12-15)
> fix: added a null check to GetConfigPath for the Args object, Args is null when this method is invoked before qzdoom is started, and we need to use FGameConfigFile to retrieve the profile name before starting the game. Also added a path to the current program directory QuestZDoom in FileSearch.Directories, this is required in order to find files and directory in the root folder of QuestZDoom

[c810e43a2e](https://github.com/emawind84/gzdoom/commit/c810e43a2e11457a2f2f2773e01cc66a4462747b) (Emanuele Disco, 2022-12-14)
> feat: added new command qzd_restart to restart questzdoom

[21cfa05a84](https://github.com/emawind84/gzdoom/commit/21cfa05a843327fb160ff10ae50b39926a726ed4) (Emanuele Disco, 2022-12-16)
> feat: added StaticPatch to OptionMenu items

[fd063be66d](https://github.com/emawind84/gzdoom/commit/fd063be66d9ca3a2796e8a1dc5e089db03627fde) (Emanuele Disco, 2022-12-09)
> fix: added new option to misc menu to enable the spawn offset for weapon action functions, disabled by default since it breaks mods using offset based on player height and position.

[b5e5d11794](https://github.com/emawind84/gzdoom/commit/b5e5d117948e59a6aadcb1f86f66d198d51a950c) (Emanuele Disco, 2022-12-09)
> fix: made vr option menu a little more concise and clear by removing redundant words

[e6db3f82f1](https://github.com/emawind84/gzdoom/commit/e6db3f82f1fde5a1c2d359b26597c7ad92988f9b) (Emanuele Disco, 2022-12-09)
> fix: wrong label for load brighmap definitions in the misc menu

[9c17d58406](https://github.com/emawind84/gzdoom/commit/9c17d5840620c21ca9bdbac46803a9171826ef18) (Emanuele Disco, 2022-12-09)
> fix: A_ZoomFactor should probably be disabled,  for now I just removed the vr_recoil check since it doesn't make much sense.

[f3be12b539](https://github.com/emawind84/gzdoom/commit/f3be12b5393444bbb8644c87812cd8281f724528) (Emanuele Disco, 2022-12-09)
> fix: replaced players[consoleplayer] with self->player for some actions

[452fd1a703](https://github.com/emawind84/gzdoom/commit/452fd1a7038095e585ca6fa73ab0fe829ea16240) (Emanuele Disco, 2022-12-08)
> fix: small change to the warning for weapon (sprite only) options

[9fdbe72a3e](https://github.com/emawind84/gzdoom/commit/9fdbe72a3e16ad0a4e89a15d45285e3db8287c31) (Emanuele Disco, 2022-12-08)
> feat: moved questzdoom info and credits into menudef - I also added myself into the credits

[b9686fe3fd](https://github.com/emawind84/gzdoom/commit/b9686fe3fdc375f1b48d97e3f028ddf6830fd146) (Emanuele Disco, 2022-12-08)
> fix: A_FireBullets changed default value for Spawnheight from 32 to 0

[0b0a6a6e95](https://github.com/emawind84/gzdoom/commit/0b0a6a6e957a01db7c0fbb6273f1117f4cd8c689) (Emanuele Disco, 2022-12-08)
> feat: added comment under Weapon (sprite only) section

[8f254be790](https://github.com/emawind84/gzdoom/commit/8f254be7909d00d5a5147bb3ac51e51bf8e72062) (Emanuele Disco, 2022-12-06)
> fix: when helding two weapons and one of them is auto firing at fast rate, the other will not be able to fire. The player property attackdown is used for both readyweapon and offhandweapon, this create the issue, added a new property for the offhand weapon and refactored the method CheckWeaponFire. Also fixed mugshot tick function so both readyweapon and offhandweapon are checked for the rampagetimer.

[a4ef6ef75c](https://github.com/emawind84/gzdoom/commit/a4ef6ef75c1ad3e7f3fd03815ccae553f11020e8) (Emanuele Disco, 2022-12-06)
> fix: added flags and channel to P_PlaySpawnSound so we can call the function passing the right weapon channel from P_SpawnPlayerMissile with flag CHANF_OVERLAP

[736acabc3a](https://github.com/emawind84/gzdoom/commit/736acabc3a7b90e95ddd3127efffab9f2784ff7b) (Emanuele Disco, 2022-12-06)
> fix: A_SoundPitch and A_SoundVolume replace weapon channel with offhand channel if invoker is the offhand weapon

[5cdf3cb7bd](https://github.com/emawind84/gzdoom/commit/5cdf3cb7bde123b2933555951bed777133f80174) (Emanuele Disco, 2022-12-05)
> - moved some dynamic light options in the advanced section

[c025764270](https://github.com/emawind84/gzdoom/commit/c02576427063d8cdd7f58c4a953a627a14d00247) (Emanuele Disco, 2022-12-05)
> - A_ChangeVelocity don't alter player velocity if vr_recoil is false

[d50ab380bd](https://github.com/emawind84/gzdoom/commit/d50ab380bd3c4c984e31c94b22c9568980c8a04c) (Emanuele Disco, 2022-12-05)
> - A_FireProjectile fixed wrong angle and pitch when called from weapon (will use the correct orientation of the weapon in vr)

[323bf21c10](https://github.com/emawind84/gzdoom/commit/323bf21c10047d4ad44d29ea27af609c0e2ec46d) (Emanuele Disco, 2022-12-05)
> - added three options under vr menu to offset the weapon position in vr

[53869a7ccc](https://github.com/emawind84/gzdoom/commit/53869a7cccd6233a4cb4925599ab4b5816cc4e40) (Emanuele Disco, 2022-12-03)
> - added rollsprite flag to PhoenixFX2 projectile and also set the roll based on the weapon orientation

[3160364faf](https://github.com/emawind84/gzdoom/commit/3160364faf64ec74a97551d39a28ca70c841cf41) (Emanuele Disco, 2022-12-02)
> - added three options to misc menu, since we can not change them from the launcher on qzd. load lights, load brightmaps and disable autoload. - removed option for IWAD selection from the menu since it doesn't work on qzd.

[22b4ecf7d4](https://github.com/emawind84/gzdoom/commit/22b4ecf7d4b42b1d25a5fd0999a9661ff7ff7daa) (Emanuele Disco, 2022-12-01)
> - A_FirePhoenixPL2 will use weapon orientation for x y offset

[a17125622f](https://github.com/emawind84/gzdoom/commit/a17125622f8e56a1045f28197fe50a6b56ba97f8) (Emanuele Disco, 2022-12-01)
> - A_ThrowGrenade will use weapon orientation to calculate grenade position and velocity

[b2b4b1a43e](https://github.com/emawind84/gzdoom/commit/b2b4b1a43e81a9cd8fde4cf994174dcc0e09488b) (Emanuele Disco, 2022-11-29)
> - P_RailAttack will use weapon position, yaw, pitch and roll for the offset_xy and offset_z properties.

[7401d798e8](https://github.com/emawind84/gzdoom/commit/7401d798e8d83dea4085c8da7677bd9177922987) (Emanuele Disco, 2022-11-29)
> - changed LineAttack to handle offset x, y and z properties using yaw, pitch and roll from vr weapon. LAF_ABSPOSITION and LAF_ABSOFFSET flags are not affected by the new logic and mantain the original behavior.

[10be6c9dfd](https://github.com/emawind84/gzdoom/commit/10be6c9dfd247c9aac02124ea4b240961a8e4dc0) (Emanuele Disco, 2022-11-29)
> - added new flag CVF_RELATIVETOWEAPON to A_ChangeVelocity. When using this flag the velocity vector will be changed in relation to the weapon angle, yaw and roll. The default behavior is retained when this new flag is not passed. CVF_RELATIVE will override the new flag and player angle will be used instead so it should not be used together with the new flag.

[77738e7210](https://github.com/emawind84/gzdoom/commit/77738e72103ca50f002673b10de26e42f57cf66f) (Emanuele Disco, 2022-11-29)
> - A_SpawnItemEx added new flag SXF_RELATIVETOWEAPON. When this flag is passed to the action, current weapon position, yaw, pitch and roll will be used for the position offset and velocity calculation. The default behavior is retained and player angle will be used to calculate the offset and velocity when this new flag is not passed. SXF_ABSOLUTEPOSITION, SXF_ABSOLUTEVELOCITY and SXF_ABSOLUTEANGLE are ignored when sending the new flag.

[088e22a492](https://github.com/emawind84/gzdoom/commit/088e22a4922e8fec600515bc56ffbe9fcef00b17) (Boondorl, 2022-12-15)
> Extended MENUDEF Functionality

[2043cec8b1](https://github.com/emawind84/gzdoom/commit/2043cec8b11d47e2a45e5b0bd4d23489fa49e2ca) (Emanuele Disco, 2022-12-09)
> fix: added missing english label for sv_alwaysspawnmulti

[119cf90ae2](https://github.com/emawind84/gzdoom/commit/119cf90ae203a98f9dd7da9a08b74a0c5e988e78) (Rachael Alexanderson, 2020-10-26)
> - add sv_alwaysspawnmulti to the menu

[40cf21e172](https://github.com/emawind84/gzdoom/commit/40cf21e17233e3c58c040fb6a162f9cc1a99879a) (Rachael Alexanderson, 2020-10-26)
> - add 'sv_alwaysspawnmulti' dmflags2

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


