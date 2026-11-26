##Fart Tool

A cinematic demo editor for Call of Duty: Modern Warfare 2 (IW4x and IW4M) Made by Zorm

Fart Tool turns MW2 demos into a full movie-making studio: fly a free camera, build campaths, drop in actors and killstreaks, key the look of every shot, add ReShade effects and record straight to ProRes, all inside the game.

##Download & install
Download FartTool.zip from the latest release.
Close the game.
Drag everything inside the zip into your MW2 folder (the one with iw4x.exe or iw4m.exe) and replace all files.
Start the game with CINETIME.exe, load a demo, and press F1 to show or hide the editor.

##Nothing else to install: no Visual Studio, no build step, no runtimes. Starting iw4x.exe normally still plays the game without the editor.

##Updates are automatic. When a new version is out, the editor shows a notice: click Update now, then Restart to update. Your settings, scenes, keyframes and recordings are kept.

ReShade (optional): double-click Install ReShade.bat in your MW2 folder. It downloads the newest ReShade with add-on support from reshade.me and installs it as dxgi.dll. Run it again any time to update.

##Features
Camera
Free camera. Fly with F, or hold the right mouse button. Esc stops. The mouse is locked and hidden while you fly, with raw mouse input for smooth looking.
Campaths (dolly). Add nodes with K, ease in and out, keep a constant speed, and edit every node on the timeline and in the graph editor.
Orbit, first person, third person and bone cameras. Attach the camera to any bone of a player or actor, with keyable offset, rotation and FOV.
Split view. Two views side by side, each with its own camera (free, campath or the game's). Switch with Tab.
Camera shake: keyable intensity, rotation and position.
Lens flare: many presets, a light found on screen automatically or picked in the map, keyable intensity.
Lens dirt.
Red camera marker: shows where the campath camera is while you fly the free camera.
Look (every value keyable on the timeline)
Sun: color, strength and direction. The shadow glitch from turning the sun is fixed.
Sky replacement: HDRI panoramas and photos, or gradient skies (Clear Day, Sunset, Dusk, Night, Overcast). Keyable rotation, horizon, brightness, saturation, tint, opacity, exposure and gradient colors. It can match the map's lighting and add distance haze.
Filmtweaks: brightness, contrast, desaturation, tints and invert.
Depth of field: the game's, a physical lens (focus distance, focal length, aperture, bokeh blades and highlights, follow-focus on a pin), and directional or radial blur.
Quality: shadow distance, surface depth and bump strength.
Map effects: hide the map's own effects by kind.
HUD: hide or show score, icons and text.
ReShade, built in: every loaded effect listed with search ("SSR", "bloom", "reflections"...). Every value is keyable, effects can be turned on and off on the timeline, and qUINT DOF, MXAO and SSR are pinned at the top. Click on the picture to set qUINT's focus, or key the focus distance in game units for focus pulls. ReShade's depth settings are corrected for MW2 automatically.
Actors & scene
Actors: any MW2 character, head and gear, with any gun, attachment and camo, stowed weapons and akimbo.
Animations: MW2 multiplayer, MW2 campaign and Black Ops 2 campaign animation packs, in a browser with previews and favorites.
Layer a separate top half (reloads, shooting, gestures) over walks, runs and sprints.
Change top half / Change bottom half per clip.
Clips blend, loop or play once.
Paths: walk, run, sprint, crouch and strafe along paths, with automatic starts, stops and turns. Actors jump off ledges and fall with MW2's jump animations.
Free facing with keys: make actors spin or turn while they move along a path.
Events: fire (gun flash, brass and sound), hit and blood, effects on any bone, look at the camera, a point, an actor or a player, and show or hide.
Deaths: pick from all the death animations, or right-click Die. Campaign deaths fall to the ground properly.
Killstreaks as actors: Attack Helicopter, Pave Low, Chopper Gunner, Little Bird, Harrier, AC-130, Stealth Bomber, UAV, care packages, Sentry Gun and more.
They fly paths with rotors, lights, exhaust and smoke when damaged, and fire their guns and rockets.
One-click crash: right-click the map → Crash here. The helicopter spins out onto that spot with MW2's smoke, fire and explosions, and the crash is put on the timeline to move and stretch.
Props: any model from the map, placed and keyed, with keyable hide/show.
Lights: point and spot lights, keyable.
Scene effects: any loaded effect, placed on surfaces.
Crowds: copy an actor into rows of a group with a stagger.
Players: change the demo's players' death animations, loadouts and looks.
Timeline
Keys for the camera, look, ReShade and actors, a graph editor and markers.
Bullet time spans.
Select, copy, paste, duplicate and delete across rows. Full undo/redo.
The capture range, campath, actors, keys and look are saved per demo and come back when you reopen it.
Recording
ProRes video (4444 XQ, 4444, 422 HQ, 422 and 422 LT) through FFmpeg, image sequences, and depth passes.
ReShade's effects are included in recordings; the editor isn't.
After Effects export: a script that rebuilds the shot in After Effects with the 3D camera and nulls for actors and players, keyed every frame.
Record a set range, loop it to preview, and watch progress on the taskbar.
Quality of life
Works on IW4x and IW4M.
A "Your game has been fartified" welcome card (with a fart).
Searchable shortcuts (?), right-click menus in the view, and tooltips everywhere.
Crash safety: if ReShade crashes the game while it starts, the game restarts itself. A crash writes a log and a dump to iris\crashes for bug reports.
Requirements
MW2 multiplayer through IW4x or IW4M.
Windows 10 or 11.
Optional: ReShade 6.8 or newer with add-on support (use Install ReShade.bat).
Reporting problems

Send IWXMVM.log (in your MW2 folder) and anything in iris\crashes. The first lines of the log say which version you're running.

Uninstall

Delete d3d9.dll, CINETIME.exe, Install ReShade.bat and the iris folder from your MW2 folder.

Built on IWXMVM. ReShade is by crosire (reshade.me) and is downloaded from its site, not bundled.
