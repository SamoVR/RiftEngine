# Changelog

Every release of RIFT. The newest is at the top; the editor's updater and the
GitHub release page show the section of the version being installed.

RIFT is in **beta**: versions are 0.x until the engine is complete.

## 0.9.1

- **Smaller textures** in File > Build Game (off unless ticked): the JPG photos of a game go in as KTX2 pictures (Basis Universal), about a quarter of the size, and load straight into compressed video memory. Canyon's 75 MB of photos become 21 MB; they look a little softer. Normal and height maps stay as they are. A project's pictures can also be `.ktx2` files.
- **New starter templates** in place of the old examples: **Obby** (six stages, checkpoints in order, a best time), **Coin Collector** (coins, a shop for speed and jump, a save that keeps both) and **Tile Fall** (a lobby and rounds on tiles that drop; the last one standing wins). Each is small, works from the first Play, and its scripts find parts by tags and attributes, so copying a part adds to the game. Baseplate and Canyon stay. Brookfield, Crystal Isles, FPS Range, Test Track and the Scripting Showcase are no longer templates (they stay in RIFT's source as test scenes).
- Each body of water has its own waves: they grow with the open water around them, so a pond or a lake stays calm in the same world as a rough sea (realistic water, `WaterWaveSize` from 0.25).
- Occlusion culling keeps working while the camera moves (it stopped after a metre before), and nothing pops in late behind an unanchored part or a character as it moves away. Only an anchored part a script moves can still uncover something a frame late.
- Videos recorded with `RiftPlayer --record file.mp4` have the game's sound: mixed frame by frame with the pictures, so it stays in step however slowly the frames are drawn (nothing plays out loud while it records).
- Normal maps are kept compressed in video memory too (BC5: x and y, a quarter of the size), and so are the terrain's pictures (colour an eighth, relief a quarter): about 100 MB less for Canyon's terrain alone.
- `RIFT_GL_DEBUG=1` (an environment variable) writes what the graphics driver reports about RIFT's drawing into the log, for finding problems on one kind of graphics card.
- `MaxForce = math.huge` and the other limits (`MaxTorque`, `MaxHealth`, `Health`, any property whose name starts with Max) take `math.huge` as "no limit", as in Roblox. Before, the script stopped with "must be a finite number".
- Fixed: a `LinearVelocity`, `BodyVelocity`, `VectorForce` or `BodyForce` in a character did nothing, so Roblox dashes, flying and jetpacks did not work. They move it now, from a Script or the player's own LocalScript, and a character's `AssemblyMass` is the whole character's.
- Fixed: an Explosion's `BlastPressure` pushed parts but never characters, the player's own included. It throws them now, as in Roblox, a joined player's too (also with Check movement on). `BlastPressure = 0` still pushes nothing.
- Fixed: on Intel (and other non-NVIDIA) graphics, fire and smoke quietly used the simpler look without the moving air, ever since 0.7: one of the moving air's shaders would not compile there. It compiles now, and on Intel graphics it no longer swells into a white dome (the driver read the wrong part of the air's speed). On those cards the moving air still stays off until its speed has been measured there (`RIFT_GPU_AIR=1` turns it on). The editor's Output now says when that is so, and warns when Windows gives RIFT a laptop's built-in graphics instead of its faster card (the moving air needs the faster one: choose High performance for RIFT in Windows Settings > System > Display > Graphics). The log names the card RIFT draws on.
- The Insert menu offers every object a script can make. Missing before: **ForceField**, Accessory, BodyColors and HumanoidDescription (now under Characters), AlignOrientation, LineForce, Torque, Weld and the old body movers, Actor, UnreliableRemoteEvent, MaterialVariant, Camera, and BrickColorValue, CFrameValue and RayValue.
- Parts whose material has a look of its own in MaterialService (a MaterialVariant set for the whole material) are drawn much faster: 30,000 of them took 57 ms a frame, now 11 ms.
- `TextButton.Modal` and `ImageButton.Modal`: while such a button shows, the mouse is free in first person, as in Roblox, so a menu can be clicked. Before, first person always held the mouse in the middle.
- An NPC holds a tool: `EquipTool` on its Humanoid (or a Tool put in its Model) puts the tool in its right hand, as in Roblox. Before, it stopped the script with "EquipTool only works on a player's Humanoid".
- `RiftPlayer --hidden` opens no window, not even the loading screen, and plays no sound: the game runs and `--screenshot-at` still takes its pictures, for checks while someone else uses the computer.
- Ambient occlusion close up is smooth: it is worked out at a half or a third of the size, and it was stretched back plainly, which left a dotted grain on rounded surfaces and stair-steps along outlines (under a character's chin). It is brought back to full size by depth now, so it stays on the surface it belongs to, and it takes up to three times the samples where its radius covers much of the screen.
- Light in foggy air no longer leaves a dark, stepped seam round a character or a pillar in front of it: it is worked out at half size, and was mixed across outlines; now only what is about as far away as each pixel counts.
- Fixed: sunlight in the air (Lighting.VolumetricLighting) leaked up to three studs through walls and ceilings, a grey haze inside dark rooms whose outer side is in the sun.
- **A new character**: smooth, rounded body parts and a new face in place of the blocks, with smoother idle, run, jump and fall animations. It is the same R15 rig underneath (part names, joints, sizes, hit boxes, accessories, ragdolls and multiplayer as before), each part drawn by a `SpecialMesh` from `engine:character/`. The whole arm is now the skin's colour and both torso parts the shirt's, as Roblox's body colours are. R6 stays blocks.
- `SpecialMesh` (Roblox): in a part, draws it as a model file (`FileMesh` with `MeshId`, at its own size times `Scale`) or as a Brick, Sphere, Cylinder, Head or Wedge (the part's Size times `Scale`), moved by `Offset`. The part still collides as its own box. Before, it was not supported.
- The compressed copies of pictures moved from the roaming profile to `%LOCALAPPDATA%\RIFT\texture cache`, and the folder is kept under 512 MB (the pictures used longest ago go first). The old folder is removed once.
- Fixed: `PathfindingService` could lead characters straight through a wall, as a "jump": it only looked whether there was ground on the other side. It jumps where there is room to: over a gap, or over something as low as `AgentJumpHeight`; otherwise the way leads round.
- Fixed: a `Sky` whose pictures arrived late or were replaced lit the world and its reflections as before, though the sky itself changed. And with a six-picture sky, terrain under a roof took one of its pictures for the map of roofs.
- **Light goes through portals** as through an open door: with `Lighting.PortalLighting` on (off by default), the sun, the sky and the lamps of the place behind a portal shine out of it, onto the floor and into the hazy air, with the shadows of what stands on either side. A character that walks through goes from light to dark bit by bit. `Portal.PassesLight` turns it off for one portal.
- Fixed: whatever was halfway through a portal had a line one or two pixels wide where the opening cuts it, and so had the floor at the threshold.
- Fixed: the Effects editor listed some sections of settings twice (Data, Appearance), and Dear ImGui then drew a red "conflicting ID" message over them. Each section is there once now, with all of its settings. The same message can no longer show up in a released RIFT.
- Fixed: a character that a script puts in the world (a bot, an enemy) could sink into the floor by up to three studs, because it had no body for up to half a second.
- Fixed: a character turned by a script (`HumanoidRootPart.CFrame = CFrame.lookAt(...)`, `PivotTo`) to face towards +Z was turned back to front, and so was one that came in at a `SpawnLocation` turned that way.
- **Portals that change your size**: with `Portal.ChangesSize` on (off by default), whatever goes through grows or shrinks as much as the one opening is higher than the other. Walk into a door and step out of a cliff-sized one as a giant, with steps, jumps, tools, sounds and camera to match, and walk back to be yourself again. Characters, tools and loose parts, online too; `PortalScale` tells scripts how big something has become.
- Fixed: online with Check movement on, a joined player who walked through a portal could be put back for a moment, since the host only saw them far from where they had been. Their machine now says which portal they went through, and the host checks that they were at it.
- Fixed: `Path:ComputeAsync` held up the whole game while it searched, up to 50 ms for one long way, so every bot that looked for one made the picture stutter. A long search now goes on over several frames, about 2.5 ms in each however many characters look for a way, and the script that asked waits for it, as in Roblox.
- Fixed: fire and smoke with moving air made about seven frames a second take three times as long in places with many roofs or walls overhead (looking for what is open to the sky took 26 ms of the graphics card). In the temple of Firefight with eight fires the longest frames went from 36 ms to about 23 ms.
- Fixed: `Simulated` off on a Fire, Smoke or Explosion did nothing on graphics cards that work out the moving air themselves (NVIDIA): it still got moving air. It is the cheaper picture now, as Properties says.
- **Firefight**, a starter for a first-person shooter: a flooded temple and a night train rushing through the desert to fight in, an automatic rifle and a marksman rifle held in real hands, bots on both teams, and a sandbox menu (`Tab`) that starts a match, puts bots where you look, makes them harmless or changes the map. Hitmarkers, a kill list, recoil, sliding and reloading are all scripts you can change, and the server checks every shot, so it works online as it is.
- Fixed: `workspace:Raycast` and `Mouse.Target` hit every character as one capsule and always named its `HumanoidRootPart`, so a script could not tell a head from an arm. A ray now hits the part it goes through (`Head`, `RightHand`, an accessory with `CanQuery` on), and passes beside a character where there is nothing, as in Roblox. With `RespectCanCollide` it still hits the capsule.
- `UICorner.CornerRadius` takes both halves of a `UDim`, as in Roblox: `UDim.new(0.5, 0)` is a circle or a pill at any size (in the editor: `CornerScale`). Before, the first number was ignored. Large round shapes are really round instead of having 48 corners, and a `UIStroke` can be up to 1000 pixels thick.
- Fixed: a lamp right at the camera (a torch in the player's hand or head) left black dots on what it lit, and so could any surface looked at exactly head on.
- Stars at night are round points of different brightness. They were small squares.
- Fixed: a character that walked through a portal could face the wrong way for one frame.

## 0.9.0

- **Compressed textures**: colour, roughness and AO maps stay compressed in video memory (BC1, or BC3 with see-through pixels), an eighth of the size: Canyon's rock and cliff maps take 26 MB instead of 208 MB. The first load compresses them and keeps the result in the user folder's "texture cache", so later loads skip decoding the pictures. Normal maps and terrain layers are kept as they were.
- **Occlusion culling**: a solid part wholly hidden behind walls, hills or other parts is not drawn. In Brookfield at street level that is up to a third of the town's parts. A part a moving wall uncovers shows a frame or two late.
- Fixed: a glint one pixel wide, there for a single frame, no longer flashes through the bloom.
- `SpringConstraint` has `LimitsEnabled`, `MinLength` and `MaxLength`: it stops hard at those lengths, however weak or strong the spring.
- **UniversalConstraint, CylindricalConstraint, PlaneConstraint and TorsionSpringConstraint**: drive shafts, drills and suspension legs, things that stay on a flat plane, and doors that close by themselves.
- A **ForceField** is visible: a shimmering bubble around its character, unless `Visible` is off.
- Fixed: a model's `PrimaryPart` set by a script is there in its clones and for the players too, nil takes it away, and in Properties it is picked from parts instead of attachments.
- Fixed: a hinge's or slider's motor kept running after a script set `ActuatorType` back to None.
- **UITextSizeConstraint** keeps `TextScaled` text between `MinTextSize` and `MaxTextSize`.
- **Rich text**: turn on `RichText` and tags in a label's, button's or text box's Text change how parts of it look: bold, italic, underlined, coloured, bigger, outlined, highlighted and more. `ContentText` reads it without the tags.
- Text can be typed out letter by letter (`MaxVisibleGraphemes`), end in dots where it does not fit (`TextTruncate`), and have its lines further apart (`LineHeight`).
- Wrapped text aligns each of its lines, not only the block, and a `UIPadding` in a text element keeps the text off its edges.
- **AutomaticSize**: GUI elements as big as their text and what is inside them, and `AutomaticCanvasSize` for scrolling frames. `TextService:GetTextSize` and `GetTextBoundsAsync` measure text as it is drawn.
- **Flex layouts**: a `UIListLayout` can wrap into more rows, fill or spread out free room (`HorizontalFlex`, `VerticalFlex`, `ItemLineAlignment`), and a **UIFlexItem** lets one element grow or shrink. `UIGridLayout` has `FillDirection`, `FillDirectionMaxCells`, `StartCorner` and alignments. Both say how big they came out (`AbsoluteContentSize`).
- **CanvasGroup**: a frame that fades, tints and rounds its corners as one picture with everything in it.
- **Models collide as they look**: a new MeshPart's `CollisionFidelity` is `Default`, its exact shape while it is anchored and up to 8 convex pieces while it moves, so chairs, arches and rings that fall keep their hollows (`PreciseConvexDecomposition`: up to 24). MeshParts already in your scenes stay as they were.
- Fixed: rays, `Touched` and collision groups did not know which MeshPart they had met when its `CollisionFidelity` was Hull or PreciseConvexDecomposition.
- Fixed: `PlanarReflections` on water no longer jump when the middle of the view leaves the water while some of it is still in the picture.
- Fixed: in a narrow script editor, the path or error at the bottom ran into the cursor's position.
- **Check movement** (Project Settings > Engine limits, off by default): online, the host refuses a joined player's moves through walls or higher than a jump, and puts the character back on their screen too.
- **Terms of Use**, version 3: the part about privacy now covers RIFT Launcher accounts, what friends can see, and crash reports. RIFT asks you to accept them once more.
- **The script editor warns of values of the wrong type** as you type: `local speed: number = "fast"`, a call that gives a string where a typed parameter wants a number, or `part.Anchored = "yes"`. Only plain values, and only where it is sure.
- **A debugger for games that run on their own**: Test > Attach Debugger stops Run in Player, or a build made with "Testers can attach the debugger", at the editor's breakpoints, on the same screen as Play. Run in Player with breakpoints set attaches by itself. RiftPlayer takes `--debug` and `--debug-wait`.
- **The tutorial makes a whole first game**: the part you place becomes a goal (Write It for Me puts in the script, or type your own), you play and walk to it, and touching it shows "You win" on the screen. It ends on Build Game.
- **Densities are the real ones**: water is 1, Plastic 0.7, Wood 0.35, Ice 0.92, Metal 7.85, as in Roblox. Before, every material's was 1.43 times that, so Plastic and Ice sank in water like stone does. Parts that go by their Material are all 30% lighter than before (so among themselves they fall and push as they did); a part with its own Density weighs as before. `GetMass()` and `Mass` are the part's own weight by its shape (they gave its box's, and everything welded to it); `AssemblyMass` is all of it. Scripts reading `Density` get the Material's when the part has none of its own, and switching CustomPhysicalProperties on starts from the Material's values.
- `Terrain:FillBlock`, `FillBall` and `FillCylinder` too big for one edit are an error a script sees (and can `pcall`), not only a warning in the output.
- Fixed: a sea with waves (WaterWaveSize over 0.25) mirrored the world only in patches where a wave crossed its middle height, with dark lines between them. The whole wavy surface mirrors now.
- Fixed: a game (or the editor) without its `data` folder says so instead of crashing.
- **Camera paths for cutscenes and trailers**: a **CameraPath** holds **CameraKey**s (a place, a direction and a field of view at a time), and the camera flies smoothly through them. In the editor, **Add Key** makes a key from the view, **Preview** flies the view along the path, and the path is drawn while it is selected. A LocalScript plays it with `:Play()` (the camera goes back when it ends), and `RiftPlayer --camera-path Intro --no-gui --record intro.mp4` films it without the game's GUI.
- **Videos of a game**: `RiftPlayer "My Game" --run-for 20 --record trailer.mp4` records the run at a steady 60 frames a second, however slow the PC is, or every frame as a picture. No sound yet.
- **Solid shapes from scripts**: `part:UnionAsync(parts)`, `SubtractAsync` and `IntersectAsync` join, cut and overlap parts while the game runs, and `GeometryService` has the same. The result is a MeshPart that is its own shape: saved, copied and sent to players with no file to keep. The editor's Union is faster too, and only faces that are really cut get more triangles.
- **Games in more languages**: a **LocalizationTable** names a `.csv` file with a row for each text and a column for each language, and GUI text and prompts are shown in the player's language, `Score: {1}` included. **Collect Texts** fills the file from a scene, tests can run in any of its languages, and players pick theirs in the settings. `LocalizationService`, `Player.LocaleId` and `AutoLocalize` work, and Japanese, Chinese, Korean and Thai are drawn with Windows' own letters.
- **Menus with a controller**: Select goes to a game's buttons; the left stick or the D-pad moves from one to the next, A presses, B leaves, and lists scroll along. A game's own menu starts on its first button. `GuiService.SelectedObject`, `Selectable`, `SelectionOrder`, `NextSelectionUp` and the rest, `SelectionImageObject`, `SelectionGained` and `SelectionLost` work as in Roblox. Pressing Select again gives the pointer, as before.
- Fixed: a copy of a model has its own `PrimaryPart`, a copied BillboardGui its own `Adornee` and a copied IKControl its own `Target`, when those are inside what was copied; they pointed at the original's.
- **Buoyancy**: loose parts float or sink in terrain water by their Density, bob and settle, carry what stands on them, and drift where the water flows. `EnableFluidForces` turns it off for a part.
- **Collision groups**: put parts in groups with `CollisionGroup`, and say which groups pass through each other in World Settings > Collision Groups or with `PhysicsService`. Rays and overlap checks can go by a group too.
- What scrolls in a ScrollingFrame is never smaller than the frame, as in Roblox: `CanvasSize` 0 across is the frame's own width.
- The Canyon example uses all of RIFT's graphics features again (global illumination, reflections, ambient occlusion, volumetric light, tessellation, temporal anti-aliasing, clouds, sun rays), and its bushes are no longer black.
- Docs: where a built game saves its DataStores, and the list of what RIFT has of Roblox's API, are right again.
- Fixed: the sun's glow and its rays no longer shine through walls, cliffs and models that hide the sun.
- Fixed: `PlanarReflections` left out the sky, so water and polished floors mirrored a black one with a hard edge.
- **Better water**: with realistic lighting, water has moving ripples and gusts of wind, threads of light on its bed, and shows lamps on its waves. A `WaterWaveSize` from 0.25 to 20 makes deep water a sea, with high waves, foam and light in their crests, while shallow water by the shore stays calm. Water is as good seen through a portal.
- Fixed: in a recorded video or a run with `--fixed-timestep`, scripts that need long for a frame finish it. They were put off to later frames as in a live game, so the camera and what it films fell behind.
- Fixed: `TemporalAntiAliasing` drew a thin bright line around things and hardly calmed the noise in shadows and hazy air. Its frames now really blend into one, also far from the middle of the world.
- **Seamless portals**: what is seen through a portal is lit, reflected, blended and glowing exactly as if you stood there, with real water, shadows, smoke, ambient occlusion and light in the air, and nothing changes in the frame you go through.
- **LightingZone**: a part with its own sun, sky, haze, weather, bloom and colour correction for everyone inside it, and for whoever looks in through a portal. For dimensions, caves and rooms where it is always night.
- **Saves are whole or not at all**: scenes, terrain, scripts, project settings, animations and save slots are written beside the old file and then swapped in, so a crash or a full disk leaves the old one. A save that fails says so. Terrain or a DataStore file that could not be read is set aside instead of being overwritten.
- **Data stores**: two stores whose names differ only in signs or capitals (`Inv.v1`, `INV_V1`) no longer share a file, and a script gets an error when its data could not be saved or read.
- **Players cannot crash a server**: a message no RIFT would send ends that player's connection, not the game. Prompts and click detectors count only when the player is alive and in reach.
- `Player:Kick` puts off the player it is called on, not everybody, and tells them the reason.
- A player the server teleports stays there, and what is taken out of the world leaves it for the players too.
- Fixed: handlers that destroyed what their event was about (a tool, a prompt, a seat, a character) could crash the game.
- Fixed: scripts could crash RIFT through the metatables of its own types, stopped threads, deeply nested tables or JSON, and a full memory. `getmetatable` gives "The metatable is locked" for them, as in Roblox, and the time limit counts inside metamethods and sorting too.
- A table that holds itself can be sent through events and remotes (the inner one arrives as nil), a finished tween can be played again, and `x = -i` before a label is no longer a syntax error.
- Fixed: huge, infinite or far-off numbers given to terrain functions damaged memory. `WriteVoxels`, `FillRegion`, `ReplaceMaterial` and `FillWedge` show at once and reach the players.
- A project from someone else cannot make RIFT read files outside its folder through odd asset paths.
- A game with several scenes finds them by name whatever the case, also when built. Closing a server's window runs `BindToClose` first.
- Uninstalling with "remove settings" keeps your saved models, presets, plugins and game saves.
- Fixed: Restart in the pause menu used the menu of the game it had just ended, and changing a sound's effects while it played could crash.
- Fixed: a ViewportFrame could draw with a MaterialVariant that was just destroyed, and crash.
- Fixed: a damaged glTF model with endless nesting could end RIFT; it is reported now.
- Fixed: the grid was missing in the 3D view when something was drawn before it a certain way.
- Fixed: a part with textures lost them, or did not fade, as soon as its `Transparency` was above 0.
- Fixed: a Decal on glass with only the sky behind it was not seen.
- Fixed: a Highlight, even one switched off, hid decals on a Viewmodel.
- Fixed: `Terrain:Clear()` left the plants of a Scatter in the air, and terrains of closed scenes stayed in graphics memory.
- Fixed: copies made in the editor (Duplicate, Paste, Toolbox) point at their own parts: a pair of portals leads to each other, a model has its own `PrimaryPart`.
- Fixed: grouping, ungrouping or moving a Folder moved the parts in it, and a part copied from inside a model was pasted somewhere else.
- Fixed: undoing the delete or ungroup of several objects puts them back in their order.
- Fixed: Reset to defaults in Preferences forgot which projects are trusted, and trusted every recent one at the next start.
- The script editor no longer warns about `Players`, `RunService` and the other ready-made names, `goto`, names used only inside backtick text, function types, `<T>`, a text box's `CaptureFocus`, or methods of things it only guessed from their name.
- Fixed: a part put into a moving part during play had no physics.
- Fixed: a character that was limp when it was loaded again or destroyed could not go limp again, or did not come back.
- Fixed: an imported FBX animation moved the hips about 28 times too far, and turned an R6 character's legs by the knee.
- **Better smoke**: it is lit evenly without seams, white smoke is white in the shade too, and it has lumps with light and shade instead of a smooth blob with an edge.
- Fixed: Neon glows without a `BloomEffect` when `Lighting.HDR` is on, as it was meant to.
- **One bar at the top instead of two**: the menus, the place's name and your account are in the window's title bar. Dragging, double-clicking, snapping and the snap layouts over the maximise button work as everywhere in Windows. Preferences > Appearance > Menus in the title bar turns it off and brings Windows' own bar back.
- Icons in the editor: the Output's warnings and errors have theirs back (a `?` stood there), and every + is one size and lines up in menus.
- Ticked boxes are violet like everything else that is on, not blue.
- Explorer rows are higher and easier to hit, and its right-click menus have the same spacing as every other menu.
- Project Settings keeps Save in sight in a low window (the settings scroll), and the buttons in Preferences no longer lie on top of each other: Project Settings and World Settings moved to the list on the left.
- Properties in a narrow panel no longer draws Open Script over the object's name; World Settings says what its first lines are.
- **Faster big worlds**: 30,000 parts that stay still take a third of the time they took in every frame, 100,000 less than half.
- **Faster portals and lamps**: many portals in view, or many `Volumetric` lamps, in a world of many parts take less than half the time.
- Fixed: an explosion with a very large `BlastRadius` stopped the game for over half a second.
- Fixed: a StarterCharacter whose Humanoid has `Archivable` off crashed the game. The default character is used, and the Output says why.
- Fixed: closing the editor during a test with players could crash it.
- Fixed: terrain textures needed OpenGL 4.2; everything runs with 3.3 again.

## 0.8.11

- Gentle motion: Home and Preferences pages fade and rise into place, the ribbon's buttons fade in when you change tabs, and its buttons sink a little when pressed.
- Home and the setup read "RIFT Engine" with only the version under it.

## 0.8.10

- **The Echo logo**: RIFT's icon, window icon, setup, banner and website logo, and the start card, which now reads "RIFT Engine" with the version under it.
- **New sounds**: footsteps, landing, jumping, climbing and dying are recorded sounds now, with several footsteps that take turns so walking never repeats one. The editor has its own quiet sounds for playing, stopping, saving, finished builds and errors; Preferences > Viewport > Interface sounds turns them off or sets their volume. All are CC0, from Kenney (data/legal/SOUNDS.txt).
- Ctrl+Shift+T opens again the script tab you closed last, at the same line.
- The status bar shows when there are unsaved changes, and how long ago you last saved.
- RIFT finds RIFT Launcher in its new place (RiftLauncher.exe in Programs\RiftLauncher) as well as the old one. The website links go to samovr.github.io.

## 0.8.9

- The rest of the new editor look: a RIFT start card (the Shift mark on violet), recent projects as picture cards on Home, Output's Info, Warnings and Errors counters, a Perspective, Lit and Snap bar over the 3D view, a script Outline beside Properties with a Lua status line, and outline icons in the Explorer.

## 0.8.8

- **Signing in is required again** while RIFT is in closed beta: the editor opens for someone signed in to RIFT Launcher, updates come through the launcher, and a host admits only players its launcher can check. Optional sign-in from 0.8.7 stays in the code, one switch away, for later.

- **Build Game for Steam and for testers.** Build Game asks what the build is for: a folder, a `.zip` named with the version to send to testers, or Steam, which puts the game in `content/` with a SteamPipe build script and `upload.bat` for steamcmd. The Steam app and depot IDs are kept with the project.
- **Report a Problem and the guides open in RIFT Launcher**: the bug report form gets this version and the end of the log, and the Editor Guide and Scripting Reference open in the launcher's docs. Without the launcher (or with an older one) they open on GitHub as before.

- **A new look and a new logo.** RIFT's mark is now Shift: two slanted planes, in the editor's icon, window, home screen and the program's .exe. The editor's colours follow the new design; the menu bar shows the project and scene (with a dot for unsaved changes), its git branch and your account; Assets and the Toolbox sit as tabs beside the Explorer in a new layout; and the home screen has a sidebar with the pages, Preferences and the website, under a welcome heading with the search, Open and New project.

## 0.8.7

- **Signing in is optional.** RIFT opens and does everything without an account or RIFT Launcher: build, script, play, export and host. Signed in, you also get the community Toolbox, your avatar, invites and crash reports through the launcher. A copy on a computer without the launcher tells you when a new version is out, and a host without the launcher lets players join as guests.
- `VoxelGrid:LoadVox("assets/house.vox")`: a MagicaVoxel model into a grid, with its colours and its scene's layout, ready to carve and break.
- **Building with voxels in the editor**: with a VoxelGrid selected, **Build with voxels** in the corner of the viewport adds cubes of voxels where you click and drag, in the colour and size you pick; Shift+click or Erase takes them away. Every stroke is one undo step.

## 0.8.6

- **Samo Launcher is now RIFT Launcher**, wherever RIFT names it. Nothing else changes: RIFT finds launchers of either name.
- **Badges**: `BadgeService` works in games started from RIFT Launcher, as in Roblox, from Scripts: `AwardBadge(userId, badgeId)`, `UserHasBadgeAsync(userId, badgeId)` and `GetBadgeInfoAsync(badgeId)` (`Name`, `Description`, `IsEnabled`). A badge is named by its key, a string, where Roblox uses a number. They work for the player signed in on that machine; for anyone else they warn and return `false`. In the editor, or without the launcher, nothing is awarded: the output says `BadgeService: would award <key>`.
- **Crash reports from games**: after a crash, RiftPlayer and games started from the launcher hand the report to RIFT Launcher on their next start, which asks the player before sending it. A built game started any other way can have a **Crash report URL** (Project Settings > Game): it then asks the player once, and sends the report's text (never the crash dump) there only on a yes. A no is remembered for that game.
- A game started from the launcher tells it which RIFT version, game version and graphics card it runs on. Crash reports from the editor say which graphics card too.
- A launcher older than this answers none of these: the game carries on without them.

- **VoxelGrid**: a part made of small coloured cubes that scripts change while the game runs, for walls that break and things built voxel by voxel. `SetVoxel`, `GetVoxel`, `Fill`, `Carve` (a ball of them, for explosions) and `SplitLoose`, which turns what no longer holds on into pieces of their own that fall. Drawn and collided 32 voxels a side at a time, with faces of one colour joined; a changed chunk is meshed again on a worker thread, and players are sent only the chunks that changed. Saved with the scene. In Insert > Parts.
- Profiler: the editor's own previews (the Effects and Materials panels' preview, the Toolbox's pictures) are one line of their own and no longer counted in Prepare and Effects; Touches and deaths is split into Scripts, Characters and Animation; the Frame row has column headings.
- **Profiler**: a box over the 3D view that says where each frame's time goes: the game's systems (physics, scripts, characters, GUI, network, sound), every render pass with its time on the processor and on the graphics card, its draw calls and triangles, and the slowest scripts. **Ctrl+F6** in the editor (View > Profiler) and in RiftPlayer (also in the Esc menu's settings).
- New `Texture`, as in Roblox: a Decal that repeats over a part's face, with `StudsPerTileU`, `StudsPerTileV`, `OffsetStudsU` and `OffsetStudsV`. `Decal.ZIndex` (and `Texture.ZIndex`) now works: the higher one on a face is on top.
- MagicaVoxel **.vox** files import as MeshParts, with their palette's colours (import, the Assets panel, or `MeshId`). Faces of one colour are joined, so a large model stays light; a file with several models keeps its layout, and `assets/town.vox#2` is one of them.
- Loose parts at rest: `part:IsSleeping()` says whether one is asleep, and `Workspace.SleepThreshold` and `SleepDelay` say how still, and for how long, it must be first.
- `Workspace.RenderDistance`: parts farther from the camera than this many studs are not drawn, for places with thousands of parts. 0, the default: no limit.
- `part:Fracture(point, { Pieces, Seed, Impulse, Anchored })` breaks a part into pieces that fit together, smaller near the point, and returns them. They keep its colour, material and speed, collide as they look, and can be broken again. For every part shape and convex MeshParts; what breaks, and when, is the game's own Lua.
- **Hot reload**: save a Script, LocalScript or ModuleScript while the game plays in the editor, there or in another editor, and it starts again at once, with the scripts that use a changed module. Its threads, connections and callbacks end first; the world, `shared` and `_G` stay, and the new `script.Reloading` event lets a script hand over what it needs. With a syntax error the old version keeps running. Preferences > Playing turns it off.
- **Viewmodels**: first-person arms and weapons that never go into walls. `Viewmodel` on a Model in `workspace.CurrentCamera`, or on a Tool, draws it over the world with `Camera.ViewmodelFieldOfView`, still lit and shadowed by the world.
- **Cars**: a new `WheelConstraint`, a wheel on a spring with a tyre that grips: suspension, friction, `MotorTorque`, `BrakeTorque` and `SteerAngle`, all set by scripts. A braked car stands still on a slope, and stiff springs never shake. The new **Test Track** example has a car to drive, with its script.
- **Particles on the graphics card**: a ParticleEmitter with more than about 500 particles moves, sorts and builds them there, up to 32768 instead of 4000, with every property, flipbooks too. Cards without OpenGL 4.3 keep the old way. New Orientation `GroundAligned`, flat on the ground under the emitter, and `Brightness` above 1 with `LightEmission` now really glows.
- **Light in the air**: `Volumetric` on a PointLight or SpotLight shows its light in the air, a glow or a beam, as thick as `Atmosphere.Density`. Walls stop it. Off by default.
- **Light that bounces**: `Lighting.GlobalIllumination`, with Technology Future. A red wall in the sun lights the floor beside it red, Neon lights what is near it, and reflections of what is on screen are finer. Off by default; players can turn it off in the Esc menu.
- **Live link** (Preferences > Scripts, off by default): programs on this computer can look at and change the open scene and its scripts, play it and take pictures. `tools/rift_mcp.py` offers the same as an MCP server. It listens on 127.0.0.1 only and asks for a token that is new each time.
- **Packages**: a ModuleScript saved to the Toolbox with a version and the packages it needs. The Toolbox's new Packages tab installs and updates them, with everything they need, and `require("name")` loads them.
- **Script editor: finding.** Enter and F3 go to the next match, Shift+Enter and Shift+F3 to the previous one, and the box keeps the focus until Esc or a click elsewhere; it used to let Enter through into the script. Typing searches from the cursor. Replace changes matches only, and can replace with nothing. Ctrl+Shift+F opens Find in Scripts from a script too.
- **Animation Editor**: animates glTF models by their bones as well as Motor6D rigs, opens the animations in the model's own file, adds markers for `GetMarkerReachedSignal`, and shapes the move between two keys with Bezier handles in the Curves view (a new **Bezier** easing).
- **Editor top bar**: Play and the player count are one framed group after the tabs, and Stop takes the same place. Tools and toggles that are on are tinted instead of filled, the place's name is shown once, with a dot while it has unsaved changes, and panels have no second close button.
- **Script editor: writing.** Enter after `then`, `do`, `else`, `repeat` or `function()` indents the next line and adds the `end` or `until`. Find marks every match and says which one you are at. The selected word is marked everywhere in the script. Ctrl+G goes to a line.
- Script editor: a script changed outside the editor while suggestions were showing no longer crashes it.
- Script editor: Ctrl+Z works after the file was changed outside, and after Replace All. The bar's Undo and Redo change the script itself, not only what is shown.
- Script editor: closing brackets and quotes are typed over, apostrophes in words are not doubled, and Backspace removes an empty pair. Enter after a word typed in full makes a new line instead of taking a longer suggestion.
- Script editor: moving, cutting, deleting and adding whole lines work in the first column and on the last line. Shift+Insert pastes. Rename Variable reaches `..name` and takes only names. Built-in scripts cannot be changed by Cut or Rename.
- Fixed: the hint in an empty panel (Output, Toolbox, the searches) was drawn one letter per line.

## 0.8.3

Fixes and gaps found while building a Teardown-like game in RIFT.

- **Physics: cars steer, and what is joined stays joined.** Every joint in the world used to be made anew whenever any part was added or removed, so hinges lost their angle and motors their push many times a second in a game that spawns debris. Joints are now kept, and only the ones that changed are made. A Servo starts from the angle its hinge is at; changing a motor's speed or target no longer remakes it.
- Parts joined by WeldConstraints never push each other apart, and keep the place they were welded at. Welded wheels, doors and cargo no longer lag behind or fly off a turning body.
- A speed, a mover or a CFrame given to one part is the whole welded assembly's, as in Roblox. A car with a light root part and its weight welded on now turns; only the light part was pushed before, and the rest pulled it back.
- A light part between two heavy ones (a steering hub between a car and its wheel) no longer folds under the weight.
- `BodyAngularVelocity`, `AngularVelocity` and the other turning movers turn a part that stands on the ground at the speed asked for, when their torque is enough to beat the friction.
- **Animations from .glb and .gltf files.** `Animation.AnimationId = "assets/robot.glb#Walk"` plays on an Animator, on skinned MeshParts and on models of separate parts. No Motor6D is needed.
- **Vertex colours** of .glb and .gltf models (`COLOR_0`) show.
- **Your own fonts**: `FontFace = Font.new("assets/fonts/Title.ttf")` (.ttf or .otf), or FontFile in Properties.
- `ImageRectOffset` and `ImageRectSize` work: one picture can hold many icons.
- The first model put on a MeshPart that still has its default size gives the part the model's size, in scripts and in Properties as when a model is dragged in. New `MeshPart.MeshSize` says that size.
- Skinned models stand in their skeleton's rest pose, as in other programs, rather than in the raw positions of their mesh. A few models may turn or change size.
- `Attachment.Orientation`, `WorldOrientation`, `WorldCFrame`, `Axis` and `SecondaryAxis` (and their world versions) can be set by scripts.
- `CFrame.new(x, y, z, qX, qY, qZ, qW)`.
- New GUI elements do not clip their children, as in Roblox (`ClipsDescendants` is off, except on a ScrollingFrame). Elements in saved scenes look as they did.
- `utf8.upper` and `utf8.lower` change letters with accents too; `string.upper` keeps to A to Z, as in Roblox.
- Scripts saved with a byte order mark (by some Windows editors) load.
- Surfaces a few hundredths of a stud apart no longer flicker through each other in the distance (graphics cards with OpenGL 4.5). Surfaces in exactly the same place still do, as in Roblox.
- Smoke, fire and explosions cost the processor less in places with many parts: the parts around the smoke are looked for five times a second, not at every step.
- Built games are smaller: the files in a .riftgame are compressed with zstd instead of zlib (models about 40% smaller, mesh data 30%, uncompressed WAV sounds 25%). Games built with earlier versions still run.
- Smoke and fire no longer depend on the order the graphics card happens to work in: parts of the smoke read their neighbours while those were being worked out.
- **RiftPlayer for testing**: `--size 1280x720`, `--windowed`, `--fullscreen`, `--no-pause-on-blur`, `--fixed-timestep [rate]` and `--screenshot-at 2.5:shot.png` (as often as you like).

## 0.8.2

- Scripting Showcase: the flag stood right by the spawn and filled the top left of the player's first view; it is now at the pad's far corner, past the shelter. The ridge's steep faces are Rock, not Sandstone.

## 0.8.1

- Graphics redone to work like Roblox's. Every machine lights a place the same way, and the quality presets change only what it costs (shadow resolution, how far things are drawn, resolution), never the look. Low and Ultra now give the same picture.
- `Lighting.Technology` (Voxel, Compatibility, ShadowMap by default, Future) and `EnvironmentDiffuseScale` / `EnvironmentSpecularScale`, as in Roblox. Future adds highlights from point and spot lights.
- The expensive extras are the game's choice, and all are off until a game turns them on in Lighting: `AmbientOcclusion`, `ScreenSpaceReflections`, `PlanarReflections` (mirror floors and water), `VolumetricLighting`, `AutoExposure`, `TemporalAntiAliasing` and `Tessellation`. Places that saved one of them on keep it. RiftPlayer's and the editor's settings can still turn them off on a slow machine.
- Only Neon parts and a `BloomEffect` glow. Bright sunlit white no longer blooms, and the picture is less washed out.
- Fixed: white or black blocks that could appear after a bad frame (NaN guards in the temporal blend and the bloom); white minimaps and over-bright ViewportFrames; textures on the ground missing on some presets; Grass too bright and saturated; terrain materials with their own hard-coded shine.
- New `Sky` (in Lighting): six pictures, `SkyboxBk`/`Dn`/`Ft`/`Lf`/`Rt`/`Up`, which also light the world, with `CelestialBodiesShown`, `StarCount`, `SunAngularSize` and `MoonAngularSize`.
- New `MaterialService` and `MaterialVariant`: textures (`ColorMap`, `NormalMap`, `RoughnessMap`, `MetalnessMap`, `StudsPerTile`) for a material. A part uses one by name with `BasePart.MaterialVariant`, or every part and the terrain of a material do through `MaterialService.<Material>Name`, as in Roblox.
- The sky below the horizon is the horizon's haze, never the black of a dark Ambient.
- Rooms built of parts with a roof get no light from the sky inside, as caves in the terrain don't.
- `ScreenGui.ScreenInsets` and `SafeAreaCompatibility`, as in Roblox; `IgnoreGuiInset` is ScreenInsets said another way. The chat sits under the top bar. Every ScreenGui RIFT ships (examples, Toolbox, docs) was checked: HUDs no longer sit under the chat, the player list or the backpack.
- Names come from the platform only. The editor's Join box and RiftPlayer's Your name box are gone, and so are `--name` and the saved name. Guests in a Debug build are Guest 1, Guest 2 and so on.
- The editor has a **Command Bar** under the Output panel: Lua run on the scene being edited (up to 16,000 characters at a time), with the plugin API plus `rift.terrain` (`fillBlock`, which can be turned, `fillBall`, `fillCylinder`, `fill`, `replace`, `seaLevel`, `clear`, `brush` for the Terrain Editor's brushes, and `top` for the ground's height under a point), `rift.find`, `rift.children`, `rift.clone` (one instance or several together), `rift.destroy` and `rift.select`. Up and Down recall what was typed. Ctrl+Z undoes a change; all the terrain edits of one run are one undo step.
- The Terrain Editor has a **Region** tab: set a box by numbers or around the selection, then Fill it, Replace one material with another, fill what is empty with water (Sea Level), or Clear it.
- Workspace.GravityDirection now applies to NPCs too: they fall that way and walk on what has become the floor. Climbing and swimming go against gravity, whichever way it pulls.
- New Baseplate projects look like Roblox's Baseplate: a 2048-stud grey plate with an 8-stud grid (a MaterialVariant you can change), a Sky and an Atmosphere.
- Every material has relief, as Roblox's do: bricks stand out of their mortar, plank seams and slate plates are sunken, cobbles are domed. On parts and on terrain.
- The Terrain Editor's Region box is drawn in the 3D view while the Region tab is open.
- The bundled examples are re-lit for the new lighting: the Canyon's floor is no longer black in shade, Crystal Isles' pond is blue, and the rest use OutdoorAmbient.
- Scripting Showcase rebuilt in the editor's Command Bar (the steps are in tools/showcase_rebuild): new terrain for the rim, the crater, the ridge, the frozen falls and the mine; a more lived-in outpost (water tower, fence, crates, barrels, solar panels, bunks); crystals in the crater, cairns on the ridge, a fishing hut on the ice, rails and lanterns in the mine. The waterfall is no longer see-through, and the lighting is the default.

## 0.8.0

- Removed character features that scripts do better, as in Roblox. Each has a ready-made script in Insert > Gameplay that goes into StarterCharacterScripts:
  - `LedgeGrabEnabled` (StarterPlayer, Humanoid): the **Ledge Grab** LocalScript.
  - `FallDamageEnabled`, `FallDamageMinSpeed`, `FallDamagePerSpeed`: the **Fall Damage** Script.
  - `HealthRegenRate`, `HealthRegenDelay`: the **Health** Script, like Roblox's default Health script.
  - `SprintEnabled`, `SprintSpeed` (StarterPlayer, Humanoid) and holding Shift to run: the **Sprint** LocalScript. Sprint is opt-in now: new places walk only.
  - `CrouchEnabled`, `CrouchSpeed` and `Humanoid.Crouching`, with the C key: gone, with no script in their place.
- Scenes saved with those settings load without warnings. If they used ledge grab, fall damage, health regeneration or sprinting, the matching script is added to StarterCharacterScripts with the old values as its attributes, so they play as before.
- `game:Win` and `game:Lose` and their win/lose screen are gone. `game:Message` stays. `Player:Kick` still stops the game for that player with its message.
- The Finish Line in Insert > Gameplay shows each player's time with `game:Message` instead of ending the game.
- RiftPlayer's settings have no Sprint and Crouch keys any more, and the World Settings panel no longer shows a sprinting jump distance.
- The default Animate script plays the run animation above 20 studs a second, so a sprint script that raises `WalkSpeed` runs.
- `Humanoid.PlatformStand` works: the character stops walking, jumping and turning by itself and is moved only by physics and scripts, in the `PlatformStanding` state.
- DataStoreService does what Roblox's does: `GetOrderedDataStore` with `GetSortedAsync` pages (leaderboards), `ListKeysAsync`, `GetGlobalDataStore`, scopes, and `DataStoreKeyInfo` (`Version`, `CreatedTime`, `UpdatedTime`, `GetUserIds`) from `GetAsync`, `UpdateAsync`, `IncrementAsync` and `RemoveAsync`. Roblox's limits and errors (keys and names up to 50 characters, values up to 4 MB, no functions or Instances), so `pcall` patterns work. Stores saved before keep working.
- DataStores are saved on the player's computer, in `%APPDATA%\<game>\DataStores` for a built game (copied once from where 0.7 kept them). Files are written whole and then swapped in, so a crash can't leave half a save.
- Play in the editor uses DataStores only with **Enable Studio Access to API Services** on, in Game Settings > Security (off by default), like Roblox Studio. Off, every DataStore call fails with Roblox's error, so playtests never touch saved data.
- `Humanoid:SetStateEnabled` and `GetStateEnabled` work: a state that is off is never entered (Jumping, Climbing, Swimming, Running, Freefall, Dead; `ChangeState` too). Both work from the player's LocalScript and from the server. Non-player characters too.
- Minimaps. A Camera made by a script is a camera of its own (before, setting one's CFrame or FieldOfView moved the player's view): put it in a ViewportFrame as its `CurrentCamera` and the frame shows its parts from there, and its `WorldToViewportPoint` works too. ViewportFrames with a narrow field of view see far enough for a map from high up.
- New ready-made **Minimap** LocalScript (Toolbox or Insert > Gameplay; it goes into StarterPlayerScripts): the Workspace's `Map` folder from above, turning with the camera, with a marker for every part tagged `Waypoint`. SCRIPTING.md has a short example to build your own.
- The home screen is in sections: Home shows a few recent projects, templates and examples, each with a link to its own page (Projects, Templates, Examples), and the Samo Launcher account, updates and guides at the side. One search box in the top bar searches the page that is open. Templates installed from Samo Launcher are with the templates, not the examples.
- The Esc menu is made of parts: a Players page (online), **Reset Character** (pressed twice, as in Roblox), and buttons a game adds with `MainMenu:AddButton(name, text, callback)` (RIFT). `StarterGui:SetCore("ResetButtonCallback", false or a BindableEvent)` works like Roblox's, and `SetCoreGuiEnabled(PlayerList, false)` also hides the Players page.
- Samo Launcher, more: a game started from the launcher knows which game it is (the launcher's token says so), and with that:
  - **F2** opens a friends overlay: friends online, **Invite** while hosting, **Join** a friend hosting the same game, and short messages.
  - While a game hosts, friends see in the launcher that they can join it; Join there starts the game and joins.
  - `SocialService:PromptGameInvite` and `CanSendGameInviteAsync` work (from LocalScripts).
  - `riftengine://play/<game>` and `riftengine://join/<game>/<address>` links open games through the launcher.
  - None of it is needed: a game started any other way works as before, and F2 does nothing.
- The editor can hand a crash report and its crash dump to Samo Launcher, which asks before sending them (Preferences > Updates, off by default). Otherwise the GitHub issue as before.
- New example, **Scripting Showcase**: an outpost on a canyon rim and four zones to drive out to (a low-gravity crater, a windy ridge, frozen falls, a mine lit by its fires). Scan samples, sell them, buy tools, build onto the outpost, string ziplines, and it saves. Solo or co-op, about 18 minutes, and every system is a script to read, laid out as a Roblox game would be (server Scripts, a LocalScript and ModuleScripts, remotes, tools, DataStores).
- `game:BindToClose(function)` (server): runs when the game shuts down, so a game can save everyone. The functions run together, may yield (`DataStore` calls, `task.wait`), and have 30 seconds in all, as in Roblox.
- `ProximityPromptService` fires `PromptTriggered`, `PromptTriggerEnded`, `PromptButtonHoldBegan`, `PromptButtonHoldEnded`, `PromptShown` and `PromptHidden` for every prompt, so one script can handle them all.
- `workspace:ApplyWorldPreset(name)` (RIFT): applies a World Settings preset, built in or the game's own `presets/<name>.riftpreset`. From a Script it changes everyone's world; from a LocalScript only that player's.
- Setting `workspace.Gravity` in a LocalScript changes how that player's character falls and jumps, as in Roblox, where each client moves its own character (a low-gravity room for one player).
- `UIListLayout` takes Roblox's `Enum.HorizontalAlignment` and `Enum.VerticalAlignment`, and a `UDim` for `Padding`.
- `Workspace.GravityDirection` (RIFT): which way gravity pulls. Characters stand against it, on ceilings and walls: they walk, jump, climb steps and turn their camera the same as on the ground, and turn over smoothly when it changes. From a Script it is everyone's gravity, loose parts too; from a LocalScript it is only that player's character, like `workspace.Gravity`. Online, everyone sees a player upside down.
- `Humanoid.FloorMaterial` works: the material under the character's feet (a part's, or the terrain's), `Air` while jumping, falling, swimming or climbing.
- The Scripting Showcase's crater has real gravity-flip pads: step on a violet pad and you fall up onto the underside of the rock over it, walk about up there, and the pink pad turns you back. Its Grapple puts you on top of the pillar, its waterfall is scrolling Beams, and the ice is slippery without crampons.
- Caves are dark. Under terrain there is no sky light and no outdoor ambient (`Lighting.OutdoorAmbient` lights only what is open to the sky), so a cave is lit by its own lights, and auto exposure brightens a dark place only part of the way.
- Terrain: each `SurfaceAppearance` for a terrain material changes only that material, as a Roblox MaterialVariant does (before, it changed every material of its group). Up to four per place.
- Fixed: the toolbox Car and Go Kart had their steering and suspension attachments facing the wrong way (and a load warning).
- The F2 friends overlay's buttons line up.

## 0.7.10

- Ragdolls. With `RagdollOnDeath` on (StarterPlayer or Humanoid; off by default), a character that dies falls limp on ball-socket joints with limits per joint, in one piece, instead of falling apart. R15 and R6, and everyone online sees it. Hats still fall off.
- `Humanoid:ChangeState(Enum.HumanoidStateType.Physics)` ragdolls a living character, and `GettingUp` stands it back up where it lies.
- `Humanoid.RequiresNeck` works: destroying a character's Neck kills it, unless it is off.
- `BallSocketConstraint` has Roblox's `LimitsEnabled`, `UpperAngle`, `TwistLimitsEnabled`, `TwistLowerAngle` and `TwistUpperAngle`.
- Ledge grab. With `LedgeGrabEnabled` on (StarterPlayer or Humanoid; off by default), jumping at a ledge just out of reach grabs it: the character hangs there, jump or forward pulls it up, crouch or back lets go.
- Ropes, rods and springs can be seen: `Visible`, `Thickness` and `Color`. A rope sags along its length, a spring is a coil (`Coils`, `Radius`).
- `RopeConstraint` winches: `WinchEnabled`, `WinchTarget`, `WinchSpeed`. Good for grappling hooks.

## 0.7.9

- Online, every player's name comes from their Samo Launcher account. A joining player's launcher gives it a one-time ticket, and the host's launcher checks it, so nobody can join under someone else's name or look. If it can't be checked, the join is refused with "Couldn't check your Samo Launcher account". Debug builds let the player in as a guest instead.
- One account is one player: the same account can't join a game twice.
- New: `LauncherService`. `GetPlayerInfo(player)` gives a player's username, display name, level, account id, UserId and avatar; `IsVerified(player)` says whether there is an account. Only public things, and only for players in the game.
- Playing in the editor, your player is named after your account.
- `Player.Name`, `DisplayName` and `UserId` are read-only for scripts. `UserId` comes from the account, so it is the same in every game and on every machine.
- Needs Samo Launcher with join tickets (both the host's and the joiner's).

## 0.7.8

- Fixed: a crash building the command list before the editor started (only seen in tests).
- The Explorer's right-click menu takes its commands from the editor's one list, so its names and shortcut keys always match the Edit menu.
- The viewport's eye menu has the View menu's switches, with the same names, and Walkable Areas too. It stays open so you can turn several on or off.
- World Settings in a narrow window has the links to Project Settings and Preferences at the end of its category list, as the wide window has under the tree.
- The example projects are saved in the current scene format, so they no longer say they were converted when you open them.

## 0.7.7

- **Accessories.** Hats, hair, glasses, scarves, backpacks and belts you own in Samo Launcher are on your character in Play, in games you export and online, where everyone sees them. A game with its own StarterCharacter keeps its look.
- 31 to start with, in one blocky style: Top Hat, Baseball Cap, Beanie, Cowboy Hat, Crown, Party Hat, Wizard Hat, Hard Hat, Viking Helmet, Headphones, Cat Ears, Bunny Ears, Spiky Hair, Ponytail, Long Hair, Afro, Mohawk, Bob Cut, Round Glasses, Shades, Eyepatch, Monocle, Visor, Scarf, Bow Tie, Gold Chain, Backpack, Angel Wings, Jetpack, Sword Sheath and Tool Belt.
- They fit both bodies, R15 and R6, and grow with CharacterScale. When a character dies its hat falls off, and the next one has it again.
- For scripts: the `Accessory` class, `Humanoid:AddAccessory`, `GetAccessories`, `RemoveAccessories`, `ApplyDescription` and `GetAppliedDescription`, and `HumanoidDescription.Accessories` for characters made with `Players:CreateHumanoidModelFromDescription`. The default characters have Roblox's attachment points (HatAttachment, NeckAttachment, BodyBackAttachment, ...), so accessories made the Roblox way fit.
- **The world's simulation is yours to set.** New Workspace settings: `TimeScale` (slow motion or fast forward for the whole game), `PhysicsStepRate` (60, 120 or 240 steps a second), `MaxSubsteps`, solver passes, `AllowSleep`, `LinearDamping` and `AngularDamping`, `MaxLinearSpeed` and `MaxAngularSpeed`, and how the terrain grips (`TerrainFriction`, `TerrainElasticity`). They apply while the game runs, reach everyone who joined, and start at what RIFT always did.
- **Materials have their own physics.** Ice slides, Rubber (a new material) grips and bounces, Metal is heavy: a part with `CustomPhysicalProperties` off weighs and grips as its Material does, with Roblox's values. New parts start that way; parts in games saved before keep the values they were built with. Scripts can use `part.CustomPhysicalProperties = PhysicalProperties.new(...)` and `nil`.
- **Wind with gusts, everywhere.** `GlobalWind` now gusts (`WindGustStrength`, `WindGustFrequency`) and swings (`WindDirectionVariance`), and the same wind bends plants, slants rain and snow, moves the clouds and carries particles with the new `ParticleEmitter.WindAffectsDrag`; each can be switched off (`WindAffectsSmoke`, `WindAffectsFoliage`, ...). `AirDrag` and `AirCooling` tune how smoke and flames move.
- **How characters feel.** On StarterPlayer and Humanoid: `JumpHeight` with `UseJumpPower` (as in Roblox), `AirControl`, `CoyoteTime`, `StepHeight`, `ClimbSpeed`, `SwimSpeed`, `TurnSpeed` and `PushStrength`; fall damage (`FallDamageEnabled`, `FallDamageMinSpeed`, `FallDamagePerSpeed`) and health that comes back (`HealthRegenRate`, `HealthRegenDelay`), both off unless you turn them on.
- Terrain water: `WaterWaveSize` and `WaterWaveSpeed`.
- **More of Roblox's API works**, so more scripts carry over (docs/COMPATIBILITY.md has the list):
  - The mouse knows what it is over: `Mouse.Target`, `TargetFilter`, `TargetSurface` and `Origin`, and `Idle`, `KeyDown` and `KeyUp`. `InputObject:IsModifierKeyDown`.
  - GUI elements hear `InputBegan`, `InputChanged`, `InputEnded` and `MouseMoved` while the mouse is over them.
  - Characters and players: `Humanoid.Climbing` and `Humanoid.Touched`, `Player.CharacterAppearanceLoaded` and `Player.Idled` (after two minutes without input), a `StarterGear` in each player, `Players:GetHumanoidDescriptionFromUserId`, `BodyColors`, and a `ForceField` that keeps a character from being hurt.
  - Sound and chat: `SoundService:PlayLocalSound`, `SetListener` and `GetListener`; `TextChatService.ChatVersion`, `ChatInputBarConfiguration` (hide the box to type in) and `OnIncomingMessage` (change what a message says, or who said it).
  - Physics: `Weld`, `Torque`, `AlignOrientation`, `LineForce` and Roblox's older `BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyForce` and `BodyAngularVelocity`. Movers take `Attachment0` and `RelativeTo`; `LinearVelocity` has Line and Plane modes; `AlignPosition` follows an `Attachment1`, with `MaxVelocity` and `RigidityEnabled`; `VectorForce.ApplyAtCenterOfMass`; `WeldConstraint.Active`.
  - New classes: `CFrameValue`, `BrickColorValue`, `RayValue`, `WedgePart`, `CornerWedgePart`, `UnreliableRemoteEvent` and `Actor`.
  - And `RBXScriptSignal:ConnectParallel`, `Terrain:FillWedge`, `Trail:Clear`, `Smoke.Opacity`, and `typeof` says "BrickColor".
- A `VectorForce` in an Attachment that is off the middle of its part now also turns the part, as in Roblox (`ApplyAtCenterOfMass` is off unless you turn it on).
- **World Settings** (View menu, World on the ribbon): gravity, physics, characters, wind, the sky and the rules of the game in one window, with search, Basic and Advanced, a reset button on whatever you changed, how high and far a jump goes, and a warning when settings work against each other. **Presets** (Moon, High gravity, Zero gravity, Windy, Storm, Arcade and your own) show what they change before they apply, as one undo step, and are shared as `.riftpreset` files; one can be the start of every new place.
- Project Settings has **Engine limits**: the network tick rate, how fast a joined player may travel, and how long scripts may run each frame.
- `Humanoid.JumpHeight` is now a setting of its own, used when `UseJumpPower` is off, as in Roblox; before, setting it changed `JumpPower`.
- **A calmer, more even look.** The same greys, text colours and status colours as Samo Launcher, with your accent colour kept. One red for danger, one green for success, the same X, Y and Z colours everywhere (gizmo, axis widget, Properties, curves, ribbon icons), one blue for the client and one green for the server. The script editor's selection and cursor follow the accent.
- Unticked boxes have an outline, so they show on any panel.
- **One kind of dialog.** Every question (unsaved changes, delete, presets, the account, trust, Git, the Toolbox, new project, build, about, terms) has the same look: a title, the text, and the buttons on the right with the main one last. Escape or Cancel closes it.
- **World Settings opens on its own** in the middle of the window at a size where everything fits, instead of squeezed into the Properties column. Docked somewhere narrow it changes its layout: the categories become a list at the top, values go under their names, and the toolbar wraps. Descriptions run across the whole row.
- **Notifications.** Errors stay until you close them, and have Show in Output. A toast with Undo or Redo can be clicked. Undoing several steps shows one toast, not one each. A bell in the status bar lists the last 50 notifications, with the time.
- New settings start without the frame-rate box in the 3D view and without the Git panel (both are in the View menu); settings you already have keep your choice.
- On a first run the terms, the sign-in, the welcome and an update offer come one after another, never on top of each other.
- Empty lists say so, with what to do next (Explorer and Toolbox searches, Output, World Settings). Long names in the Explorer and Git Changes end in "...".
- **Ctrl+P finds everything.** Every command in the menus, every panel and Notifications, then (as you type) objects, scripts and things to insert, each with its shortcut. It works with no project open, and the magnifier in the status bar and Help open it too.
- **One list of commands.** The menus, the ribbon, Ctrl+P, the shortcut keys and Help > Keyboard Shortcuts are made from the same list, so a shortcut is the same everywhere and the menus show it. Keyboard Shortcuts now lists every one (Ctrl+5 and Ctrl+Shift+Z were missing).
- **The ribbon collapses** to its tabs: double-click a tab, the chevron at its right end, or Ctrl+F1. RIFT remembers it.
- Play, Pause and Stop are in one place, the middle of the ribbon's tab row; the Test tab keeps Online and Build. The Game menu is called Test, like the tab.
- **Long jobs no longer stop the editor.** Building a game, copying an example, importing files, autosaving and Terrain > Generate run in the background with a progress bar in the status bar (and Cancel for copying and importing). Saving waits for a build that is going, since the build reads the saved files.
- **One insert list.** The Insert menu, the ribbon's More and the Explorer's Insert Object are the same searchable list, with Ready-made (character rigs, Portal Pair, ready-made effects, gameplay pieces) at the end.
- Preferences open with no project open (File or Edit menu, Ctrl+,). File has Project Settings, World Settings and Preferences together, and each of them links to the other two.
- Plainer words and icons: Blend frames is Temporal anti-aliasing, Say what looks wrong is Show script warnings, Ship it is Build. Preferences, Properties, Git Repository, Explorer, Union, Separate, Select All and Save Scene As no longer share icons with something else.
- The Learn page and What's New show tables as tables, and code in a box.
- Disabled buttons look disabled everywhere (the terms' Accept button was nearly as bright as when it worked).
- Long names in the Assets panel end in "...". The Explorer's counts, the Client / Server switch and the colour and curve editors' handles grow with the interface size.
- The Updates window has the same look as the other dialogs.
- A new layout (first start, or View > Reset Layout) gives the 3D view more room and puts the Toolbox in a tab next to Output and Assets. Layouts you already have stay as they are.
- Fixed: smoke in the wind went about three times as fast as the wind. It goes at the wind's speed now.
- Fixed: a Fire's or Smoke's own `Wind` did nothing on most graphics cards, and `GlobalWind` did nothing on the others. Both work on all of them.
- Fixed: changing `Gravity` while playing left parts at rest hanging where they were; in zero gravity they now float. Gravity can no longer be set below 0, which turned characters upside down.
- Fixed: `Humanoid.SprintSpeed` and `CrouchSpeed` did nothing (StarterPlayer's were always used). StarterPlayer's are now given to the Humanoid when the character spawns, like `WalkSpeed`.
- Fixed: explosion sparks fell the same in any gravity, and paths from PathfindingService jumped 7 studs and stepped 1.2 whatever the gravity and the character could really do.
- Fixed: changes in the Animation Editor did not count as unsaved work, so closing RIFT or switching projects could lose them without asking. Now they mark the title, the "Save changes?" question offers to save them, and autosave keeps a copy.
- Fixed: New animation (and Open) threw away the clip being edited even with unsaved changes. It now asks first: Save, Don't Save or Cancel.
- Fixed: Put in Scene in the Effects workbench made many undo steps; one Ctrl+Z now takes the whole effect away. Actions that should be one undo step also stay one after a long session (500 steps).
- Fixed: renaming or moving a file or folder in the Assets panel broke every MeshId, TextureID, SoundId, Image, material map and AnimationId that used it. They now follow it, in the open scene (one undo step), in the project's other scenes and in its saved materials, and RIFT says how many it updated. Scripts that name the file in their code, and files it cannot safely rewrite, get a warning instead.
- Fixed: moving a file into a folder that already had a file of that name replaced it without asking; it is refused now. The open scene's folder and its scripts can no longer be moved from under it.
- Fixed: the Seat tooltip in the Insert menu was on TrussPart.
- Fixed: the GUI tools bar in the 3D view sat at a fixed distance from the bottom, so other UI scales put it over the statistics.
- Fixed: autosave wrote the terrain into the scene's own terrain.bin, so terrain changes you then chose not to save were kept anyway. It goes to terrain.autosave.bin now.

## 0.7.6

- **Your account in the editor.** Your name and avatar are in the top right corner. Click it for your level, your roles and your license, to edit your avatar or open your profile and settings in Samo Launcher, and to sign out.
- **RIFT opens from anywhere again.** It no longer has to be started from Samo Launcher: it finds the launcher by itself and starts it if it is closed. You still need the launcher installed and to be signed in; if you are not, RIFT shows a sign-in screen with a button that takes you there.
- **Safe mode.** A place that was not made on your computer opens with its scripts switched off. RIFT tells you how many scripts it has, points at anything in them worth reading first, and runs them once you click Trust this place. Your own places never ask.
- **Publish from the editor.** Right-click one of your models in the Toolbox and choose Publish to the Community. RIFT looks through its scripts first and shows you what it finds; staff still review every upload.
- **Report and creators.** Community models show who made them, with a link to their profile, and a Report button for anything that should not be there.
- **Invite a friend to a playtest.** While you host a game, Test > Invite sends a friend your address as a message in Samo Launcher.
- **Friends see what you are making**: "Editing Brookfield in RIFT" next to your name in the launcher. The account menu has the switch to turn it off.
- A welcome the first time you sign in, with the tutorial one click away.
- Fixed: a model from somewhere else could put files that are not pictures, meshes or sounds into your project. It can only add those now.
- Fixed: a damaged model file could crash the editor when the Toolbox listed or inserted it.
- RIFT is installed and updated by Samo Launcher only. The separate setup program is no longer published.

## 0.7.5

- **Samo Launcher is now how RIFT starts.** The editor opens from the launcher, signed in, and it keeps RIFT up to date. A license that is withdrawn lets you save, then closes the editor. Games you export do not need the launcher.
- **Avatars**: your skin, shirt, pants, shoes and body type from the launcher are your character in Play and online, and other players see them. A game with its own StarterCharacter keeps it.
- **Toolbox**: a Community tab to browse and install models other creators published, and a Packs tab to add installed textures and sounds to a project.
- Materials installed from the launcher show up in the Materials panel, and templates on the home screen.
- Fixed: Replace All skipped scripts once a search passed 2,000 matches, and now replaces every match and says how many.
- A few very large source files were split up, and the old engine in src/legacy is gone.

## 0.7.0

- Fire, smoke and explosions are moving air: they stop at parts, characters and terrain, go through doorways, and what moves through them pushes them aside.
- Smoke has a Cloud style that swells up and stays; at Transparency 0 nothing shows through. New settings for Fire, Smoke and Explosion; `Emit()` and `Disturb(position, radius, strength)` for scripts.
- The Effects panel is a workbench: try an effect in its own little world with a wall and a moving ball, then Put in Scene, and keep editing it there.
- New parts and new baseplates are Plastic; a mistake had made every new Part white Rock. Scenes already saved keep their look.
- A Materials panel (View menu): 22 ready-made looks and your own, tried out on a ball and a block, put on the selected parts, and saved in the project's materials folder. 20 more models in the Toolbox.
- GUI editing in the viewport: handles to resize the selected element, buttons to line it up, Scale or pixels at a click, and a preview for phone, tablet, laptop and desktop screens. New `UISizeConstraint`.
- `LinearVelocity`, `AngularVelocity`, `VectorForce` and `AlignPosition`: things that push parts while the game runs, in world directions.
- `IKControl`: a hand on a weapon, a foot on a step: a chain of joints reaches for a target, on top of the animations.
- The script editor's suggestions have a new look, with an icon for each kind of thing. Inserting an object from the right-click menu closes the menu.
- Smoke fills rooms and stays in them, gets out through gaps and doors, and thins out only in the open. Its `Opacity` is now `Transparency`, as on parts: 0 is solid, 1 is not there. Reflections and shading no longer show through it.
- Game > Scale Old Scene to Full Size is gone.
- A held tool hangs from a joint in the hand (`RightGrip`): animations can move it like a limb, with a pose named "Handle". The Animation Editor can put any of the game's tools in the rig's hand to animate with it.
- Paths have Costs, as in Roblox: a price for a material's name or a `PathfindingModifier`'s Label (`math.huge`: never), and a modifier with `PassThrough` is a door paths go through.
- A Car in the Toolbox, with springs on every wheel and steering: sit in it, W and S to drive, A and D to steer.
- Sound effects, as in Roblox: `ReverbSoundEffect`, `EchoSoundEffect`, `EqualizerSoundEffect`, `DistortionSoundEffect` and `TremoloSoundEffect`, in a Sound or its SoundGroup. SoundService.AmbientReverb is a real reverb now, not one echo.
- Level of detail: `Model.LevelOfDetail` (Automatic leaves out a far model's smallest parts) and `MeshPart.RenderFidelity` (Precise, Automatic, Performance).
- `UIPageLayout`: pages that slide from one to the next, with `Next`, `Previous`, `JumpTo` and `JumpToIndex`.
- A + at the end of the Explorer row under the mouse inserts an object into it, as in Roblox Studio. The script editor's right-click menu, what a word is under the mouse, and call hints have the suggestions' look, with their icons.
- **Brookfield**, a new example: a small town with things to do. Drive the car through the tunnel to the lake, put out a fire in a warehouse full of smoke, knock down targets at the police range, sit in the café, talk to the townspeople, and stay out until the street lights come on. An opening cutscene, a town guide, a day that passes in fifteen minutes, sounds by day and by night. Models and sounds are free CC0 ones (see its CREDITS.txt); `tools/make_town.py` builds it.
- `HumanoidDescription` and `Players:CreateHumanoidModelFromDescription`: characters made by scripts, with their own colours and height.
- A model's own picture shows on a MeshPart that has no TextureID (a model with only a colour map came out white), and follows the model's UVs.
- A PathfindingModifier's Label sets the price inside it, cheaper or dearer than the ground (a crossing on a road), and a thin labelled floor part counts. Searching paths with Costs is several times faster.
- A character made a moment ago walks at once when told to (`MoveTo` did nothing until the world was next looked over, and `MoveToFinished` never came).
- Fire, smoke and explosions run on the graphics card: one moving air for the whole world, in bricks that appear wherever the smoke goes, so nothing cuts it off. It rises and drifts as far as it goes, fills a closed room and stays in it, leaves through doors and gaps (never through walls or roofs), spreads under ceilings, and moving parts and characters push it. Needs OpenGL 4.3; older graphics cards keep the previous smoke.
- Workspace.GlobalWind (as in Roblox) and Workspace.IndoorSmokeDissipation: smoke under a roof thins too, at that share of its speed in the open (0.15 to begin with; 0 keeps it for ever).
- ScreenGuis start under the top bar (36 pixels, where the health bar is), as in Roblox; `ScreenGui.IgnoreGuiInset` lets one cover it, and `GuiService:GetGuiInset()` says how tall it is. The FPS counter is in the bottom right corner, out of the health bar's way.
- Meshes keep their full detail much further away (they were simplified as soon as they were not close), and Workspace.DetailDistance sets how far meshes and models keep their detail: 2 is twice as far, 0.5 half, for speed.
- Fixed: a crash in the graphics driver when a fire or smoke had been put out and its last smoke thinned away.
- Fixed: a new scene could take over the moving smoke of one closed before it, so smoke looked wrong after switching places or scenes. Transparency on GPU smoke now matches the CPU smoke's curve.
- GPU smoke: a room fills again after its roof is taken off and put back; Fire Size makes flames bigger (they had got fainter instead); Cloud smoke keeps pouring out of its part, following it, while it is on; smoke in the open thins out faster.
- Brookfield: houses have driveways, front paths and picket fences.
- HumanoidRootPart is a 2x2x1 block at the torso, 3 studs above the feet, as in Roblox.
- More of Roblox's API: `Workspace:Spherecast`, `Blockcast` and `Shapecast`; `Lighting:GetSunDirection` and `GetMoonDirection`; `Sound.Played`, `Stopped`, `Paused`, `Resumed` and `IsPaused`; `AbsolutePosition` and `AbsoluteSize` on GUI; `MouseButton2Click`, `Down` and `Up` on buttons; `ClickDetector.RightMouseClick`, `MouseHoverEnter` and `MouseHoverLeave`; `Terrain:FillRegion`, `ReadVoxels`, `WriteVoxels`, `ReplaceMaterial`, `WorldToCell` and `CellCenterToWorld`; `TextBounds` and `TextFits`; `VehicleSeat.Throttle` and `Steer`; `Trail:Clear()`; and what constraints measure: `CurrentAngle`, `CurrentPosition`, `CurrentLength` and `CurrentDistance`.


### Fire and smoke in 3D
- **`Fire` and `Smoke`** are real volumes you can fly through. They stop at walls, smoke is lit by the sun, and fire lights what is around it, with embers and shimmering air above it. Nothing simulates the air, so smoke does not flow around things. The lower graphics qualities, or "Fire and smoke in 3D" off in a game's settings, make them flat particles.
- **`Explosion`**: a fireball that cools to smoke, sparks that bounce, a flash and a shock wave in the air. It pushes parts, kills characters in reach, digs into terrain, fires `Hit`, and removes itself.
- **`Sparkles`**.

### Better particles
- **Flipbooks**: a texture that is a sheet of frames that play, with RIFT's own fire, smoke and explosion.
- **Soft particles** fade where they meet the ground or a wall, instead of being cut by a hard line.
- **Sparks as lines** (`VelocityStretch`), `Squash`, particles that **bounce**, `VelocityInheritance`, and emission from a sphere, cylinder or disc.
- **Lit particles**: `LightInfluence` also shades each from the side the sun is on.
- **Air that bends**: `Distortion` on particles, beams and trails, for heat shimmer and shock waves.
- **Lightning**: `Beam.Jitter`, and textures for lightning, energy, sparks, rings, glow and stars.
- **The Effects panel** (View > Effects): ready-made effects, and a live picture of the selected one, by day or night.

### The script editor
- **What a word is**: rest the mouse on it.
- **How to call things**: typing inside a call shows its arguments, with the one you are on picked out.
- **What looks wrong, as you type**: names that exist nowhere, services, classes, enum items and methods that are not there, each with what you probably meant, and variables never used. The script still runs. Preferences > Scripts can turn this off.

### More of Roblox's API
- **Types**: `Ray`, `Region3`, `Rect`, `OverlapParams`, `PhysicalProperties`, `Font`, `DateTime`, `Random`, and more on `Vector2`, `Vector3`, `CFrame`, `Color3`, `BrickColor`.
- **Libraries**: `bit32`, and what was missing from `math`, `table`, `task` and `utf8`.
- **On objects**: `GetPartBoundsInRadius`, `FindPartOnRay`, `FindPartsInRegion3`, filters in `GetPartBoundsInBox`, `TweenPosition`, `TweenSize`, `ScaleTo`, `GetPlayerByUserId`, `DistanceFromCharacter`, `ApplyImpulseAtPosition`, `JumpHeight`, `Mass`, `WorldCFrame`, and more.
- **Services that need Roblox's own servers** (`MarketplaceService`, `BadgeService`, `TeleportService` and others) answer harmlessly and warn once, so that a game keeps running.
- **Properties that change nothing yet**, like `part.TopSurface` or `humanoid.HipHeight`, can be set without an error.
- **What works from Roblox**: a new page under Learn and in the docs, written by asking a running game for every name. It also lists what only pretends.

### Fixed
- Particle pictures were upside down.

## 0.6.7

### Fixed
- **Looking around no longer reaches the panels.** While the right mouse button held the camera, the hidden pointer kept travelling, and letting go over the Explorer or the Toolbox opened their menus there. In a first-person game a click could land on whatever the pointer was last over, like the Stop button.
- **Decals show on a part with Transparency 1**, as in Roblox.
- **A ModuleScript may wait while it loads** (`WaitForChild`, `task.wait`), as in Roblox. Scripts that require it meanwhile wait for it too.
- **`print` and `warn` go in a game's log file.** A game that prints every frame stops at 32 MB of them; errors always go in.
- **scene.json is never overwritten behind your back.** If it changed outside RIFT and nothing is unsaved here, it reloads, keeping your view and selection. If you have unsaved changes too, RIFT asks which to keep, including when you save or quit.
- `Archivable` off now also keeps an object directly under a service out of the saved scene.

### Changed
- **A cylinder's length now runs along X, as in Roblox.** Old scenes and Toolbox models are turned when opened and look the same. **Old scripts that make or resize cylinders need changing**: `Vector3.new(4, 0.4, 4)` is now `Vector3.new(0.4, 4, 4)`, and a rotation may need to change.

### New
- **The Camera shows in the Explorer while editing**, as in Roblox Studio. It follows your view, and changing its CFrame or FieldOfView in Properties moves your view. It is not saved.
- **Script profiler** (View > Performance, while playing): record, then see which functions take the time, how often they are called, and go to their line.
- **Crash reports**: after a crash, RIFT shows what happened and offers to open a GitHub issue with it, your home folder taken out. Nothing is sent unless you submit that issue yourself. Preferences > Updates can turn the offer off. Built games write the same files next to their log.
- **Checking a project from the command line**: `RiftPlayer --check` finds syntax errors and missing scripts without running anything; `RiftPlayer <project> --run-for 30 --screenshot shot.png` plays, takes a picture and quits. Exit codes say how it went. See Command line in the guide.

### Documentation
- The website and the scripting reference no longer say games are single-player.

## 0.6.6

### A new Start screen
- **Rebuilt from scratch**: Home, Templates, Learn and What's New along the top, with New Project and Open always in reach.
- **Templates and examples show real pictures** of what you get.
- **Your projects** show what they look like, newest first. Ones that were moved or deleted go last, and a long list no longer pushes everything else away.
- **Read the guide and the scripting reference inside RIFT**, offline, with a list of sections to jump to.
- **What's New** shows this list inside RIFT.
- **Links checked**: the dead Engine documentation link is gone, and "Source code", which only led to the downloads, is now called Downloads.

### Interactive tutorial
- **Learn, or Help > Start the Tutorial**: about five minutes, in a project of its own. Look around, place a part, move it, colour it, give it a script, play, stop and save. Each step notices when you have done it, and points at the button or panel it means. Any step can be skipped.

### Demos and templates
- **Crystal Isles** no longer opens as if it had unsaved changes, and its title screen is free of the chat box and the health bar.
- **FPS Range** opens looking at the lobby, not from far away over the whole map.
- New projects open with the camera further back from the spawn point.
- Better descriptions for the examples.

### Fixed
- **Mouse icons were upside down**, all of them, including pictures set from scripts.
- **The grabbing hand** only shows while something is really being moved, not when pointing at a part or pressing to select it.
- `StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Health, false)` now hides the health bar. It did nothing before.

## 0.6.5

### Tools for making games
- **Script debugger**: F9 or right-click sets a breakpoint. The game stops there and shows the code, the call stack and the local variables. Continue (F5), Step Over (F10), Step Into (F11), Step Out (Shift+F11), or stop the game.
- **Performance panel** (View): frame times, graphics card, physics, the slowest scripts, and what the scene is made of.
- **Union, Negate, Separate** (Model): join parts into one, cut shapes out with Negative parts, and get the parts back. Undo works.
- **Paint terrain in layers**: only on slopes between two angles, between two heights, or over one material.
- **Foliage brush**: paint or erase where a Scatter grows, in the Terrain Editor.
- **Animation curves**: see how a joint turns over time with its easing.
- **Import animations from FBX**: bones are matched by name, the rig's own or Mixamo's.
- **Walkable Areas** (View): green where characters can walk, red where it is too steep or too low.

### New for scripts
- **ScreenEffects**: `Shake`, `FadeOut`, `FadeIn`, `SetFade`, `SlowMotion`, `TimeScale`, and `Rumble` for gamepads.
- **GraphicsService**: `QualityLevel`, `Shadows`, `Reflections`, `Bloom`, `Foliage`, `RenderScale`, `AutoScale`, for a game's own options menu.
- **SoundGroup**: sounds that share a volume. `Sound.SoundGroup` points at it.
- **ClipboardService**: `SetText`, and `GetText` only while the player is pressing Ctrl+V. TextBoxes and the chat take Ctrl+V too.

### Fixed
- `ObjectValue.Value` takes any object, and `Highlight.Adornee` takes a model, from scripts.

## 0.6.4

### Fixed
- **Reflections stay** when the camera turns or looks down. The most mirror-like flat surface in view (a floor, a wall, water) now really reflects the scene, not just what is on screen. Other shiny surfaces still use the old way.
- **Walking up**: characters step onto a default part, and a bit higher, without jumping.
- **Spot lights** are drawn as their light really is: rays to the range, the circle where they end, and the rounded end.
- **ClockTime** goes round: past 24 it carries on from 0 and back, in the editor and in scripts. Rotations in the Properties panel go round at 180 too.

### Changed
- **Health bar** in the far top right corner, with Roblox's colours and no numbers. What was just lost fades out, and it pulses when nearly empty.
- **Highlight** starts with FillTransparency 0.
- **Terms of Use** rewritten in full, with headings, and they can only be accepted after scrolling to the end. Everyone is asked to accept them again.

### New
- **Mouse icons**: hands for dragging and things that can be clicked, move, rotate and resize on the tools, crosshair for box selection and terrain brushes, typing over TextBoxes.
- **Choose the mouse icon in scripts**: `UserInputService.MouseIcon` or `Mouse.Icon`, with a name (`Hand`, `Grab`, `Grabbing`, `Move`, `Rotate`, `Crosshair`, `IBeam`, `ResizeNS`, `ResizeEW`, `ResizeNWSE`, `ResizeNESW`, `Wait`, `NotAllowed`) or a PNG in the project. `ClickDetector.CursorIcon` too.
- **SaveFileService**: `Save`, `Load`, `Exists`, `Delete`, `List`. Whole tables in named slots on the player's computer, including Vector3, Vector2 and Color3. DataStores keep those three types now as well.

## 0.6.3

### Fixed
- **Go-kart**: sitting no longer pushes it into the ground.
- **Alt+click** picks a part inside a model; the camera only turns once Alt+left is really dragged.
- **Insert** goes into the object you chose.
- **Reflections** last much longer as the camera looks down.
- **Scripts save when you press Play.**
- Jump and landing sounds no longer fire on small bumps, and footsteps keep a walking pace.

### New
- **Drag parts with the mouse** over surfaces with any tool, like Roblox Studio. Huge floors are left alone, so a selection box can start on them.
- **Insert Object menu**: a search box, Frequently Used for what you are inserting into, then everything.
- **Rain and snow are real** drops and flakes in the world, and stop under a roof.
- **New sounds** for steps, jump, landing, water, climbing, dying and wind.
- **Spot lights** show a circle where their range ends.
- **New classes**: Highlight, UICorner, UIStroke, UIPadding, UIScale, UIAspectRatioConstraint, UIGridLayout, ClickDetector, ObjectValue, Configuration.
- **Gamepad**: works in the editor's test too. X uses prompts (`GamepadKeyCode`, with button icons), RT uses tools, LB/RB change tools, D-pad up opens the backpack, triggers drive vehicles, Select gives a pointer for on-screen buttons, and menus work with the stick and A. Scripts see the buttons as `Enum.KeyCode.ButtonA` and so on.
- **ProximityPrompts** show when they are pressed, and fill while held.
- **Health bar** at the top of the screen.
- **Plugins tab** in the ribbon, with an example plugin that says hello. What plugins print now shows in Output.
- **Script editor**: right-click menu. Autocomplete: click to select, click again to confirm.
- **WindowService** for LocalScripts: `Title`, `Size`, `Fullscreen`, `CursorVisible`, `FrameRateLimit`, `GetResolutions`, `LoadScene`, `OpenSceneInNewWindow`, with limits.
- **PlayerSettings** for LocalScripts: `Get` and `Set`, kept on the player's computer between sessions.
- **Terms of Use**: accepted once in the editor, and under Help.

## 0.6.2

### Much faster
- **RIFT now asks for the real graphics card.** On laptops with two it was running on the weak built-in one: the Canyon went from 26 to about 200 frames per second in the editor on an RTX 4060 laptop, with nothing turned down.

### Fixed
- **Clouds and Weather work**: Insert now puts them in Lighting, where they do something, and ones already left in the Workspace work too. So do Atmosphere and the post effects when inserted.
- **Water's edge**: no more hard rectangular steps along shores.
- A changed copy of a built game is now refused when it starts, whichever file was changed.
- `UserInputService.GamepadEnabled` says when a gamepad is connected.
- Brighter bushes in the Canyon. Key names in Settings are capitals.

- Esc closes an open menu, Preferences and Project Settings. A project always opens on the Explorer, not Git Changes.
- The whole floor no longer changes colour when the mouse passes over it; it keeps just its outline.
- The title bar says a name once when the project and scene share it, and Ctrl+P shows where each result is, so two scripts with one name can be told apart.

### New
- **Character sounds**: footsteps that change with the ground, jumping, landing, splashing, swimming, climbing, wind while falling and dying, for every character. All RIFT's own. `StarterPlayer.CharacterSoundsEnabled` turns them off.
- **Loading is a small box** over the editor or the game, like Roblox Studio. Only starting the program fills the window.
- **Ctrl+P**: one box to find objects and scripts, insert anything and run commands.
- **Edit > Align and Distribute** for selected parts and whole models.
- **Script editor**: F12 goes to where a name is declared, Ctrl+Shift+R renames a variable in the script (not in strings or comments), and a button lists the script's functions.
- **Game > Scale Old Scene to Full Size**: an old project with a small character becomes Roblox-sized in one undoable step.

## 0.6.1

### Fixed: what 0.6.0 broke
- **Built games have their terrain again.**
- **Discord Rich Presence works again.**
- **Toolbox and home screen pictures load again**, with no more errors in the Output.
- Links ending in `.com` open again.
- A changed copy of a built game now stops with a message as soon as a changed file is read, instead of carrying on without it.

### Fixed: in play
- **Falling stops getting faster**: `Workspace.TerminalVelocity`, 250 studs per second.
- **The underwater view and swimming hold all the way down** to a river's bed.
- **Walking and running no longer bounce** up and down.

### Sizes
- A new Part is 4 by 1 by 2, as on Roblox, and so is `Instance.new("Part")` (4 by 1.2 by 2).
- In a game with a smaller character (old projects have `CharacterScale` 0.4), new parts, seats, templates and Toolbox models are sized to match it, and the Output says so.

### Loading screens
- The window is never blank or frozen: starting RIFT, opening a project or scene, saving, building, importing, copying an example, pressing Play, joining and starting a built game all show what is going on, once they take more than a moment.

### New
- **TextBox**, **ScrollingFrame** and **UIListLayout** (with `LayoutOrder` on every GUI object).
- Discord shows when you are hosting, shaping terrain or animating.

### Safer
- The updater takes downloads only from RIFT's own releases, and checks the size and SHA-256 before starting one.
- Only the player who was asked can answer an `InvokeClient`, and players' calls can no longer get each other's answers.
- The host ignores a character moving impossibly far, and drops a player's remote calls above 500 a second.
- A Lua pattern that would backtrack for ever now stops with an error.

### Faster
- The ground's collision is built on every core.

## 0.6.0

### Built games are protected
- **Build Game now makes one `.riftgame` file** instead of a folder of your files: encrypted, with a key made for that build, and with every file checked, so a changed copy refuses to run. Scripts are in it as stripped bytecode: no source, comments or local names. A script with an error stops the build and says where.
- This stops casual copying and tampering. The key has to be on the player's computer for the game to run, so a skilled and determined person could still dig things out: true of every game engine.

### Safer
- Bad data from another machine can no longer crash a host or a joiner, and joiners can only equip tools they carry or that lie in the world.
- Scenes, scripts and other machines can no longer point at network paths or climb out of the game's folder.
- Opening a project someone sent you no longer lets its `.git/config` or hooks run programs, and double-clicking a file in a project no longer runs programs.

### The world
- **Clouds** and **Weather** (rain, snow) objects in Lighting. `Lighting.DayLengthMinutes` makes the day go by.

### Characters
- **TrussPart** and `Climbable` parts to climb. **Shift** sprints and **C** crouches (`StarterPlayer.SprintEnabled`, `SprintSpeed`, `CrouchEnabled`, `CrouchSpeed`; `Humanoid.Crouching`).

### Models
- **.fbx** models can be imported.

### Plugins
- **Plugins menu**: small Lua programs in your own plugins folder add buttons that change the scene, and can be undone. See the guide. Projects cannot bring their own, so opening one runs nothing.

### Sound and controls
- `SoundService.AmbientReverb`. **Gamepads** work in built games. Players can **change the keys** in Settings. **ContextActionService** in scripts.

### Faster
- **The insides of meshes are no longer drawn**, like Roblox. Set the new `MeshPart.DoubleSided` for thin things seen from both sides; glTF models that ask for it get it by themselves. A model made inside out will now look hollow: turn DoubleSided on, or fix it in your modelling program.
- **A world's terrain loads on every core, before the first frame**: the whole Canyon in under 4 seconds. Shadows of far walls no longer appear as you walk around, which is what made them seem to follow the character.

### Collisions
- `MeshPart.CollisionFidelity` is a choice now, as in Roblox: **Box**, **Hull**, **PreciseConvexDecomposition**. Games saved with the old numbers keep what they had.

### A new Esc menu
- **Redesigned**: a panel at the side of the screen with the game's name, buttons that respond smoothly, and Settings and Play online on a page beside it, over the game blurred and darkened. Restart and Quit ask to be pressed twice.
- **Settings**: graphics presets (Low to Ultra) as well as every switch, a volume slider, showing frames per second, and the controls.
- **Your game decides how it looks**: the new **MainMenu** object in the Explorer sets the title, subtitle, logo, fonts, colours, which side it is on, its backdrop and blur, what each button says, and which buttons there are. Selecting it shows the menu in the 3D view while you change it.
- **Turn it off** with `MainMenu.Enabled`, or **replace it** with `MainMenu.CustomMenu`: Esc then shows a ScreenGui of your own, and the game keeps running.
- **Scripts**: in a LocalScript, `MainMenu:OpenMenu()`, `:CloseMenu()`, `:QuitGame()`, `:RestartGame()`, and `MainMenu.IsOpen`.

### Animations
- **Every default animation is new**, for R6 and R15: idle, walk, run, jump, fall, sit, holding a tool, swimming. Limbs move smoothly instead of stopping at each keyframe, knees and elbows bend as they should, arms swing against the legs, and the body rises and falls with each step.
- `tools/make_animations.py` writes them, if you want to change how they move. Your own animations and Animate scripts keep working.

### More properties
All of these are in the Properties panel and in scripts, are saved with the game, and reach everyone online.
- **TextChatService**: the chat window's font, text size and colour, background, size and place on screen; the input bar's placeholder text and colours; speech bubbles on or off, their font, colours, text size, how long they stay and how far they show. Scripts also reach the same things by Roblox's names, through `ChatWindowConfiguration` and `BubbleChatConfiguration`.
- **Players**: `MaxPlayers`, `RespawnTime`, `CharacterAutoLoads`.
- **Humanoid**: `DisplayName`, `AutoRotate`, `MaxSlopeAngle`, `BreakJointsOnDeath`, `CameraOffset`, `NameDisplayDistance`, `HealthDisplayDistance`. **StarterPlayer** gives every new character the last ones.
- **Lighting**: `TimeOfDay` ("14:30:00"), `GeographicLatitude`, `ShadowSoftness`, `OutdoorAmbient`.
- **Parts**: `CanQuery` (raycasts pass through), `Locked` (clicking in the 3D view passes over it). **Model**: `PrimaryPart`.
- **Sound**: `RollOffMinDistance`. **SoundService**: `RolloffScale`.
- **GUI**: `ClipsDescendants`, and `AutoButtonColor` on buttons.

### Names over heads
- Other characters show their name above their head, and a health bar when hurt, as far away as `NameDisplayDistance` and `HealthDisplayDistance` say. Set them to 0 to hide them.

### Swimming
- **Characters really swim** in terrain water: they float at the surface with their head out, swim where the camera looks (look down and press W to dive), rise again when left alone, and Space leaves the water, onto a bank for example. Speed changes softly, as in water.
- New **swimming and treading water animations**, for R6 and R15. `swimidle` joins the ids a custom Animate script can use.
- Non-player characters float and swim as well.

### Under water
- **With the camera in water you see you are in it**: everything fades into the water's colour with distance, the water's surface is seen from below, with the sky in a bright circle overhead, sunlight moves over the bottom, and the picture sways a little. It follows `Terrain.WaterColor` and `WaterTransparency`, in the editor and in games.

### Online
- **Whoever joins is animated**: their Animate script (and any other LocalScript in their character) did not start, so they stood stiff on every machine. Now it starts, after respawning too.
- Scripts on the host hear `Running`, `Jumping`, `FreeFalling`, `Swimming` and `StateChanged` for players who joined.
- A machine that goes silent is noticed: after 45 seconds it is dropped, or the player is told the host is gone.
- The host ignores impossible numbers from a player, cleans up player names, and is not tied up by connections that never say who they are.

### Shadows
- Shadows no longer move along with the character. Walls far away towards a low sun now shadow the ground near you as well as far from you, and simplified far terrain no longer shadows the real ground up close.

### Characters
- No more sliding down slopes you can walk on.
- Bumping into small cubes no longer lifts a character, and loose parts no longer launch it or speed it up, from under the feet or from the side.
- Small bumps in the ground no longer count as falling, so the fall animation stops flickering on rough terrain.

## 0.5.5

### Photo-real graphics
All of it optional: a game turns it on in Lighting, and each computer can turn each part off (Preferences, a built game's Esc menu). Older games look as they did.
- **Canyon**, a new example: walk along a river through a desert canyon, made from free photo-scanned rock, sand and plants.
- **SurfaceAppearance**: texture sets (colour, normal, roughness, ambient occlusion, height) on parts, MeshParts and terrain. glTF models bring their own.
- **Lighting.RealisticLighting**: physically based shading, lit by the sky itself.
- **Atmosphere**: a real sky worked out from the sun, air and dust in the distance, and light shafts through the air.
- **Terrain** takes four texture sets, projected so cliffs do not stretch, blended by their height maps, with real relief up close, and knows how much sky each place can see.
- **Scatter**: thousands of copies of a model growing on the terrain, with wind.
- **Real water**: you see into it, it mirrors its surroundings, the sun glitters on it, it foams at the banks, and `Terrain.WaterFlow` says which way it runs.
- **Lighting.AutoExposure**, and frames blended over time, for sharp edges and no shimmer.
- **Render scale** (Preferences, a built game's Esc menu): draw the 3D view smaller and stretch it, for slower computers.
- Terrain far away is drawn in simpler versions, nearest first, on every game.

### Faster at high resolutions
- **Automatic resolution**, on by default in realistic scenes: draws as many pixels as your graphics card keeps up with, and puts the picture back together at full size from several frames. Your window or screen stays at its full size, and the interface stays sharp. It can be turned off, with a Render scale slider to set it yourself.

### Explorer
- **ReplicatedFirst**: LocalScripts in it run before all others. **TextChatService** is now in the Explorer, and its **ChatEnabled** turns the chat off.
- Services are in Roblox Studio's order, objects inside them too (Camera and Terrain first, then by name), with its icon colours.
- Every object has a read-only **ClassName** property.

### Camera
- `Camera.ViewOffset`: moves the view alone, not where the camera aims. Canyon's **HandheldCamera** script uses it for a camera held in the hand.

### Fixes
- Shadows no longer move when you turn the camera.

### Models
- `MeshId` can name one mesh in a file: `rocks.gltf#2`.
- Models get simpler versions for far away, made when they load.
- `MeshPart.CollisionFidelity`: its box, a hull around it, or its exact shape.

### Small things
- A turned SpawnLocation says which way the player starts out facing.

### Examples
- The **Obby** and **Playground** examples and the Obby template are gone.

## 0.5.0

### Online multiplayer
- **Host and join by address**, over the internet or a local network. Test tab > **Online** in the editor; **Online** in a built game's Esc menu; or `--host`, `--join 1.2.3.4` and `--server` on the command line.
- **Dedicated servers**: `--server` runs a game with no window and no player of its own.
- Each player's machine runs its LocalScripts, GUI and character, and the host runs the Scripts and the world, so games made for the Test players button work online as they are. RemoteEvents, RemoteFunctions, tools, prompts, chat, teams, respawning and terrain all go over the connection.
- `Players.PlayerRemoving` is new, `Players.PlayerAdded` also fires for those who join later, and `player.Character` works for every player, not just yours.

### Faster
Measured on the same machine, with no script doing anything unusual:
- A world of **30,000 parts** costs **5 times less** to keep running when nothing moves (16.7 ms a frame to 3.3); 100,000 parts 4 times less.
- The renderer takes **half the time** to go through a big world.
- **Scripts run twice as fast**: stopping endless loops no longer slows every instruction.
- `Vector3.new` is 3 times faster, reading `.Parent` 6 times, and setting a part's properties about twice. Values like Vector3 no longer make work for the garbage collector.
- Finding prompts, billboards, portals and effects no longer means searching the whole world every frame.

### Physics
- **Constraints**: Hinge (with motors and servos), Ball Socket, Prismatic, Rod, Rope, Spring, Weld, No Collision.
- **VehicleSeat**: sit down and drive the hinges in its model. Try **Go Kart** in the Toolbox.

### Characters
- **Non-player characters**: a Model with a Humanoid and an unanchored HumanoidRootPart walks, jumps, animates and dies. `Humanoid.MoveToFinished` is new.
- **PathfindingService**: `CreatePath`, `ComputeAsync`, `GetWaypoints`, around walls, up ledges and over gaps, with nothing to bake.

### First person
- `StarterPlayer.CameraMinZoomDistance` and `CameraMaxZoomDistance`: both at 0.5 is first person only.
- **ViewportFrame**: GUI that shows parts of its own through its own Camera, for first-person weapons that never poke through walls and for item previews.
- Setting `workspace.CurrentCamera.CFrame` now also turns a following camera, for recoil.
- **FPS Range**, a new example: rifle, pistol and shotgun with recoil, reloading and a real viewmodel, moving targets, a timed round and a best score, through a portal, with the new graphics on.

### Scripts
- `` `interpolated strings` `` are coloured as strings in the script editor.

### Tools
- **Scale** and **Transform** now work on Models and on several things at once. A Model's Scale keeps its shape; Transform can stretch it.

### Releases
- Source code moved to a private repository. Downloads, the website and the docs stay public at the same addresses.

## 0.4.0

### Top bar
- A ribbon like Roblox Studio's: tabs Home, Model, Test and View, with big buttons that have their names on them, in named groups. Play stays on every tab. If the window gets narrow the ribbon scrolls; buttons never overlap.
- New drawn icons for the tools and part shapes, and icons are centred in their buttons.

### Tools
- **Scale** is now the classic one: a ball on each side of a part. Ctrl resizes both sides, Shift keeps proportions.
- The old box handles are the new **Transform** tool (Ctrl+5).

### Characters
- **R15** is the new default body, with elbows, knees, hands and feet and its own animations. **R6** is an option: `StarterPlayer.CharacterRigType`. Games from before this version stay R6.
- Rounded head and a real face, on both bodies.
- New **Decal** class: an image on a face of a part.

### Graphics
Each can be switched off by the game (Lighting) and on each computer (ribbon's View tab, Preferences, a built game's Esc menu). Older games keep their look until you turn them on.
- HDR with tone mapping, ambient occlusion, screen-space reflections, and shadows out to 600 studs with soft edges.
- Post effect objects scripts can control: Bloom, Sun Rays (god rays), Color Correction, Blur, Depth Of Field.

### Portals
- **Insert > Portal Pair**: seamless doors. See through them, and characters, loose parts and the camera pass through, with views inside views.

### Scripting
- **Luau syntax**: `+=` and friends, `continue`, `for k, v in t do`, type annotations, `if` expressions, `` `interpolated {strings}` ``, `1_000` and `0b1010`. Also `bit32`, `math.noise`, `table.create`.
- **Teams** service: Team objects, team spawns, teams on the leaderboard and in the chat.
- **Changed:** a part's `Position` and `Orientation` in scripts are now in the world, as in Roblox, and a part stays where it is when its `Parent` changes. Scripts that relied on them being relative to the parent need `CFrame` maths.

### Faster
- Parts are drawn instanced: thousands of parts take a handful of draw calls. Round parts use fewer triangles when small or far away, and specks under a pixel are skipped. Crystal Isles went from about 345,000 triangles to 102,000.

## 0.3.1

### Fixes
- Endless loops no longer stop or crash a game. A script that runs without waiting (`while true do end`) is paused and continues a little each frame, with no error, and the game keeps running. Objects made per frame are limited the same way, and the limit shrinks when the game slows down. The Output says which script it is.
- Terrain is no longer drawn from the inside: from inside the ground the camera sees out, as in Roblox.
- Water meets its banks: no more gaps or water disappearing around corners, and it shows from the sides too. Crystal Isles' pond sits below its rim now.
- New terrain joins terrain next to it (fills, and the Add brush) instead of leaving a crack.
- Replace All in Find in Scripts can't run twice when the new text still matches the search, so words no longer grow with every click.

### Roblox sizes
- The character is 5 studs tall with Roblox's proportions, so a new part (4, 1, 2) looks the right size next to it. Gravity 196.2, WalkSpeed 16 and JumpPower 50, as in Roblox. Spawns, seats, the sword and the Toolbox's models fit.
- Your existing games play exactly as before: they load with the new `StarterPlayer.CharacterScale` at 0.4 and their old values. Set it to 1 to use the full size.

### Updates
- A new version now opens a proper window when RIFT starts (not during a game), with readable release notes and big buttons. Later and Skip version are there too.
- When an update is available, Help turns green with a filled "Update to RIFT x.y.z!" row at the top, and the status bar has a filled badge.

## 0.3.0

### Source control, like Visual Studio
- **Git Changes** (the old Source Control panel): stage and unstage files one by one or all at once, see any file's diff, Commit Staged or Commit All (and push or sync in the same click), amend the last commit, stash changes and bring them back.
- Merge conflicts are listed with **Keep Mine**, **Take Theirs** and **Mark Resolved**, and a stopped merge, revert or cherry-pick can be aborted.
- **Git Repository** (Git > Git Repository, a tab beside the viewport): your branches, the server's and the tags, next to the history of every branch as a graph with coloured lanes, where branches and tags point, and which commits are outgoing or incoming. Pick a commit to see its files and their diffs; right-click it to branch, tag, check out, revert, cherry-pick or reset.
- A **Git** menu: fetch, pull, push, sync, new branch, switch, merge, connect to GitHub.
- Fixed: git's warnings (line endings) broke the panel, discarding a change in a project inside a bigger repository touched the wrong file, and a background refresh disabled every button for a moment.

### Playing
- **Backpack**: the <kbd>`</kbd> key (left of 1) or the new backpack button opens the inventory: every tool in a grid with a search box. Drag tools onto the ten numbered slots of the bar (or back into the inventory).
- **Chat**: <kbd>/</kbd> opens the chat box (top left); what players say appears for everyone, with a speech bubble over the speaker's head.
- **Seats**: characters sit down when they touch one; Space gets them up.
- **ProximityPrompts**: "E Interact" appears near the part it is in; press, hold or click it.
- Lighting is matte like Roblox: plastic no longer shines; only Metal, Glass, Ice, Foil and Reflectance do. The night sky has a moon.
- A script that loops without waiting (making parts, or dropping thousands of unanchored ones) is stopped with a clear error instead of freezing or closing the game.

### Editor
- **Toolbox** (View > Toolbox): models that come with RIFT (a door, a bench, a sign, a street lamp, a tree, a treasure chest) and the ones you save (Save Selection, or right-click > Save to Toolbox), with their scripts and images. Click to insert, or drag into the viewport.
- **BillboardGui** and **SurfaceGui** (Insert > GUI): GUI floating over a part, facing the camera, and GUI painted on a face of a part. Both show while editing.
- Insert > Parts > **Seat**, Insert > Objects > **Proximity Prompt**.
- Copy, paste and duplicate give LocalScripts their own file too.

### Scripting
- `Player.Chatted`, and **TextChatService**: `MessageReceived`, `SendingMessage`, `TextChannels.RBXGeneral:SendAsync` / `:DisplaySystemMessage`, `:DisplayBubble`, `ChatWindowConfiguration`, `BubbleChatConfiguration`; the older `Chat:Chat`. `CoreGuiType.Chat` hides the chat window. Each player has its own `UserId`.
- **Seat** (`Disabled`, `Occupant`, `:Sit(humanoid)`), `Humanoid.Sit`, `SeatPart`, `Seated`, the Seated state, and a sitting pose in the Animate script.
- **ProximityPrompt**: `ActionText`, `ObjectText`, `KeyboardKeyCode`, `HoldDuration`, `MaxActivationDistance`, `RequiresLineOfSight`, `ClickablePrompt`; `Triggered`, `TriggerEnded`, `PromptButtonHoldBegan`, `PromptButtonHoldEnded`, `PromptShown`, `PromptHidden`.
- **BillboardGui** (`Adornee`, `Size` in studs and pixels, `StudsOffset`, `StudsOffsetWorldSpace`, `AlwaysOnTop`, `MaxDistance`) and **SurfaceGui** (`Adornee`, `Face`, `SizingMode`, `CanvasSize`, `PixelsPerStud`, `AlwaysOnTop`), with clickable buttons.

## 0.2.1

### Fixes
- Games built with 0.2.0 could stop at start with "Could not load font file": the build now includes every font the player uses, and a missing font no longer stops a game.
- Accepting an autocomplete suggestion (Tab, Enter or a click) changed the script editor's text but not the script the game ran, until the next key press.
- Ctrl+Backspace and Ctrl+Delete delete a whole word in the script editor.
- An anchored part in a character (the HumanoidRootPart, a held handle) holds it in place, like Roblox: no walking, no falling.
- When the character dies, the camera follows the head as the body falls apart instead of dropping through the map inside the head.
- In first person the player's own character is not drawn, so the camera no longer looks out from inside the head.

### Faster
- Parts are drawn without their insides (back faces are skipped) and only when they are in view; the shadow pass skips what is outside the shadow map. A busy scene draws about a third fewer triangles.

### Scripting
- `workspace.CurrentCamera` is a Camera object in the client's Workspace, shown in the Explorer with its CFrame, FieldOfView and CameraType.
- Autocomplete says what each suggestion is (property and its type, method, event, the class of a child, service, ...) and shows a short description of the selected one.

## 0.2.0

### Crystal Isles, a demo game
- A complete little game in `examples/` (the home screen opens a copy): a menu with a best score, a countdown, a two-minute gem race over floating voxel islands, combos, launch pads, speed pads, a moving platform, a waving guide, and a results screen. Made only with what the editor and the Lua API offer, so every part of it is something to open and learn from.

### Editor
- A polish pass over the whole interface: aligned rows and headings in Preferences and Project Settings, one style of section header in Properties and Source Control, tidier home screen, About and New project dialogs, roomier menus, a proper dropdown arrow on the material picker, softer shadows.
- New project suggests a name that is free and warns when the folder exists.
- The version is 0.x while RIFT is in beta.

### GUI
- Text: `Font` (Roblox's Enum.Font names), `TextScaled`, `TextTransparency`, an outline with `TextStrokeColor3` / `TextStrokeTransparency`.
- `Rotation` for every GUI element; its children turn with it.
- **UIGradient** (Insert > GUI): shades an element's background, text and image.
- Clicks on anything inside a button (a label, an icon) reach the button.

### Terrain
- Smooth voxel terrain like Roblox's (`workspace.Terrain`): 2-stud voxels in 22 natural materials plus water, meshed smooth, with shadows and materials that blend into each other.
- The **Terrain Editor**: generate land (hills, mountains, lakes, beaches, caves) and sculpt it with Add, Subtract, Grow, Erode, Smooth, Flatten and Paint brushes (sphere or cube, size, strength, Ctrl to reverse, Shift to smooth). Material and water colours. Every stroke is one undo step.
- Characters walk on terrain and swim in its water. Ray casts hit it and report its material.
- Scripts: `Terrain:FillBlock`, `FillBall`, `FillCylinder`, `Clear`, `GetMaterialColor` / `SetMaterialColor`; server changes reach every client.
- Saved next to the scene as `terrain.bin`.

### Animations
- Roblox's animation system: Animator, AnimationController, Animation, KeyframeSequence / Keyframe / Pose / KeyframeMarker and Motor6D joints. Tracks fade, loop, blend by priority and weight, and fire Stopped, Ended, DidLoop, KeyframeReached and marker events.
- Characters are jointed now and animate with a default Animate script: idle, walk, run, jump, fall, swim, and the arm raised while holding a tool. Replace it with your own Animate in StarterCharacterScripts.
- The **Animation Editor**: pose a rig on a timeline with the Move and Rotate tools (limbs turn around their joints, changes are keyed automatically), drag keys, set easing, name keyframes, preview, and save `.anim` files to use as AnimationIds. Insert > Animation > Character Rig to practise on.
- Humanoid states: `GetState()`, `StateChanged`, `FreeFalling`, `Swimming`. KeyframeSequenceProvider.
- The CFrame property type (Motor6D.C0 / C1, Pose.CFrame) with position and rotation fields in Properties.

### Colours and materials
- A colour palette with Roblox's 64 BrickColors, recent colours, a picker and a hex field, from the toolbar's paint bucket (for the selected parts) and next to every colour in Properties.
- A material picker with a preview of every material, grouped and searchable, from the toolbar and the Material property.
- `BrickColor` in scripts, and `part.BrickColor`.

### Scripting
- Autocomplete in the script editor: keywords, the API, your own names, and the members of what is before a `.` or `:` (objects in the scene, services, Enum, Vector3 and friends, events, simple locals).
- **Find in Scripts** (Ctrl+Shift+F): search every script of the scene, jump to a result, replace all.
- Built-in scripts (the default Animate) open read-only.

### Fixes
- `game:GetService("ServerStorage")` returned ReplicatedStorage.
- Setting `HumanoidRootPart.CFrame` moved only the root part, leaving the body behind; it moves the whole character now.
- A push faster than walking (launch pads, knock-back) now carries the character through the air instead of stopping at once; letting go of the keys in the air slows down smoothly.

### Effects
- Attachments, ParticleEmitters, Beams and Trails, drawn in the editor and in the game, with Roblox's properties (colour and size over life, spread, acceleration, drag, light emission, curved beams, scrolling textures, fading trails).
- NumberRange, NumberSequence and ColorSequence for scripts, and editors for them: a curve with draggable points and a gradient with colour stops.
- Ready-made Fire, Smoke, Sparkles, Magic Beam and Speed Trail in Insert > Effects; beams and trails get their attachments made and linked.
- `ParticleEmitter:Emit(n)` and `:Clear()`.

### Materials
- Parts get the full set of Roblox materials (Wood, Brick, Cobblestone, Granite, Marble, Slate, Fabric, Foil, Diamond Plate, Corroded Metal, Wood Planks, Pebble, Ice, Force Field, and the terrain materials), each with its own procedural look.

### Players and tools
- Test with several players at once (1 to 8): each gets a character and a client; pick whose view you see while playing.
- Tools and the Backpack: StarterPack, equipping with the number keys, Activated / Equipped events, dropping and picking up, grip position, `Humanoid:EquipTool`. A ready-made Sword.
- `StarterGui:SetCoreGuiEnabled` hides the backpack bar or the leaderboard.

## 0.1.0

The first beta.

### The engine
- The editor: dockable Viewport, Explorer, Properties, Output, Assets and script tabs; Roblox Studio camera and selection; move, rotate and resize tools with snapping; undo for everything; copy, paste, group.
- Lua 5.4 scripting with a Roblox-style API, Jolt physics, Humanoid characters, GUI, sounds, lighting and shadows.
- 3D models (OBJ, glTF, GLB) as MeshParts.
- The standalone player and File > Build Game.

### Client and server, like Roblox
- Games now run as a **server** and a **client**. Scripts run on the server, the new **LocalScript** runs on the player's side (input, camera, GUI).
- **RemoteEvent** and **RemoteFunction** for talking between the two, **BindableEvent** and **BindableFunction** within one side.
- **Replication**: the client gets a live copy of Workspace, ReplicatedStorage, Lighting and the rest; ServerStorage and ScriptService stay on the server.
- PlayerGui (copies of StarterGui, with ResetOnSpawn), PlayerScripts, Backpack, StarterPlayerScripts and StarterCharacterScripts.
- While playing, a **Client / Server** switch in the toolbar and the Explorer shows either world. The Server view has the editor camera, selection and move tools; the Output tags every line Client or Server.

### Version control
- A **Source Control** panel (Git): commit, history, branches, push, pull, connect to GitHub, discard changes.
- New projects can start as git repositories, with a .gitignore for RIFT projects.

### Updates and installing
- **RIFT-Setup.exe** installs RIFT for the current user (no administrator rights), with Start menu and desktop shortcuts and an entry in Apps & features to uninstall it.
- RIFT checks for new versions and updates itself in place (Help > Check for Updates).
- RIFT and the games it builds no longer need the Visual C++ runtime to be installed.

### Editor
- A new home screen: project cards with a picture of the scene, search, templates and examples, a Learn page.
- Preferences with categories: projects folder, accent colour, anti-aliasing, frame rate limit, background throttling, camera field of view and inverted mouse, script editor options (tab width, whitespace, mini map, closing brackets, external editor), play options (clear output, save before playing, pause on errors), output options.
- Project Settings can move the project's scenes to another folder (for example Levels).
- Opening an example asks where to put the copy and what to call it.
- Optional confirmation before deleting objects.

