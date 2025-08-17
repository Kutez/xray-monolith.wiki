**Generally, you will only need to add `_indoor` at the end of section name for indoor support. This will only work with listed sounds below.**

Shot sounds is mainly coded from the engine side, have full support like transitioning from in to outdoor and vice versa (expect NPC). Sounds from Other sounds section don't, either full indoor or full outdoor when the indoor score surpasses a certain score (0.75)
# Shot sounds: 
[normal gun sound] - [silencer variation]
- `snd_shoot_indoor` - `snd_silncer_shot_indoor`
- `snd_shoot_actor_indoor` - `snd_silncer_shot_actor_indoor`
- `snd_shoot_actor_first_indoor` - `snd_silncer_shoot_actor_first_indoor`
- `snd_shot_misfire_indoor` - `snd_silncer_shot_misfire_indoor`
- `snd_shot_misfire_actor_indoor` - `snd_silncer_shot_misfire_actor_indoor`
- `snd_shot_first_indoor` - `snd_silncer_shot_first_indoor`
- `snd_empty_first_indoor`
- `snd_tail_indoor` - `snd_silncer_tail_indoor`: For extra tail sounds when in large indoor area.

# Others:
**Gun**
-	Any sound from Universial Animation = `scripted_snd_[...]_indoor`
-	sndShow = `snd_draw_indoor`,
-	sndShowActor = `snd_draw_actor_indoor`,
-	sndHide = `snd_holster_indoor`,
-	sndHideActor = `snd_holster_actor_indoor`,
-	sndClickMisfire = `snd_misfire_indoor`, 
-	sndClickMisfireActor = `snd_misfire_actor_indoor`, -- Jam fire sound?
-	sndEmptyClick = `snd_empty_indoor`,
-	sndEmptyClickActor = `snd_empty_actor_indoor`,
-	sndReload = `snd_reload_indoor`,
-	sndReloadActor = `snd_reload_actor_indoor`,
-	sndReloadEmpty = `snd_reload_empty_indoor`,
-	sndReloadEmptyActor = `snd_reload_empty_actor_indoor`,
-	sndReloadG = `snd_reload_grenade_indoor`, -- under barrel GL
-	sndReloadMisfire = `snd_reload_misfire_indoor`, -- unjamming?
-	sndReloadMisfireActor = `snd_reload_misfire_actor_indoor`,
-	sndSwitch = `snd_switch_indoor`, -- switch from UBGL to normal and vice versa
-	sndSwitchMode = `snd_switch_mode_indoor`, -- switch fire-mode

**Shotgun**

-	sndReload1 = `snd_reload_1_indoor`, -- reloading one round for DB shotguns
-	sndAddCartridge = `snd_add_cartridge_indoor`, -- Shotgun
-	sndOpen = `snd_open_weapon_indoor`, -- Shotgun
-	sndClose = `snd_close_weapon_indoor`, -- Shotgun
-	sndCloseEmpty = `snd_close_weapon_empty_indoor`, -- Shotgun
-	sndBore = `snd_bore_indoor`, -- Shotgun

**Explosive**

-	sndExplode = `snd_explode_indoor`,

**PDA**
-	sndShow = `snd_draw_indoor`,
-	sndHide = `snd_holster_indoor`,
-	sndShowEmpty = `snd_draw_empty_indoor`, -- PDA
-	sndHideEmpty = `snd_holster_empty_indoor`, -- PDA
-	sndButtonPress = `snd_btn_press_indoor`, -- PDA
-	sndButtonRelease = `snd_btn_release_indoor`, -- PDA
-	sndEmptyBattery = `snd_empty_indoor`,  -- PDA

**Misc item**

-	sndTurnOff = `snd_turn_off_indoor`, -- for torch
-	sndTurnOn = `snd_turn_on_indoor`,
-	sndZoomIn = `snd_zoomin_indoor`, --binocular
-	sndZoomOut = `snd_zoomout_indoor`,

