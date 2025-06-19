Recommend adding indoor sounds through DLTX.
Here is an example of a crash-free setup.
```
![wpn_ak]
snd_shot_misfire_actor_indoor = wpn_ak_snd_silencer_indoor
snd_shoot_actor_first_indoor = wpn_ak_snd_indoor
snd_shoot_actor_indoor = wpn_ak_snd_silencer_indoor
snd_silncer_shot_actor_indoor = wpn_ak_snd_silencer_indoor
snd_silncer_shot_misfire_indoor = wpn_ak_snd_indoor
snd_reload_actor_indoor = weapons\indoor_test
snd_tail_indoor = wpn_ak_snd_silencer_indoor


@[wpn_ak_snd_indoor]
snd_1_layer = weapons\indoor\akm\close_1

@[wpn_ak_snd_silencer_indoor]
snd_1_layer = weapons\indoor_test
```

Save this file as "mod_system_[your custom name].ltx". The priority for DLTX is from a to z. So z will have the highest priority.