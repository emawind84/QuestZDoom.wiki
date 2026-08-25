# QuestZDoom VR Performance Guide

There are several settings in QuestZDoom that can significantly improve performance on VR headsets and portable/mobile devices. This is a practical guide to the most important options, what they do, and the values I recommend starting with.

## Quick recommendations for Meta Quest / handheld VR

If you are using a standalone headset or an ARM-based handheld device, the most important change is usually the renderer choice:

- `vid_preferbackend = 2` (the OpenGL ES / OpenGL Lite renderer) is the recommended starting point for Quest and other mobile-oriented VR devices.
- `vid_preferbackend = 0` is the older desktop-style OpenGL path and is usually the slower option on mobile hardware.
- On mobile or weak GPU systems, the OpenGL ES / OpenGL Lite path often gives a noticeable FPS boost because it is built for lighter GPU work, 8-bit textures, and a simpler rendering path.
- If you want to check performance, try `vid_preferbackend = 2` first and then fine-tune the settings below.

This is the single most impactful change on Quest/handheld builds.

## Video Options
---

`Refresh Rate` - Change the display refresh rate directly in game.
The default value is `auto` and it will use the default display refresh or the refresh from the command line parameter `--refresh`.
Other options available are `60`, `72`, `80`, `90` and `120Hz` if the headset supports it.

Recommended approach:
- Start with the headset's native or stable refresh value.
- On many Quest setups, `72` or `90` is a good balance between smoothness and stability.
- If the scene becomes unstable or the app stutters, lower the refresh instead of forcing the highest rate.

## Dynamic Light Options
---

