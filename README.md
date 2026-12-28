# Volumetric Snow by denizwp

A ReShade add-on for FiveM (GTA V Legacy) that gives the game's snow real depth. Feet and tires press into it and leave tracks.

![Footprints in deep snow](images/tracks.jpg)

![Tracks in sun and shade](images/depth.jpg)

- Snow with thickness on roads, pavements, steps and low walls. Light and shadow come from the game's own picture.
- Footprints and tire tracks that stay where they are and slowly fill in.
- Appears only while the game itself has snow on the ground, whatever the weather is called, and stays out of buildings.
- Reads only what the game sends to the graphics card. It does not hook or read game code or memory.

## Requirements
- FiveM with GTA V Legacy, DirectX 11
- ReShade 6.6.2 or newer **with full add-on support**

Developed with NaturalVision Evolved on game build 3889. Also confirmed to work with QuantV. Other setups may work but have not been tested.

## Install
1. Download the zip from **Releases** and copy `volumetricsnow.addon64` into `FiveM.app\plugins`, next to ReShade's `dxgi.dll`.
2. Start the game. The snow appears as soon as the game has snow on the ground.

To remove it, delete the file.

## Use
- **Ctrl+K** turns the snow on and off. The key can be changed in the menu.
- All settings: ReShade menu > Add-ons > Volumetric Snow by denizwp.
- **Only when the game has snow** is on by default. Turn it off and raise Advanced > **Whiten ground** to have snow in any weather.

## Good to know
- Only you see the snow and the tracks. **Shared tracks** in the menu is for servers with a companion script, which is experimental and not out yet.
- Feet leave tracks only while they are visible on the screen.
- With QuantV the add-on cannot tell yet whether the game has snow, so the layer is always there. Ctrl+K hides it.
- Some servers do not allow ReShade or add-ons. Check the rules of the server first.
- **No snow at all?** Turn MSAA off in the game: Settings > Graphics > MSAA > Off. The snow cannot be drawn with it.
- Something looks wrong? `volumetricsnow.log` next to the add-on says what it was doing.

## Licenses
Uses the ReShade add-on API and Dear ImGui, see the `licenses` folder.
