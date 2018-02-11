# Welcome to the wiki!

This library was designed for top-down-games but it can be used for a lot of different stuff (e.g.P platformers, etc..).

It provides the ability to load maps from 2-dimensional arrays (`map`, `map_overlay` and `walls`) with the numbers of the corresponding images in a folder, you can specefy with the variables `tile_path` and `char_path`.

The map is then loaded into a grid of "tiles". Its possible to have multiple layers of texture.

The textures in the texture-folders have to be named cronologically in numbers.<br>
(e.g.: 1.png, 2.png, 3.png, ...)<br>
No number should be skipped otherwise an error will occur.

In the "walls" array you can say, which "tiles" are able to be passed by the player.<br>
("00" for passable "01" for non-passable) (Collider)

Players, characters, NPCs, and "special" animations animations can be created
with the following code:<br>
`function animate_setup() {`<br>
    `yourPlayerName = new animation();`<br>
    `yourPlayerName.setup(ctx.canvas.width / 2, ctx.canvas.height / 2);`<br>
    `yourPlayerName.animate_idle = [1, 2];   // The standart-animation in idle`<br>
    `yourPlayerName.animate_walk = [3, 4];   // A walking animation`<br>
`}`

The parameters in the `yourPlayerName.setup` function is the position, where the player (or NPC, or whatever)
will be spawned by default.

The variable `yourPlayerName.animate_walk` is the array of frames used for the player-animation when walking.<br>
You can add as many as you want.

The variable "yourPlayerName.animate_idle" is the array of frames used for the player-animation in idle.
You can add as many as you want.<br>
You'll have to preset some stuff in the "Settings-section" in engine.js in order for everything to work, how you want.<br>
You can play around in the "Game Settings" if you wish to.

A more "in-depth" documentation is on the way..