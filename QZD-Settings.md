There are several settings added to QuestZDoom to improve performance on VR. These is a brief explanation regarding these settings, what they do and the recommended value.

Video Options
---

`Refresh Rate` - Change the display refresh rate directly in game
The default value is `auto`, it will use the default display refresh or the refresh from the command line parameter `--refresh`.
Other options available are 60, 72, 80, 90 and 120Hz if the headset support it.

Dynamic Light Options
---

`Light shadowmaps` - better to keep disabled

`Light buffer type` - choose `SSBO` for better stability, on Quest 1 `UBO` can be used instead to improve fps.

`Light cull distance` - how far dynamic lights are rendered in relation to the player camera. Keeping this value relatively low can improve performance on big rooms with many dynamic lights. Lights behind walls do not cause any problems and they are not affected by this option.

`Light max intensity (range)`

`Max collected sub sectors`

OpenGL Options
---

`Sprite Cull Distance`

`Wall Cull Distance`

`Global fade`

`Global fade density`

`Global fade gradient`

`Global fade color`

`Render the skydome`

`Reflections`