![image](https://github.com/user-attachments/assets/0429c3bb-5f60-4a29-8c48-acc75691da60)

Important: dynamic lights are one of the heaviest sources of performance cost in VR. If you enable them on a low-end device, they can noticeably reduce FPS, especially in large rooms, bright scenes, or when a flashlight is active. For standalone Quest and handheld devices, it is usually better to keep them disabled unless you are actively tuning them for a specific scene.

If they are enabled, a few adjustments are necessary: reduce the light count, lower the range, and keep the culling distance moderate so they do not burn too much GPU time.

`Light shadowmaps` - Keep this disabled on mobile VR. Shadowmap generation is expensive and usually not worth the cost in a headset.

`Light cull distance` - How far dynamic lights are rendered in relation to the player camera. Keeping this value relatively low can improve performance in large rooms with many lights.

Recommended starting value:
- Start around `500` to `1500` depending on the map and scene complexity.
- Lower it if you have many lights in a room or if performance drops when turning quickly.

`Light max intensity (range)` - How far a dynamic light can reach. This is very important when using a flashlight or bright light sources.

Recommended starting value:
- `600` to `1000` is a good range for VR.
- Lower values can help a lot with performance without a major visual loss.

`Max collected sub sectors` - Controls how many walls, flats, and sprites are considered for dynamic light updates. This can significantly affect CPU/GPU cost in busy scenes.

Recommended starting value:
- Keep this under `1000` in VR.
- If it is too low, you may get strange light popping or cutoff artifacts.
- This option matters a lot when moving around while using a flashlight or many light sources.

---

`Max wall lights` - Total number of lights allowed to affect walls. Lower this if the scene gets too heavy.

`Max flat lights` - Total number of lights allowed to affect flat surfaces. Lowering this helps in open rooms and large halls.

`Light range limit` - Limits how much one light contributes to the scene. This is a very useful optimization when many lights are near each other.

Recommended starting values:
- Start with the values reduced from default and tune upward only if the lighting looks too sparse.
- The goal is to keep the scene visually acceptable while avoiding "every light contributes everywhere" behavior.

![image](https://github.com/user-attachments/assets/3d438885-70b0-409e-b642-035b62657d43)

A good rule for VR is to reduce the last three options first and then adjust `Light cull distance` to avoid obvious light popping. If you lower them too much, lights may cut in and out depending on where you are looking, so keep a balance.

## Hardware Rendering Options
---

![image](https://github.com/user-attachments/assets/71da2900-6688-4785-a595-212534ed71f5)

`Storage buffer type` - Choose `SSBO` for better stability on newer/mobile setups. On some Quest 1 configurations, `UBO` may provide slightly better FPS, but `SSBO` is usually the safer default.

`Sprite Cull Distance` - How far sprites are rendered from the camera. The farther they are, the more work the GPU has to do.

Recommended value:
- Start around `2000`.
- If the scene is very busy, a lower setting can help a lot without being too noticeable.

`Wall Cull Distance` - How far walls are rendered from the camera.

Recommended value:
- Start around `3000`.
- This is a very useful optimization in large maps or open areas.

`Global fade` - Adds a fog-like fade to the entire map. This is useful when using aggressive culling and you want to hide the pop-in/pop-out effect. It also replaces the skybox with the selected fade color and can greatly improve performance when outside or when the sky is visible.

Recommended use:
- Use it when you lower wall/sprite culling aggressively.
- It helps hide the transition as distant geometry fades away.

`Global fade density` - Controls the strength of the fog/fade.

`Global fade gradient` - Adjusts how quickly the fade blends from the horizon to the scene.

`Global fade color` - Change the fade color. Black is a good default if you want a clean effect, but other colors can be used depending on the map and the look you want.

`Render the skydome` - Keep this off on VR/mobile if you want more FPS. It replaces the skybox with a cheap colored sky and can significantly reduce GPU cost.

`Reflections` - Keep this disabled. Reflections are expensive and are one of the first things to turn off on a mobile/VR build.

## Backend choice: OpenGL Lite / `vid_preferbackend = 2`

The `vid_preferbackend = 2` option is the most important addition for VR/mobile performance. This is the OpenGL ES / OpenGL Lite renderer and it is intended for weaker GPUs and headset hardware.

Why it matters:
- It is lighter than the older desktop-style OpenGL path.
- It is much better suited to standalone VR devices and handhelds.
- It is the best first target when chasing FPS on Meta Quest or similar mobile GPUs.

Recommended setup:
- If you are playing on Quest, a Quest 2/3, or a mobile-arm handheld, use `vid_preferbackend = 2` (OpenGL Lite / OpenGL ES) as the default.
- Keep the older OpenGL backend for desktop testing or compatibility scenarios only.
- Do not assume the older OpenGL backend is always better on mobile; in practice, `vid_preferbackend = 2` is usually the better performance choice for standalone VR.

## Post-processing
---

![image](https://github.com/user-attachments/assets/dd748a6a-def8-4326-a571-e30e4119734c)

Keep post-processing low or off on mobile VR. The extra fullscreen passes and tone-mapping/filtering add up quickly when the headset is already rendering two eye views.

A good starting point:
- Disable or reduce bloom, extra AA, and heavy color/tone adjustments.
- If you need a little visual polish, keep it low rather than turning everything on.

In mobile VR, the best cost/performance setup is usually:
- `vid_preferbackend = 2` (OpenGL Lite / OpenGL ES)
- `Render the skydome` off
- `Reflections` off
- `Light shadowmaps` off
- Moderate culling + moderate dynamic light limits
- Low or disabled post-processing

## Practical mobile VR tuning order

If you want the fastest way to improve FPS, do this in order:

1. Switch to `vid_preferbackend = 2` (OpenGL Lite / OpenGL ES)
2. Disable `Render the skydome`
3. Disable `Reflections`
4. Reduce `Light shadowmaps` and dynamic light counts
5. Lower `Sprite Cull Distance` and `Wall Cull Distance`
6. Enable `Global fade` if pop-in becomes distracting
7. Reduce post-processing and extra visual passes
8. Tweak refresh rate for stability and comfort

This order usually gives the best balance between visual quality and headset performance.

---
