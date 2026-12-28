# Volumetric Snow by denizwp

A ReShade add-on for GTA V Legacy that gives the game's snow real depth. You sink into it a little when you walk and leave footprints behind, and cars leave tire tracks.

![Footprints in deep snow](images/tracks.jpg)

![Tracks in sun and shade](images/depth.jpg)

- Snow with thickness on roads, pavements, steps and low walls. Light and shadow come from the game's own picture.
- Footprints and tire tracks that stay where they are and slowly fill in.
- Blends softly into grass and bushes.
- Appears only while the game itself has snow on the ground, whatever the weather is called, and stays out of buildings.
- Reads only what the game sends to the graphics card. It does not hook or read game code or memory.

## Requirements
- GTA V Legacy, DirectX 11
- ReShade 6.6.2 or newer **with full add-on support**
- MSAA turned off in the game's graphics settings

Developed and tested in FiveM with NaturalVision Evolved on game build 3889. Also confirmed to work with QuantV. Other setups may work but have not been tested.

## Install
1. Download the zip from **Releases** and copy `volumetricsnow.addon64` into the same folder as ReShade. For FiveM that is `FiveM.app\plugins`.
2. Turn MSAA off: Settings > Graphics > MSAA > Off.
3. Start the game. The snow appears as soon as the game has snow on the ground.

To update, close the game and replace the old file with the new one. To remove it, delete the file.

## Use
- **Ctrl+K** turns the snow on and off. The key can be changed in the menu.
- Depth, tracks, sparkle and the rest: ReShade menu > Add-ons > Volumetric Snow by denizwp.
- **Only when the game has snow** is on by default. Turn it off and raise Advanced > **Whiten ground** to have snow in any weather.

## Good to know
- Only you see the snow and the tracks. **Shared tracks** in the menu is for servers with a companion script, which is experimental and not out yet.
- Feet leave tracks only while they are visible on the screen.
- With QuantV the add-on cannot tell yet whether the game has snow, so the layer is always there. Ctrl+K hides it.
- Some servers do not allow ReShade or add-ons. Check the rules of the server first.
- **No snow at all?** MSAA is probably on. The snow cannot be drawn with it, and the menu tells you when it is on.
- Something looks wrong? `volumetricsnow.log` next to the add-on says what it was doing.

## Changelog
### 1.2.0
- Snow no longer disappears when you aim or stand still in first person
- No more white teeth on low walls and no pits beside hedges
- Snow melts softly into grass and bushes instead of flickering
- Far fewer white dots on distant kerbs, trees and bushes
- No more flicker on distant steps
- No more white outline around people standing in front of a kerb
- The menu tells you when MSAA is on

### 1.1.0
- No more bright saw-tooth line along kerbs that lie in shadow
- Far fewer white dots flickering on distant bushes, fences and boxes
- Things standing in the snow in the distance keep a clean foot

## Licenses
Uses the ReShade add-on API and Dear ImGui, see the `licenses` folder.
