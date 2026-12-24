<p align="right">
  <a href="README.md"><kbd>简体中文</kbd></a> &nbsp; <kbd><b>English</b></kbd> &nbsp; <a href="README.ja.md"><kbd>日本語</kbd></a>
</p>

![Shichirigahama Walking Simulator](logo.png)

# Shichirigahama Walking Simulator

A walkable recreation and Blender scene asset package based on Shichirigahama V5.4. The Godot Windows build and the Blender project are both released; handover materials are not included.

![Beach scene](docs/beach_anime.png)

## Downloads

| Content | File | Size |
| --- | --- | --- |
| Blender scene | [Shonan_V5.4_Blender.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Blender.zip) | 1.84 GB |
| Game core (exe / pck / instructions / screenshots / Credits) | [Shonan_V5.4_Game_Core.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Core.zip) | 328 MB |
| Game data A (files in the data root) | [Shonan_V5.4_Game_Data_A.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Data_A.zip) | 1.63 GB |
| Game data B + maps (data subfolders / map) | [Shonan_V5.4_Game_Data_B_Map.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Data_B_Map.zip) | 1.49 GB |

Extract the three Game archives into the **same folder** to restore the complete `Shonan_V5.4_动画漫游` folder. The Blender archive can be extracted on its own.

![School gate scene](docs/gate_anime.png)

## Controls

- `从海滩开始.cmd`: start from the sea-facing camera position; `Shonan.exe`: start from the original west gate.
- WASD to move, mouse to look around, scroll wheel to adjust the field of view, press the wheel to reset.
- F6 toggles anime / original shading, F cycles quality, F3 shows FPS, G toggles the grayscale check (keep it off for normal play).
- N toggles free flight (Space to rise, Ctrl to descend), H hides the UI, B opens the tour, F7 jumps to the next stop, Esc pauses and Q quits.

## Blender scene

Open `Shonan_V5.4.blend`; all images are packed into the project. Units are metric, with X east, Y north, Z up. Numpad 0 switches to the camera view. Enter frame numbers on the timeline to visit locations: 20 coast, 40 school sign, 60 classroom, 80 west gate, 100 station front, 120–160 along the railway, 180 river mouth, 220 full view along the line.

## Coverage and next steps

![Actual coverage of Shichirigahama](docs/map-coverage.jpg)

The scene is based on the real coastline and railway between Shichirigahama Station, Shichirigahama High School and Kamakura-kōkō-mae Station, extending east to the Pacific DRIVE-IN area, with another 150 m to the east and slopes and houses to the northeast kept as background. In the map, the green line marks the currently explorable area (about 0.28 km²); the gold line marks the outer area suggested for future terrain, slopes and streetscape outlines and is not walkable for now. Blue dots mark existing standalone models and orange circles mark candidates for partial remodelling; pink marks existing standalone detailed models from V4. The base map uses Geospatial Information Authority of Japan (GSI) tiles, the road network comes from OpenStreetMap contributors, and the buildings follow this project's list of 666 models.

This project is open-sourced in the hope that it will not stop here. Anyone who wants to continue can fill in the terrain, slopes and streetscape along the gold line and extend the walkable area further east and northeast, joining the whole of Shichirigahama piece by piece. You are welcome to modify, complete and redistribute it on this basis, as long as the source licenses and disclaimer are respected. May more people walk this coast to its end, slowly.

## Credits and notes

Made by the author and friend JJ. AI assistant model: GPT 6.3 Astra.

This is an unofficial fan work and does not imply participation or endorsement by any organization along the line. Geographic data comes from Kanagawa Prefecture's airborne laser survey data (CC BY 4.0), PLATEAU 3D city models and GSI tiles; materials and sky come from Poly Haven (CC0); full font and Godot license texts are in `Credits/` inside the game package. Do not use it for real-world navigation, construction surveying or commercial assets.

The cover is a flat-vector style illustration (AI-assisted, with characters and uniforms based on official designs; an unofficial fan drawing). The square icon is a pure vector redraw based on the composition of 663highland's photo of Shichirigahama High School (CC BY-SA 4.0, Wikimedia Commons), shared under CC BY-SA 4.0 as well.

## Disclaimer

- This is an unofficial personal work and does not imply participation or endorsement by any organization, railway, station or school along the line; names and marks are used for place identification only.
- For personal study, research, appreciation and non-commercial experience only. Without permission from the relevant rights holders, it may not be used for commercial purposes, commercial assets or commercial distribution.
- The scene is an artistic approximation and must not be used as a basis for real-world navigation, transit guidance, construction surveying, railway safety, or as proof of the actual state of the place at any given time.
- The attachments are the original project and Godot export files, with no installers, bundled software or malicious scripts; `Shonan.exe` is the Godot game itself — please run your own security scan after downloading.
- For geographic data and material sources, see `Credits/` in the package: Kanagawa Prefecture airborne laser survey data (CC BY 4.0), PLATEAU, GSI, Poly Haven (CC0), etc.

Release page: [v2.0.0](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/tag/v2.0.0)
