<p align="center">
  <img src="screenshots/title.png" width="400" alt="Dead End — Neon Mile. Route 97, night shift.">
</p>

<h1 align="center">Neon Mile for Nintendo 3DS &amp; 2DS</h1>

<p align="center">
  <strong><a href="https://github.com/BryanKAdams/NeonMile3DS/releases/latest/download/Neon-Mile.cia">Download Neon-Mile.cia</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/BryanKAdams/NeonMile3DS/releases/latest">Release notes</a>
  &nbsp; · &nbsp;
  <a href="#controls">Controls</a>
</p>

**Six shells in the pump. Six infected in the first wave.** You’re working the night shift at a gas station on Route 97. Earn cash, patch up the barricades and decide when to spend your way into the store, garage and upstairs apartment. See how many waves you can survive.

<p align="center">
  <img src="screenshots/forecourt.png" width="32%" alt="Rain and neon reflected in the forecourt as the first infected approach">
  <img src="screenshots/shotgun.png" width="32%" alt="Firing the pump shotgun beside the gas pumps">
  <img src="screenshots/highway.png" width="32%" alt="The next wave on the highway beyond the station">
</p>
<p align="center"><sub>In-game captures from the 3DS build running in Azahar</sub></p>

## Install

Neon Mile is an original, single-player homebrew survival shooter. The playable demo includes one station, three weapons and endless waves. Everything you need to play offline is in the CIA.

1. [Download Neon-Mile.cia](https://github.com/BryanKAdams/NeonMile3DS/releases/latest/download/Neon-Mile.cia) and copy it to the SD card of your homebrew-enabled Nintendo 3DS or 2DS.
2. Install the file with your usual CIA installer and launch **Neon Mile** from the HOME Menu.
3. Press **A** on the first launch screen. Select **Start Run** and move or look around to start the wave.

GitHub’s automatic source archives contain this guide and screenshots. Choose the **.cia** under **Assets** to play.

## Controls

| Action | Buttons or touch screen |
| --- | --- |
| Move | Circle Pad |
| Look | Drag on the map, use the D-pad or use the C Stick on New models |
| Aim / Fire | Hold **L** / Press **R** |
| Reload / Switch weapon | **Y** / **X** |
| Jump | **B** |
| Buy or open | **A** near a prompt |
| Repair a barricade | Hold **A** |
| Sprint | Tap **Sprint** or hold **ZL** |
| Melee | Tap **Melee** or press **ZR** |
| Flashlight | Tap **Light** or press **Select** |
| Start the next wave early | Tap **Skip** during a break |
| Pause / Resume | **Start** |

<p align="center">
  <img src="screenshots/map.png" width="320" alt="Lower screen map with buttons for light, melee, sprint and centering your aim">
  &nbsp;
  <img src="screenshots/graphics.png" width="320" alt="Graphics settings with resolution, FPS, lightning flashes and HUD options">
</p>

The shotgun reloads one shell at a time. If a zombie gets close, fire as soon as a shell is loaded. Tap **Center** on the map to level your aim.

## Display settings

Open **Settings → Graphics** from the title or pause menu. Use left and right to change a setting and **B** to save and go back. You can turn off lightning flashes and show the FPS counter here.

| Mode | What it does |
| --- | --- |
| **400×240** | Default. Start here for smoother play. Use the 3D slider on stereoscopic models. |
| **800×240** | Sharper horizontal detail in 2D. Unavailable on the original 2DS. |
| **800×480** | Renders a larger image and filters it down to the display. Smoother edges at a lower frame rate. |

The same CIA supports original and New models. The number of infected on screen and your view of the station affect performance. This is a work in progress.

## Saves and troubleshooting

- Your settings and personal best are saved in `sdmc:/3ds/NeonMile/profile.bin`. An unfinished wave does not resume after you quit.
- Hold **X** when opening the game to bring back the launch screen. Press **X** there for basic mode without stereo, puddle reflections or sound. Press **A** for normal play.
- If startup stops, check `sdmc:/3ds/NeonMile/startup.txt` before opening the game again. When [reporting a problem](https://github.com/BryanKAdams/NeonMile3DS/issues), include the game version, console model, display mode and last stage shown.
- **Start + Select** exits the run and requests Game Queue on systems with that companion app installed. It can restart directly into Game Queue. On other systems the game exits normally.

## Credits

Neon Mile is part of **Dead End** by [BryanKAdams](https://github.com/BryanKAdams). Built with [devkitARM and libctru](https://github.com/devkitPro/libctru) and [citro3d](https://github.com/devkitPro/citro3d). Additional surface textures come from [Poly Haven](https://polyhaven.com/). The interface uses [Barlow Condensed](https://github.com/jpt/barlow) under the [SIL Open Font License](credits/Barlow-Condensed-OFL.txt).

Independent homebrew. Nintendo is not affiliated with this project.
