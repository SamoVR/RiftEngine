# RIFT user guide

This guide covers the editor: installing, projects and scenes, building worlds,
scripting workflow, testing, version control and shipping a game. The Lua API is
in [SCRIPTING.md](SCRIPTING.md).

## New here?

Start RIFT and press **Learn > Start the Tutorial** (or **Help > Start the Tutorial**
with a project open). It takes about ten minutes and makes a small game in a project
of its own: a part you move, colour and turn into a goal with a script, then walk to and
win, save, and see how to build into a program anyone can play.

## Installing and updating

RIFT comes with [RIFT Launcher](https://samovr.github.io/riftlauncher/). Install the launcher, make
your free account (during the closed beta that takes an invite), then open its **RIFT** page and press **Install**. No
administrator rights are needed. The launcher also keeps RIFT up to date, and
its RIFT page is where you uninstall it. Uninstalling never touches your
projects.

During the closed beta RIFT needs you to be signed in to RIFT Launcher. You can
open RIFT from the launcher or by itself: opened by itself, it finds the
launcher and starts it if it is closed. If nobody is signed in, RIFT shows a
sign-in screen with a button that opens the launcher.

## Your account

Your name and avatar are in the top right corner of the editor. Click it to see
your level, your roles and your license, to open **Edit Avatar**, **View
Profile** or **Account Settings** in RIFT Launcher, and to sign out. The same
avatar is your character when you press Play and when you play online.

**Show friends what I'm editing** lets your friends see "Editing <your place>
in RIFT" next to your name in the launcher. Untick it to keep that to yourself.

Games you play from the launcher have your friends with them: **F2** in a game shows them, with
Invite while you host and Join on a friend hosting the same game. A game never needs the launcher;
started any other way, it just has none of that. After a crash, RIFT can hand its report and crash
dump to the launcher instead of opening a GitHub issue: turn on **Send crash reports through RIFT
Launcher** in Preferences > Updates. The launcher shows you the report and sends it only if you say so.
Games and RiftPlayer started from the launcher hand it their crash reports on their next start, the
same way.

## Safe mode

A place that was not made on your computer (one you downloaded, or a template
someone published) opens in **safe mode**: you can look at everything and read
every script, but Play, hosting, Run in Player and Build are off, so none of
its scripts run. RIFT shows how many scripts the place has and points at lines
worth reading first, such as a module loaded by number or text spelled out in
numbers. Click **Trust this place** to switch safe mode off for it; the orange
**Safe mode** note in the status bar opens the question again.

Scripts in RIFT can never reach your files, other programs or the internet,
trusted or not. Safe mode is there so that a script you have not read does not
get to spoil a game you are about to work on.

## Projects and scenes

A **project** is a folder:

```
My Game/
    project.json          name, version, start scene, window settings
    scenes/
        Main/
            scene.json    the objects of the scene
            scripts/      the scene's Lua files (one per Script object)
    assets/               textures, sounds and models used by the scenes
        textures/ sounds/ models/
    scripts/              Lua modules shared by every scene (require("Name"))
    Builds/               File > Build Game puts games here by default
```

Everything is plain text (JSON and Lua), so projects work well with git (see
[Source control](#source-control)). Paths in scenes are relative to the project,
so the folder can be moved or shared.

The scenes do not have to live in `scenes/`: File > Project Settings > **Scenes
folder** points the project at any folder inside it (`Levels`, `Content/Scenes`,
...) and can move the existing scenes there.

The **home screen** opens when no project is open. Its **Home** page has a
section for each thing: your recent projects (with a picture of the scene as it
was last saved), new from a template, and the examples, each with a link to its
own page (**Projects**, **Templates**, **Examples**) that shows all of them. At
the side are your RIFT Launcher account, updates, and the guides. The search box
in the top bar finds in the page that is open (on Home, in every section).
Right-click a project to show it in Explorer or take it off the list; the
Projects page sorts them by name or by when you opened them.
**New project** creates one from a template (Empty, Baseplate) in your
projects folder (`Documents\RIFT Projects` unless you choose another in
Preferences); the template tiles and the examples start one directly. Opening an
example asks where to put your copy. The **Learn** page has the guides to read
right there, and **What's New** the list of changes.
Dropping a project folder onto the window opens it too.

The examples are small starters to build your own game on. Each is a whole game that
works from the first Play, with short scripts to read and change; the scripts find what
they work on by its tags and attributes, so copying a part in the editor adds to the game
without touching a script.

- **Obby**: six stages (stepping stones, bars to jump, sliding platforms, a sweeper,
  tiles that give way, a climb) with checkpoints that must be reached in order and a best
  time. `ScriptService > Stages` keeps the stage and time, `Obstacles` runs everything
  tagged Hazard, Mover, Spinner or Vanishing (their attributes say how far, how fast), and
  `StarterGui > Hud` shows the stage and the time.
- **Coin Collector**: coins on a park island, a shop that sells faster running and higher
  jumps, and a save (DataStoreService) that keeps both. `ServerStorage > PlayerData` is the
  one place the data lives; `Coins` and `Shop` use it. Add a line to `UPGRADES` in `Shop`
  and a pad tagged ShopPad to sell something new.
- **Tile Fall**: a round game for a group. Players wait in the lobby, then stand on tiles
  high over the sea that drop a moment after someone stands on them; the last one standing
  wins. `ScriptService > Rounds` has the round's numbers at the top (set `MIN_PLAYERS` to 2
  for real matches), and `ReplicatedStorage > Status` is the line every screen shows.
- **Firefight**: a first-person shooter with two maps: the Sunken Temple, a flooded courtyard ringed by
  broken columns, and the Night Train, where you fight through the carriages and over the roofs while the
  desert rushes past. It opens in a sandbox: `Tab` shows a menu that starts a 5 v 5 match against bots,
  puts single bots where you look, makes them harmless for target practice, or takes you to the other map
  (in the editor's Play, open the other scene instead). Left mouse fires, right
  mouse aims, `R` loads, `1` and `2` change guns, `Shift` sprints, and `C` crouches or slides.
  `ReplicatedStorage > Guns` has every number of the two guns (damage, rate of fire, recoil), and
  the top of `ScriptService > Match` the match's (bots a side, their aim, the score to reach). Every
  shot is checked by the server, so it works online as it is. Both maps run the scripts in the project's
  `scripts` folder; a map of your own needs a scene with the same scripts and a line in `MAPS` at the top
  of `Menu.lua`. The shapes, the hands and the sounds come from `tools/make_firefight.py` and
  `tools/make_night_train.py`; the photo-scanned pictures and the models are free to use (see
  `assets/CREDITS.txt` and `assets/CREDITS-NightTrain.txt`). Like Canyon, it wants a good graphics card.

**Canyon** is a walk along a river through a desert canyon, to show how real RIFT can
look. Its rock, sand and plants are free photo scans from Poly Haven (see
`assets/CREDITS.txt`). It needs a good graphics card: if it runs slowly, turn things
off in the Esc menu's Graphics, the most helpful being Terrain relief and Light in the air.

**Scenes**: File > New Scene (Ctrl+N), File > Open Scene, File > Save Scene As
(Ctrl+Shift+S). The start scene (the one a built game begins with) is set in
File > Project Settings, along with the game's name, version, icon and window size.
**Crash report URL** there (empty: off) is for a built game started without the launcher: after a
crash it asks the player once whether to send the report there, as JSON (`product`, `game`,
`version`, `engine`, `gpu`, `report`: the text, never the crash dump). A player's "No" is kept for
that game.

Saving (Ctrl+S) writes the scene and every changed script. Every few minutes an
autosave is written next to the scene (`scene.autosave.json`); your scene file is
only changed when you save. The title bar and ribbon show a dot while there are
unsaved changes, and closing or switching scenes asks before throwing them away.

![The editor](images/editor.jpg)

## The editor window

| Panel | What it does |
|---|---|
| **Viewport** | The 3D scene. While playing it shows the game. |
| **Explorer** | The instance tree: services (Workspace, Lighting, ...), parts, models, scripts. |
| **Properties** | Every property of the selected objects, plus attributes and tags. |
| **Output** | Messages from scripts (`print`, `warn`, errors) and from the engine. |
| **Assets** | The project's files. Drag them into the scene. |
| **Script tabs** | One per open Lua file, next to the Viewport. |

The menus are in the window's title bar: drag the free part between them and the project's
name to move the window. Preferences > Appearance > **Menus in the title bar** (off) brings
Windows' own bar back.

Panels can be moved, docked and tabbed anywhere; View > Reset Layout restores the
default. View also toggles the grid, shadows, wireframe, statistics and the GUI
preview.

**Ctrl+P** (or the magnifier in the status bar) finds anything by name: every command
in the menus, every panel, Notifications, and, as you type, objects in the scene,
scripts and things to insert. Each command shows its shortcut.

The ribbon collapses to its tabs: double-click a tab, press the chevron at its right
end, or Ctrl+F1. Clicking a tab opens it again. RIFT remembers it.

Settings live in three places, linked to each other: **File > Project Settings** (this
game: name, window, start scene), **World Settings** (this place: gravity, characters,
wind, sky) and **Preferences** (you: the editor's look, keys, graphics). Preferences
work with no project open, from the File or Edit menu or Ctrl+,.

Project Settings > **Security** has **Enable Studio Access to API Services**, as in Roblox
Studio. It is off until you turn it on: Play in the editor cannot use DataStores (their
calls fail), so a playtest never changes saved data. The built game always can.

Long jobs (building a game, copying an example, importing files, generating terrain,
autosaving) run in the background: the status bar shows how far along they are, with
Cancel where stopping is safe, and the editor stays usable.

### Camera

| Input | Action |
|---|---|
| Right mouse + move | Look around |
| Right mouse + W A S D, Q E | Fly (Shift faster, Ctrl slower) |
| Mouse wheel | Move towards / away from the point under the mouse |
| Middle mouse drag | Pan |
| Alt + left drag | Orbit around the point in the middle of the view |
| F | Frame the selection |
| Axis widget (top right) | Click X, Y or Z to look along that axis |

The eye button in the top right of the viewport sets the camera speed, field of
view and grid step.

### Selecting

- **Click** a part. Parts inside a Model select the whole Model (like Roblox); **Alt + click** selects the part itself.
- **Ctrl or Shift + click** adds or removes objects.
- **Drag on empty space** to select everything in the box.
- In the Explorer: click, Ctrl + click, Shift + click for ranges.
- **Esc** clears the selection; **Ctrl+A** selects everything in Workspace.

### Moving, rotating, resizing

Pick a tool on the ribbon (Home or Model tab): **Select** (Ctrl+1), **Move**
(Ctrl+2), **Scale** (Ctrl+3), **Rotate** (Ctrl+4) and **Transform** (Ctrl+5). The
**World / Local** button on the Model tab switches the axes (Ctrl+L).

- Move and rotate work on any selection, around the last selected object.
- Scale shows a coloured ball on each side of a part: drag one and the opposite side stays put. Hold **Ctrl** to resize both sides at once and **Shift** to keep the proportions.
- Transform shows a box around the part with handles on its faces, edges and corners, for resizing in several directions at once.
- **Snap** on the Model tab is lit when snapping is on; the three fields next to it are the move step (studs), rotation step (degrees) and resize step. Hold **Ctrl** while dragging to ignore snapping for a moment.
- Typing exact numbers in Properties works too; dragging a number field changes it live.

Every change can be undone (Ctrl+Z / Ctrl+Y); the Edit menu shows what will be undone.

### Colours and materials

**Color** on the ribbon colours the selected parts (and the parts in
selected models); the bar under it shows their colour. Its palette has
Roblox's 64 BrickColors, the colours you used last, a picker and a hex field.
The button next to it changes their **material**: a grid of every material
with a preview, grouped and searchable. In Properties, the palette button next
to any colour and the Material field open the same pickers.

**View > Materials** opens the Materials panel: 22 ready-made looks (wood,
metal, glass, stone and more) and your own, each shown on a ball and a block.
Pick one, change its base material, colour, transparency, reflectance and
textures (colour, normal, roughness and so on, with their tiling), then **Apply
to selected**. **From selected** starts from a part's look, and **Save in
project** keeps it with the project for every scene in it.

### Graphics

**Lighting** in the Explorer holds what the game looks like: `HDR`, `SoftShadows`,
`AmbientOcclusion` and `ScreenSpaceReflections` are switches in its properties, and
post effects are objects inside it (**Insert > Post Effects**: Bloom, Sun Rays, Color
Correction, Blur, Depth Of Field). `HDR` and `SoftShadows` are on to begin with; the
other two are off until you turn them on. A Baseplate project also starts with a
little bloom and sun rays.

Each can also be turned off for this computer alone, without changing the game: the
**Graphics** group on the ribbon's **View** tab (and **Preferences**), and **Graphics**
in the Esc menu of a built game.

### Photo-real looks

Good scans do most of the work: free ones are at polyhaven.com and ambientcg.com.

1. In **Lighting**, insert an **Atmosphere** (Insert > Objects) and, if you like, tick the extras the game should have: **AutoExposure**, **AmbientOcclusion**, **ScreenSpaceReflections**, **VolumetricLighting**, or **GlobalIllumination** with **Technology** set to Future. They are off by default, as in Roblox. A **Sky** with six pictures replaces the sky. Keep HDR on.
2. Import a glTF model as a MeshPart: it brings its own textures. Or insert a **Surface Appearance** into a part and fill in its maps, with **TextureScale** set to the studs one repeat should cover. For a look many parts share, put a **MaterialVariant** in **MaterialService**, and name it in each part's **MaterialVariant**, or in MaterialService's **<Material>Name** for all parts of that material.
3. For terrain, put a Surface Appearance under **Terrain** for each group of materials you use. There are four: soil (Grass, Ground, Mud), sand (Sand, Snow, Salt), rock (Rock, Slate, Basalt and the rest) and sandstone (Sandstone, Limestone). **Displacement** gives it real relief up close.
4. Insert a **Scatter** under Terrain for plants and stones: a model, a material to grow on, and how many.
5. Set **Terrain.WaterFlow** to make rivers run.

Lighting then comes from the sky, so **Ambient** only stands for light bounced off the world: warm and low in a canyon, for example.

### Portals

**Insert > Portal Pair** makes two doors that lead into each other. Stand them
anywhere: you see through one what is beyond the other, and characters, loose parts
and the camera pass through as if the two doors were one. Nothing fades or jumps, so
spaces can be bigger inside than outside, or a corridor can come back to where it
started.

- A portal is a **Portal** object inside a part. Its **Face** is the side of the part that is the window, and its **Target** is where it leads. For a one-way door, leave the other's Target empty.
- The door part must have **CanCollide** off, and any wall behind it needs an opening: things go through when their middle passes the face.
- Portals can look into portals. **RecursionDepth** says how deep the view goes (3 at first); each level costs another view of the scene, and there are at most 12 views a frame (24 while recording a video). The portals in sight come first, then those inside them.
- What you see through a portal is lit, reflected and glowing as if you stood there, so nothing changes as you go through. Only **DepthOfField** and **Blur** are not shown through one.
- To let light through as well, tick **Lighting.PortalLighting**: the sun, the sky and the lamps of the place behind a portal shine out of it as through an open door, with the shadows of whoever stands in it, and somebody who walks through goes from light to dark bit by bit. It is off at first. Untick **PassesLight** on a portal that should stay only a picture. The four nearest portals count, up to 400 studs away; light does not go through two portals in a row.
- Portals of different sizes can change the size of who goes through: tick **ChangesSize** on either of the two. Whoever walks through a small door and out of one six times as high is six times as big there, with steps, jumps, tools and camera to match, and gets their own size back on the way back. Loose parts change size too. Give both doors the same proportions, so that the view fits the opening; the height decides. Nobody gets smaller than a tenth or bigger than 20 times their own size.

#### Places with their own light

To give a place its own sun, sky and haze (another dimension behind a portal, a cave, a room where it is always night), put a part around it with **Transparency** 1, **CanCollide** off and **Anchored** on, select it, and insert a **LightingZone** (Insert > Sky and Lighting).

- Whoever is inside the part's box sees the zone's light instead of Lighting's, and so does everybody who looks in through a portal. Of zones inside each other, the smallest around the camera counts.
- It has Lighting's settings for the sun, the sky's colours, ambient light, fog and exposure, and takes a **Sky**, **Atmosphere**, **Clouds**, **Weather**, **BloomEffect**, **ColorCorrectionEffect** and the other effects as children. What it does not have, that place does not have.
- **Technology**, **GlobalIllumination**, **AutoExposure** and the other switches stay on Lighting, for the whole game.
- The light changes at the box's edge, at once: hide the edge behind a portal, a bend or a door.

### Inserting

The ribbon's Home tab has buttons for a part and a script. **More**, the **Insert**
menu and the Explorer's **+** (Insert Object) are one list: a search box, what usually
goes inside the selected object, then everything by group:

- **Parts**: Part, Sphere, Cylinder, Wedge, Corner Wedge, Spawn Location, Seat (characters sit on it), Vehicle Seat (sit down and drive the hinges in its model), TrussPart, MeshPart. New parts land on the surface in the middle of the view.
- **Organisation**, **Code**, **3D Interfaces**, **Light and Sound**, **Effects**, **Sky and Lighting**, **Physics** (constraints and movers; see the [scripting reference](SCRIPTING.md#constraints)), **GUI**, **Values** and **Animation**. Scripts go inside the selected object, or into ScriptService / StarterPlayerScripts / ReplicatedStorage; GUI elements into the selected ScreenGui, BillboardGui, SurfaceGui or Frame, or a new ScreenGui in StarterGui.
- **Effects** from the Insert menu and More go on the selected part with their attachments made and linked: select two parts before inserting a Beam to stretch it between them (one part: across it); a Trail goes on the selected part. In the Properties panel, click a colour bar or a curve to edit it.
- **Ready-made**, at the end: character rigs (R15 and R6) to animate, a Portal Pair, effects (Magic Beam, Speed Trail, Embers, ...), and gameplay pieces with their scripts: Kill Brick, Spinner, Coin, Jump Pad, Moving Platform, Checkpoint, Door, Finish Line, a Sword and other tools, a Leaderboard script, and character scripts (Sprint, Ledge Grab, Fall Damage, Health) that go into StarterCharacterScripts. Their scripts are ordinary Lua: open them to see how they work. Tools go into StarterPack, so every player spawns with them.

The **+** at the end of the Explorer row under the mouse opens the same list
and inserts into that object, as in Roblox Studio.

Right-click in the Explorer for the same menu plus Rename (F2), Cut / Copy /
Paste / Paste Into / Duplicate (Ctrl+D), Delete, Group (Ctrl+G), Ungroup
(Ctrl+U), Select Children and **Copy Lua Path** (puts `workspace.Map.Door` on the
clipboard).

Drag objects in the Explorer to move them: drop on a row to put them inside it.
Their position in the world does not change. The Explorer lists things as Roblox
Studio does: the services in its order, and inside them Camera and Terrain first,
then everything by name.

### Terrain

**Terrain** on the ribbon (or **View > Terrain Editor**) opens the
Terrain Editor:

- **Create**: pick the area, the height, how hilly and mountainous it is, water and caves, then **Generate**. A different **Seed** gives different land. **Clear Terrain** removes all of it.
- **Edit**: brushes you drag over the land in the viewport. **Add** and **Subtract** build and carve, **Grow** and **Erode** raise and wear the surface gently, **Smooth** rounds it off, **Flatten** levels it to the height where you start the stroke (or a fixed height), **Paint** changes only the material. Hold **Ctrl** to reverse a brush (Add ↔ Subtract, Grow ↔ Erode) and **Shift** to smooth. **[** and **]** change the size, **Esc** goes back to selecting. Pick the material from the swatches under the brush settings.
- Loose parts float in the water you make or sink in it, by their **Density** (below 1 floats): rafts, crates and boats need no script.
- **Colours**: the water's colour and transparency, and the colour of every terrain material.

Every stroke, Generate and Clear is one undo step (Ctrl+Z). Terrain is saved
next to the scene as `terrain.bin`.

### Voxels

**Insert > Parts > VoxelGrid** puts a floor of small cubes in the world. With
a VoxelGrid selected, tick **Build with voxels** in the corner of the viewport:
a click adds a cube of voxels next to the face under the mouse (or into an
empty grid), **Erase** or **Shift**+click takes them away, and dragging keeps
going. Pick the size (1 to 8 voxels a side) and the colour there. Every stroke
is one undo step. `GridSize` and `VoxelSize` in the Properties panel set how
many voxels it holds and how big each one is; scripts can do the rest
(see VoxelGrid in the scripting reference).

### World Settings and presets

**World** on the ribbon (or **View > World Settings**, or "World Settings" in
Ctrl+P) shows how the whole world behaves in one window, instead of on
Workspace, StarterPlayer, Players, Lighting and the rest one at a time. It
opens on its own in the middle of the window; dock it anywhere. In a narrow
place the categories become a list at the top and values go under their names.

- On the left: **World** (gravity, time scale, how fast characters fall), **Physics & simulation**, **Character** (moving, jumping, health), **Wind & air**, **Environment** (time of day, fog, atmosphere, clouds, weather, water) and **Rules** (players and respawning). Click a group to see only that.
- **Search** finds a setting by its name or by what it is about ("weight" finds Gravity), in every category.
- **Advanced** also shows the fine tuning: the step rate, solver passes, damping and top speeds. **Modified only** shows just what you changed.
- Every setting says what it does and in what unit. A changed one is coloured and has a reset button that puts it back to RIFT's default. The limits are the same as in Properties.
- At the top it works out how high and how far a jump goes, and how long a fall off the world takes from the spawn, as you change gravity and jumping.
- Settings that work against each other get a warning (fall damage in zero gravity, a terminal velocity below the jump speed, parts too fast for the step rate). The warning only says so: nothing is changed for you.

Every change is a normal edit of those objects: one Ctrl+Z undoes it, and
while playing it lasts until you stop, as in Properties.

**Collision Groups** (under More settings) says which parts pass through each other: add a
group, put parts in it with their **CollisionGroup** property, and untick it against the
groups it should not collide with. Teammates can then walk through their own door, say.

**Presets** are whole worlds in one click: **Default**, **Moon**, **High
gravity**, **Zero gravity**, **Windy**, **Storm** and **Arcade**. Choosing
Apply first shows each value that will change, from what it is now to what it
will be; a preset only sets the values it lists, and it all undoes as one step.
Storm adds Clouds and Weather to Lighting if the place has none.

**Save as Preset** keeps this place's settings that differ from the defaults
(pick which categories), to use in other places. Your presets can be renamed,
duplicated, deleted and set as the **Default for New Places**: new scenes and
new projects then start with it. They are `.riftpreset` files in
`%APPDATA%\RIFT\presets`; **Export** and **Import** share one as a file. An
imported preset is checked first: settings it does not know are left out,
values past the limits are brought within them, and you see a list of both.

### Animations

**Animation** on the ribbon (or **View > Animation Editor**)
opens the Animation Editor under the viewport. **Insert > Animation >
Character Rig** adds a body shaped like the players' characters to practise on.

1. Select the rig (any model with a Humanoid or AnimationController and Motor6D joints, or glTF MeshParts with bones) and click **Edit**. Bones are shown as dots over the model: click one to pose it, or click its row on the timeline.
2. Move the red line on the timeline to a time and pose the rig with the **Rotate** and **Move** tools: limbs turn around their joints, and every change is keyed at that time (diamonds appear on the joint's row).
3. Drag diamonds to move keys (Shift: no snapping), right-click one for its easing, Delete removes the selected key. **Key All** keys every joint as it is now. Name a keyframe to get `KeyframeReached` events. Double-click the **Markers** row (or the flag button) to add a marker: `track:GetMarkerReachedSignal(name)` fires there with its value.
   The **Curves** button shows how the selected joint turns. Pick the **Bezier** easing, or drag the two handles of a key's curve, to shape how it leaves the key and arrives at the next; right-click a handle to make it straight again.
4. Set the **Priority** and **Loop**, press Play to preview, and **Save**: the animation goes to `assets/animations/<Name>.anim`, which is its AnimationId. The **+** button also adds an Animation object with that id to ReplicatedStorage.

**Hold** puts a tool in the rig's right hand while you animate: pick one from
the game, and its Handle hangs from a `RightGrip` joint in the hand. That joint
has its own row on the timeline, named "Handle": key it like a limb to swing a
sword or aim a gun, and the game moves the tool the same way.

The open button lists the game's animations, those in the rig's glTF file, and the built-in ones (opening a
built-in one makes a copy to change).

### Assets

The Assets panel shows the project folder. Drag files from Windows Explorer onto
the editor window to import them (images go to `assets/textures`, sounds to
`assets/sounds`, models to `assets/models`). Then drag them from the Assets panel:

| Drop this | onto | and you get |
|---|---|---|
| Image | a part | the part's Texture |
| Image | a GUI element | an ImageLabel, or the image of an ImageLabel / ImageButton |
| Sound | a part | a 3D Sound in that part |
| Sound | empty space | a Sound in SoundService |
| Model (.obj, .fbx, .gltf, .glb, .vox) | anywhere | a MeshPart with the model's size, colour and texture |
| scene.json | anywhere | opens that scene |

Asset properties (Texture, SoundId, MeshId, Image) also accept a dropped file or
a file chosen with the folder button; files from outside the project are copied
into its assets folder.

![An imported model](images/models.jpg)

### Toolbox

The **Toolbox** (View > Toolbox, a tab next to Assets) is a library of models
you can drop into any project. **RIFT** has ready-made ones (a door that opens
with E, a bench to sit on, a sign, a street lamp, a tree, a treasure chest);
**My Models** are the ones you saved. Click a card to put it in the middle of
the view, or drag it to where it should go; one Ctrl+Z takes it out again.

To save your own, select it and press **Save Selection** (or right-click it in
the Explorer > **Save to Toolbox**). Its scripts and the images, models and
sounds it uses are saved with it, and copied into a project when you insert it.
Right-click a card to rename it, delete it, make a new picture of it or find its
folder (`%APPDATA%/RIFT/Toolbox`).

#### Packages

A **package** is a ModuleScript with a version, to use in many places: a signal
library, a state machine, your own helpers. Select the module (its helper
modules go inside it), press **Save Selection** and tick **Package**. It needs a
name (`signal`), a version (`1.2.0`) and the packages it uses: `promise ^2.0.0`.

| Written | Means |
|---|---|
| `promise 2.1.0` | that version |
| `promise ^2.1.0` | 2.1.0 or newer, below 3.0.0 (`^0.2.0`: below 0.3.0) |
| `promise >=2.1.0` | 2.1.0 or newer |
| `promise` | any version |

The Toolbox's **Packages** tab installs them, with everything they need, into
`ReplicatedStorage.Packages`; scripts load one with `require("signal")`. When the
Toolbox has a newer version, the button says **Update**: it replaces the module,
your changes to it included. One Ctrl+Z takes an install or update back. A
place has one version of each package, so an update another package cannot work
with is refused, and the message says which one. To remove a package, delete it
in the Explorer. A package you changed in a place is saved as its next version the
same way.

### Models that collide as they look

A new MeshPart collides as its model does: you can walk through its doors and stand in
its hollows. While it moves (**Anchored** off) it is made of a few convex pieces, so a chair
still has legs to knock over. **CollisionFidelity** in Properties changes that:
PreciseConvexDecomposition for more pieces, Hull or Box for things there are many of.
MeshParts from before 0.9 stay boxes until you change it.

### GUI

ScreenGuis in StarterGui are drawn over the viewport while editing (View > GUI
While Editing). Click an element to select it and drag a selected element to move
it. Sizes and positions are UDim2 values: a fraction of the parent (Scale) plus
pixels (Offset), edited per axis in Properties. Text has a **Font**, an outline
(**TextStrokeTransparency**) can fill its element (**TextScaled**), and with
**RichText** parts of it can look different (`<b>bold</b>`); any element can be
turned (**Rotation**). Insert > GUI > UIGradient (with an element selected)
shades it with a gradient.

A selected element has handles: drag a corner or an edge to resize it (the
opposite side stays put). The bar over the viewport lines elements up (left,
centre, right, top, middle, bottom) and switches Size and Position between Scale
and pixels at a click. **Preview** shows the GUI as it looks on a phone, a
tablet, a laptop or a big screen, to check it fits everywhere. A
**UISizeConstraint** keeps an element between a smallest and a largest size, and
a **UIPageLayout** turns its children into pages that slide from one to the next.
**AutomaticSize** makes an element as big as its text and what is inside it, a
**UIListLayout** can wrap and share out free room (**HorizontalFlex**, or a
**UIFlexItem** in one element), and a **CanvasGroup** fades, tints and rounds
everything inside it as one picture.

Menus work with a controller without a script: in the game (and while testing) Select
goes to the first button, the left stick or the D-pad moves on, A presses and B
leaves. **SelectionOrder** says where it starts and **NextSelectionDown** and the
others where it goes from there, when the nearest one is not what you want.

GUI in the world shows in the viewport too: a **BillboardGui** in a part floats
over it (Size's Scale is in studs, so it shrinks with distance; Offset is in
pixels), and a **SurfaceGui** is drawn on the face its `Face` property picks,
like a sign. Its `CanvasSize` is the face in GUI pixels (or use `SizingMode`
PixelsPerStud).

### More languages

Insert a **LocalizationTable** (Organisation; ReplicatedStorage is a good place for it) and press **Collect Texts** in
its Properties. That writes `assets/strings/strings.csv` with a row for every text of the scene's GUI and prompts.
Open it in a spreadsheet and give each language a column, named by its code: `cs`, `de`, `ja`, `pt-br`.

| Key | Source | Context | Example | cs | de |
|---|---|---|---|---|---|
| | Play | | | Hrát | Spielen |
| | Score: {1} | | | Skóre: {1} | Punkte: {1} |
| win | {name} wins! | | | {name} vyhrává! | {name} gewinnt! |

- A text that is in the **Source** column is shown in the player's language, with nothing to change in your scripts.
  What is in `{ }` stands for anything: `Score: {1}` is also found for "Score: 250".
- **Key** is for scripts that ask for a text by name (`FormatByKey`, see SCRIPTING.md).
- A text or a language that is missing is shown as it was written. A player from Brazil gets `pt-br`, or else `pt`.
- Collect Texts again whenever you have added more: it only adds what is not there. Texts that scripts make are yours
  to add. Close the file in your spreadsheet first; Excel does not let others write to it.
- **Test in** (in the same place) picks the language Play shows. Changes to the file show while the game runs.
- Turn off **AutoLocalize** on text that must stay as it is, such as players' names.

A built game starts in the language Windows is in. A game with more than one language has a choice in its settings,
which is remembered. Japanese, Chinese, Korean and Thai use the fonts of the player's Windows. Arabic, Hebrew and Hindi
are not drawn properly yet: RIFT writes every text from left to right, letter by letter.

## Scripts

A **Script** is an object in the Explorer and a `.lua` file in the scene's
`scripts/` folder. Double-click it (or press Enter on it) to open it.

- The editor checks the syntax as you type: the line with an error turns red and the script's bar shows the message (click it to jump there).
- Errors while playing are shown in the Output; click a line to jump to the script and line. The tab marks the line too.
- **Suggestions** pop up as you type, and after `.` or `:`: the Lua keywords, the API (`game`, `workspace`, `Vector3.new`, `Enum.Material.Grass`, ...), the names in your file, and the members of what is before the dot: `workspace.Map.` lists Map's children, properties and events, `game:GetService("Players").` the Players service's, `script.Parent.` those of the script's part, and simple locals (`local door = workspace.Door`) are followed too. Tab or Enter takes one; Ctrl+Space asks for them.
- Enter after `then`, `do`, `else`, `repeat` or `function()` indents the next line and adds the `end` (or `until`) if the script has none for it yet (Preferences > Scripts > Close brackets, quotes and blocks). Selecting a word marks it everywhere in the script.
- Ctrl+S saves (while playing it saves just that file, and the script [starts again at once](SCRIPTING.md#hot-reload)); Ctrl+F finds and replaces in the file: Enter (or F3) goes to the next match, Shift+Enter (or Shift+F3) to the previous one, and the box keeps the focus until Esc or a click elsewhere. Every match is marked, and the box says which one you are at ("3 of 12"). Ctrl+G goes to a line by its number; the +/- buttons change the text size.
- The **Outline** tab beside Properties lists the script's functions (click one to go there) and everything that looks wrong in it. Ctrl+Shift+T opens again the script tab you closed last, at the line you were on.
- **Find in Scripts** (Ctrl+Shift+F, also in the View menu) searches every script of the scene as you type; click a result to open the script at that line. Replace All changes them all (in the editor; saving writes them).
- The files are plain Lua, so you can also edit them in VS Code or any other editor: changes are picked up within a second. If a script was changed on disk *and* has unsaved edits in RIFT, your RIFT version is kept and you are told.
- Duplicating or pasting an object gives its scripts their own copies of the files.
- **ModuleScripts** return a value and are loaded with `require(module)`. Modules in the project's `scripts/` folder are shared by all scenes: `require("Name")` loads `scenes/<scene>/scripts/Name.lua` if it exists, else `scripts/Name.lua`.

See [SCRIPTING.md](SCRIPTING.md) for the API.

## Playing

**Play** (F5) runs the scene in the viewport. The game runs on a copy of the
scene: whatever it changes (moved parts, destroyed objects, new instances) is
thrown away on **Stop** (Shift+F5). **Pause** (F6) freezes the game.

- Click the viewport to give the game the keyboard and mouse. The character walks with W A S D, jumps with Space, and the camera turns with the right mouse button. **Esc** gives the mouse back to the editor.
- Tools: the number keys equip the tools on the backpack bar; <kbd>`</kbd> (the key left of 1) opens the inventory with all of them, a search box, and slots to drag them into.
- Chat: <kbd>/</kbd> opens the chat box (top left), Enter says it to every player, with a bubble over your character's head.
- **Test players**: the list next to Play sets how many players join (1 to 8). Each gets a character and its own client; while playing, the player list next to the Client / Server switch picks whose view you see and control.
- The game runs as a **server** and a **client**, like Roblox. The **Client / Server** switch next to Stop picks which one you see. Client: the player's view, where you play. Server: the server's world with the editor camera, where you can select and move objects and watch the change reach the client.
- The Explorer shows the world you are looking at, so it lists the client's objects (PlayerGui, PlayerScripts, whatever LocalScripts create) on the Client side and the server's on the Server side. Output lines are tagged Client or Server.
- `print` output appears in the Output panel with the game time.
- **Test > Run in Player** (Ctrl+F5, also on the ribbon's Test tab) saves and starts the standalone player on the project, exactly as a finished game will run.

![Playing in the editor](images/play.jpg)

### What takes the time

**View > Profiler** (Ctrl+F6; in RiftPlayer Ctrl+F6 or the Esc menu's settings) puts a box over the 3D view with,
for an average frame:

- the whole frame, in milliseconds and frames per second (16.7 ms is 60), with its draw calls and triangles,
- each **system**: Physics, Scripts, Characters, GUI, Network, Replication, Sound and so on. *Waiting for the display* is time to spare (V-Sync) or the graphics card being behind,
- each **render pass** (Shadows, Terrain, Parts, Water, Post processing, ...): what it takes on the processor, what it takes on the graphics card, its draw calls and its triangles,
- the **scripts** that take the most.

It costs nothing while it is off. **View > Performance** has the history as graphs, and can record which functions
in your scripts take the time.

### Playing online

One computer hosts, and others join it by its address. Everyone needs the same
game: the same project, or the same built game. Scripts and assets are not sent,
only the world and what happens in it. Up to 32 players can join.

**In the editor**, on the ribbon's Test tab, in the **Online** group:

- **Host**: choose a port (53640 unless you change it) and press **Start hosting**. The game starts, and others can join until you press Stop.
- **Join**: type the address and press **Join**. Open the same project first.

Nobody types a name: everyone is named by their RIFT Launcher account (the host checks it). A game a launcher didn't start can still host and play; a Debug build lets players without an account in as guests, named "Guest 1", "Guest 2" and so on by the host.

**In a built game**: press Esc and open **Online**. Host restarts the game for
everyone to join; Join takes an address like `192.168.1.20`, or `192.168.1.20:53641`
with another port. Other people playing means the menu does not pause anything,
and the game keeps running when its window is minimized.

**From the command line**, for a built game or the player:

```
MyGame.exe --host [port]
MyGame.exe --join <address[:port]>
MyGame.exe --server [port]
```

`--server` is a dedicated server: no window of its own beyond a console showing
what scripts print, and no player of its own, only the ones who join. Close it to
stop it.

**Getting through**: on the same network, use the host's local address. Across the
internet, the host's router must forward the port (TCP) to the host's computer, and
others use its public address. Windows asks the first time whether to let the
program through its firewall: allow it. Only join people you trust, and only host
for people you trust: a player's own computer says where its character is (**Check
movement** in Project Settings > Engine limits has the host refuse moves through walls).

## Source control

RIFT works with **Git** (install [Git for Windows](https://git-scm.com/download/win)
once), laid out like Visual Studio's source control. Everything is also in the
**Git** menu.

**Git Changes** (View > Git Changes; it opens as a tab next to the Explorer) is where you commit:

- **Create Git Repository** turns a project into one, with a `.gitignore` that leaves out builds and autosaves. New projects can start as repositories (the checkbox in New Project, or Preferences > Source Control).
- The top row picks the **branch** (or checks out one from the server), and has **Fetch**, **Pull** (with how many commits are waiting), **Push** (with how many are yours) and **Sync** (pull, then push).
- **Changes** lists the files that differ from the last commit; **Staged Changes** the ones going into the next commit. Hover a file for **+** (stage), **-** (unstage) and undo; click it to see its diff. **Commit Staged** records what is staged, or **Commit All** everything when nothing is staged (Ctrl+Enter). The arrow next to it has Commit and Push / Sync and **Stash All**; **Amend** replaces the last commit.
- When a pull or merge clashes with your changes, the conflicted files are listed with **Keep Mine**, **Take Theirs** and **Mark Resolved**, and **Abort** goes back.
- **Stashes** are changes put aside: Apply, Pop or Drop them.

**Git Repository** (Git > Git Repository, or Manage Branches) opens beside the
viewport, like a document:

- On the left, the **branches**: yours, the server's (Remotes) and tags, with how many commits each is ahead or behind. Double-click to check one out; right-click to merge it into yours, make a branch from it, rename, push or delete it.
- In the middle, the **history graph** of every branch: each branch has its own coloured lane, merges join them, and badges show where branches and tags point. Arrows mark commits that are only yours (outgoing) or only on the server (incoming). Filter by message, author or id.
- On the right, the selected commit: its message, author, parents and the files it changed; click a file for its diff. Right-click a commit (or Actions) to make a branch or tag there, check it out, revert it, cherry-pick it or reset your branch to it.

To back the project up on GitHub, create an empty repository there and paste
its address in "Connect to a Server". Signing in happens in Git's own window
the first time. The first commit asks for your name and email if git does not know them yet.

## Building a game

**File > Build Game** (Ctrl+B) creates a folder (by default `Builds/<Game>` in
the project) with:

```
My Game.exe      the RIFT player, renamed, with the game's icon (Project Settings > Icon)
data/            the engine files the game needs
<Game>.riftgame  everything of the game, encrypted
```

**For** picks what the build is for:

- **A folder to zip and share**: the folder above.
- **Testers: a .zip to send**: the folder, and `<Game> <version>.zip` beside it, ready to send to testers.
- **Steam: a SteamPipe upload**: enter the game's Steam **app ID** and **depot ID** (Steamworks > your app >
  SteamPipe > Depots; they are kept in `project.json`). The game goes into `Builds/Steam/content`, with
  `scripts/app_build_<app>.vdf` and `upload.bat` beside it. Run `upload.bat <your Steam build account>` with
  `steamcmd` from the Steamworks SDK on PATH, then set the build live in Steamworks.

**Smaller textures** (off unless ticked) puts the JPG photos of the game's assets into the build as KTX2
pictures (Basis Universal): about a quarter of the size, and they load straight into compressed video memory. They
look a little softer than the JPGs. Normal and height maps (told by their colour and by `normal`, `_nor`, `disp`,
`height` or `bump` in the name) stay as they are, and so does any picture KTX2 would not make smaller. Building takes
about two seconds more for each picture. Pictures in the project can also be `.ktx2` files of their own.

Zip the folder and share it; nothing else has to be installed. Building again
into the same folder replaces the previous build, and RIFT refuses to build into
a folder that has other files in it. Unsaved changes are saved first.

In the game, **Esc** opens a menu (Resume, Restart, Fullscreen, Quit), F11 or
Alt+Enter toggles fullscreen, Ctrl+F6 shows the profiler. Saves made with DataStoreService go to
`%APPDATA%\<game>\DataStores`.

![A built game](images/player.jpg)

## Preferences

Edit > Preferences (Ctrl+,), by category:

| Category | Settings |
|---|---|
| General | Projects folder, reopening the last project, autosave interval, asking before deleting, Discord presence |
| Appearance | Interface size, accent colour, menus in the title bar, tooltips, statistics, which panels are shown, resetting the layout |
| Viewport | Grid, GUI preview, shadows, wireframe, anti-aliasing, V-Sync, frame rate limit, slowing down in the background, camera speed, sensitivity, field of view, inverted mouse |
| Editing | Snapping and its steps, local axes |
| Scripts | Text size, tab width, whitespace, mini map, closing brackets, the external editor (for example VS Code), the live link for other programs on this computer |
| Playing | Clearing the Output, saving before playing, hot reload of scripts, pausing on script errors |
| Output | Game time on each line, how many lines to keep |
| Source Control | Where git is, git for new projects, pushing after each commit |
| Updates | Checking at start-up, preview versions, checking now |

**Reset to defaults** keeps your recent projects and layout. Preferences are
stored in `%APPDATA%\RIFT\settings.json`.

## Effects

**View > Effects** has ready-made effects to put in the scene: fire, smoke, explosions, sparks, lightning, shimmering air and more. Select an effect and the panel shows it running, in a little world of its own, by day or night, with a wall to stop it and a moving ball to push through it. **Put in Scene** adds it to the selected part, and you keep editing it there. Its settings are in Properties: change one and the picture changes with it. The curves and gradients are edited there too. See [Fire, smoke and better particles](SCRIPTING.md) for what each does.

## Command line

`RiftPlayer.exe` can check a project without anyone at the screen, for a batch file or a build server:

```
RiftPlayer --check "C:\My Game"                 syntax errors and missing scripts, nothing runs (exit code 1 if any)
RiftPlayer --check script.lua                    one file
RiftPlayer "C:\My Game" --run-for 30              plays for 30 seconds and quits (exit code 2 if a script had an error)
RiftPlayer "C:\My Game" --run-for 30 --screenshot shot.png
RiftPlayer "C:\My Game" --screenshot-at 2:door.png --screenshot-at 8.5:roof.png
RiftPlayer "C:\My Game" --size 1280x720 --windowed --no-pause-on-blur
RiftPlayer "C:\My Game" --run-for 10 --fixed-timestep 60
RiftPlayer "C:\My Game" --run-for 20 --size 1920x1080 --record trailer.mp4
RiftPlayer "C:\My Game" --size 1920x1080 --camera-path Intro --no-gui --record intro.mp4
```

- `--screenshot-at <seconds>:<file>` takes a picture at that moment; give it as often as you like. The game quits after the last one unless `--run-for` is longer.
- `--size <width>x<height>` (or `--width` and `--height`) sets the window's size, `--windowed` or `--fullscreen` how it opens. Nothing is saved to the player's settings.
- `--no-pause-on-blur` keeps the game going when another window is in front.
- `--hidden` opens no window and plays no sound: the game runs and `--screenshot` still takes its pictures, so a check can run while someone else uses the computer.
- `--debug` lets the editor's Test > Attach Debugger stop the game's scripts at its breakpoints; `--debug-wait` also waits for it, 10 seconds at most, before the scripts start (see SCRIPTING.md, Debugging).
- `--fixed-timestep [rate]` moves the game on by exactly 1/rate of a second every frame (60 if left out), however long the frame took, so the same run gives the same times on any machine. Scripts get up to a second of real time for each frame, so heavy ones finish theirs instead of going on in the next.
- `--camera-path <name>` plays the CameraPath of that name in the Workspace from the start (see SCRIPTING.md, Camera paths), and quits at its end if there is no `--run-for`. With `--record`, that films a flight through the game made in the editor; `--no-gui` leaves the game's GUI out of the picture.
- `--record <file.mp4>` makes a video of the run (10 seconds if there is no `--run-for`): 60 frames a second, or the rate after `--fixed-timestep`, each drawn at full size however long that takes, so it is smooth on a slow PC too. Its sound is the game's, made frame by frame with the pictures (so nothing plays out loud while it records). A name without `.mp4` is a folder, and gets a .png of every frame, for a video editor. The exit code is 1 if the recording failed.

What scripts print goes to the console. From PowerShell, end the line with `| Out-Host` so that it waits for the end.
A game's `print` and `warn` lines also go to its log file, in `%APPDATA%\RIFT Games\<name>\logs`.

## Keyboard shortcuts

Help > Keyboard Shortcuts lists them in the editor, made from the same list of commands
as the menus and Ctrl+P, so the three always agree.

| Keys | Action |
|---|---|
| Ctrl+P | Find a command, panel or object |
| F5 / Shift+F5 / F6 | Play / Stop / Pause |
| Ctrl+F5 | Run in Player |
| Ctrl+F6 | Profiler (in RiftPlayer too) |
| Ctrl+S / Ctrl+Shift+S | Save Scene / Save Scene As |
| Ctrl+N / Ctrl+Shift+N / Ctrl+O | New Scene / New Project / Open Project |
| Ctrl+B | Build Game |
| Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z) | Undo / Redo |
| Ctrl+C / Ctrl+X / Ctrl+V / Ctrl+Shift+V | Copy / Cut / Paste / Paste Into |
| Ctrl+D / Del | Duplicate / Delete |
| Ctrl+G / Ctrl+U | Group / Ungroup |
| Ctrl+A / Esc | Select All / Clear Selection |
| Ctrl+1 / 2 / 3 / 4 / 5 | Select / Move / Scale / Rotate / Transform tool |
| Ctrl+L | Local Axes |
| F2 / F | Rename / Zoom To Selection |
| Ctrl+, | Preferences |
| Ctrl+Shift+F | Find in Scripts |
| Ctrl+F1 | Collapse the Ribbon |
| Ctrl+Space | Suggestions (in a script) |
| Ctrl+F, then Enter / Shift+Enter (or F3 / Shift+F3) | Find, next / previous match (in a script) |
| Ctrl+G | Go to a line (in a script) |

## Files and troubleshooting

- Settings, window layout and logs: `%APPDATA%\RIFT` (`logs\editor.log`; Help > Open Log File). The previous session's log is kept as `editor.previous.log`.
- If the editor crashes, `logs\editor-crash.dmp` is written next to the log.
- A model that cannot be loaded is drawn as a block and the reason is in the Output.
- The editor needs OpenGL 3.3; if it does not start, update the graphics driver.

## Plugins

Put a `.lua` file in the folder **Plugins > Open Plugins Folder** opens, then **Reload Plugins**:

```lua
rift.button("Make a tower", function()
    for level = 1, 10 do
        local part = rift.create("Part")
        rift.set(part, "Position", { x = 0, y = level * 2, z = 0 })
    end
end)
```

`rift.selected()`, `rift.create(class, parent)`, `rift.get(id, property)`, `rift.set(id, property, value)`, `rift.find("Workspace.Model.Part")`, `rift.children(id)` and `rift.print(...)` are there. Enum properties take a name: `rift.set(id, "Material", "DiamondPlate")`. Plugins have no files or programs, and everything they do can be undone. Only install ones you trust.

### Command Bar

The line under the Output panel runs Lua on the place you are editing, with the same `rift` functions as plugins (`print` too), and up to 10 seconds per command. Up and Down bring back what you typed. Each command is one undo step. `rift.terrain` changes terrain: `fillBlock(centre, size, material)`, `fillBall(centre, radius, material)`, `fillCylinder(centre, height, radius, material)`, `fill(low, high, material)`, `replace(low, high, from, to)`, `seaLevel(low, high)` and `clear()`; points are `{ x =, y =, z = }` in studs and materials are names (`"Rock"`, `"Air"`). The Terrain Editor's **Region** tab does the same with a box you type or take from the selection: Fill, Replace, Sea Level and Clear.
