# RIFT scripting reference

RIFT games are scripted in **Luau syntax** (on a Lua 5.4 VM) with an API modelled on Roblox. If you
know Roblox Studio, most of it works the way you expect: `workspace`,
`game:GetService`, `Instance.new`, `part.Touched:Connect`, `task.wait`,
`TweenService`, `CFrame`, `UDim2`, `Enum`. The [differences](#differences-from-roblox)
are listed at the end.

- [Scripts and modules](#scripts-and-modules)
- [Client and server](#client-and-server)
- [Globals](#globals)
- [Instances](#instances)
- [Classes and properties](#classes-and-properties)
- [Events](#events)
- [Players and characters](#players-and-characters)
- [Tools and the Backpack](#tools-and-the-backpack)
- [Chat](#chat)
- [Teams](#teams)
- [Seats and ProximityPrompts](#seats-and-proximityprompts)
- [Physics](#physics)
- [Time and tasks](#time-and-tasks)
- [Input](#input)
- [Camera](#camera)
- [GUI](#gui)
- [Sound](#sound)
- [Services](#services)
- [Data types](#data-types)
- [Enums](#enums)
- [Lua libraries and limits](#lua-libraries-and-limits)
- [Differences from Roblox](#differences-from-roblox)
- [Examples](#examples)

## Scripts and modules

Code lives in `.lua` files in the scene's `scripts/` folder; the Explorer holds
objects that point at them. There are three kinds, like in Roblox:

| | Runs on | Typical place | Used for |
|---|---|---|---|
| **Script** | the server | ScriptService, inside parts | game rules, damage, coins, saving data |
| **LocalScript** | the client (the player's computer) | StarterPlayerScripts, StarterGui, StarterCharacterScripts | input, camera, GUI, effects only this player sees |
| **ModuleScript** | whoever `require`s it | ReplicatedStorage | shared code |

Insert one with Insert > Script / LocalScript / ModuleScript: it goes inside the
selected object, or (nothing selected) into ScriptService, StarterPlayerScripts
or ReplicatedStorage. See [Client and server](#client-and-server) for how the
two sides talk.

```lua
-- Inside a part: script.Parent is the part.
local part = script.Parent

part.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.Health = 0
    end
end)
```

When the game starts, every enabled **Script** in Workspace, ScriptService or
under a player runs; ReplicatedStorage, ServerStorage, StarterGui and
StarterPlayer hold templates and nothing in them runs. **LocalScripts** run in
what belongs to the local player: its PlayerGui, PlayerScripts, Backpack and
character, which get copies of StarterGui, StarterPlayerScripts and
StarterCharacterScripts. A script starts when it enters such a place (a clone
parented to Workspace, for example) and stops when it is destroyed or disabled
(`script.Enabled = false`).

Each Script has its own global variables. To share code, use a **ModuleScript**:

```lua
-- ModuleScript "Util" in ReplicatedStorage
local Util = {}
function Util.round(x, step) return math.floor(x / step + 0.5) * step end
return Util
```

```lua
local Util = require(game:GetService("ReplicatedStorage").Util)
-- or by name:
local Util = require("Util")
```

`require(name)` loads `scripts/Name.lua` of the scene, or else `scripts/Name.lua`
of the project (modules shared by every scene). Dots are folders:
`require("ai.Patrol")` loads `scripts/ai/Patrol.lua`. A module runs once; every
`require` gets the same value. A module must return a value, and it may wait while it loads
(`WaitForChild`, `task.wait`): whoever else requires it meanwhile waits for it too.

A [package](GUIDE.md#packages) installed from the Toolbox is found by its name too, before a file of that name:
`local Signal = require("signal")`.

`print(...)` and `warn(...)` write to the Output panel. Errors show the script
and line (`Workspace.Door.Script:12: attempt to index nil`); clicking the line in
the Output opens the script there.

## Client and server

A RIFT game runs as two worlds, exactly like Roblox:

- The **server** owns the game. It runs the Scripts, simulates physics and
  decides what is true: health, coins, which doors are open.
- The **client** is the player's computer. It gets a copy of everything in
  Workspace, ReplicatedStorage, Lighting, StarterGui, StarterPlayer, Players and
  SoundService, kept up to date as the server changes it (**replication**). It
  runs the LocalScripts and handles input, the camera, the GUI and sounds.

ServerStorage and ScriptService never reach the client, so code and secrets in
them stay on the server. What a LocalScript creates or changes exists only on
that client: the server never sees it. The one exception is the player's own
character, which the client moves and the server follows (that is how walking
works without lag).

While playing in the editor, the **Client / Server** switch in the toolbar (and
at the top of the Explorer) picks which world you look at. The Client view is the
game as the player sees it. The Server view shows the server's world with the
editor camera: select and move things to see the change replicate. The Output
tags every line with **Client** or **Server**.

`game.Players.LocalPlayer` is the player on the client and `nil` on the server;
on the server use `Players.PlayerAdded` or `Players:GetPlayers()`.
`RunService:IsClient()` / `:IsServer()` tell where code runs. Client-only:
`UserInputService` input, `player:GetMouse()`, `RunService.RenderStepped` and
`:BindToRenderStep`, `FireServer` / `InvokeServer`. Server-only:
`DataStoreService`, `player:LoadCharacter()`, `FireClient` / `FireAllClients` /
`InvokeClient`. Calling one from the wrong side is an error that says so.

### Online

A game played online works like a game with several Test players, with the server
on the host's computer and each client on its player's own. There is nothing to
change in a game for this. What to keep in mind:

- Scripts run on the host only. LocalScripts run on each player's computer.
- Each player's computer simulates that player's character and tells the host where it is, as in Roblox. So a script on the server should check what matters (is that player close enough to do this?) rather than trust a client's RemoteEvent.
- `Players.PlayerAdded` also fires when someone joins later, on the server and on every client. `Players.PlayerRemoving` fires when they leave, while the player and its character still exist.
- DataStores are saved on the host's computer.

Hosting and joining are not script functions: see the [user guide](GUIDE.md#playing-online).

### RemoteEvent and RemoteFunction

Put remotes in ReplicatedStorage, where both sides can see them.

```lua
-- Script (server), ScriptService
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local buy = ReplicatedStorage.BuyItem          -- a RemoteEvent
local getPrice = ReplicatedStorage.GetPrice    -- a RemoteFunction

buy.OnServerEvent:Connect(function(player, item)
    -- Never trust the client: check everything it sends.
    if item == "Sword" and player.leaderstats.Coins.Value >= 10 then
        player.leaderstats.Coins.Value = player.leaderstats.Coins.Value - 10
        buy:FireClient(player, "You bought a sword!")
    end
end)

getPrice.OnServerInvoke = function(player, item)
    return item == "Sword" and 10 or nil
end
```

```lua
-- LocalScript (client), StarterPlayerScripts
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local buy = ReplicatedStorage:WaitForChild("BuyItem")

buy.OnClientEvent:Connect(function(message)
    print(message)
end)

print("A sword costs", ReplicatedStorage.GetPrice:InvokeServer("Sword"))
buy:FireServer("Sword")
```

| | Client | Server |
|---|---|---|
| **RemoteEvent** | `:FireServer(...)`, `OnClientEvent` | `:FireClient(player, ...)`, `:FireAllClients(...)`, `OnServerEvent(player, ...)` |
| **RemoteFunction** | `:InvokeServer(...)` (waits for the result), `OnClientInvoke` | `:InvokeClient(player, ...)`, `OnServerInvoke = function(player, ...)` |

The server's handlers get the sending `player` first. Arguments are copied:
numbers, strings, booleans, tables (without functions or metatables),
Instances (`nil` if the other side does not have them), Vector3, Vector2,
CFrame, Color3, UDim, UDim2 and EnumItems. Messages arrive on the next frame.
An error in an `OnServerInvoke` handler is raised in the caller.

**BindableEvent** (`:Fire(...)`, `Event`) and **BindableFunction**
(`:Invoke(...)`, `OnInvoke`) do the same between scripts on the **same** side;
their arguments are passed as they are, not copied.

## Globals

| Name | |
|---|---|
| `game` | The DataModel: `game:GetService("Name")`, `game.Workspace`, `game.Players`, ... and the RIFT extras `game:Message`, `game:Win`, `game:Lose` |
| `workspace` | The Workspace service |
| `script` | The Script (or ModuleScript) that is running |
| `Players`, `RunService`, `UserInputService`, `TweenService` | Shortcuts for the services (RIFT extra) |
| `Instance.new(className [, parent])` | Creates an instance |
| `Vector3`, `Vector2`, `CFrame`, `Color3`, `UDim`, `UDim2`, `Enum`, `RaycastParams`, `TweenInfo` | Data types |
| `task` | `task.wait`, `task.spawn`, `task.defer`, `task.delay`, `task.cancel` |
| `wait(s)`, `spawn(f)`, `delay(s, f)` | Old names of the task functions |
| `time()`, `elapsedTime()` | Seconds since the game started (stops while paused) |
| `tick()` | Seconds since 1970 (wall clock) |
| `typeof(v)` | `"Instance"`, `"Vector3"`, `"CFrame"`, `"EnumItem"`, ... or the Lua type |
| `require(module)` | Loads a ModuleScript |
| `shared` | A table shared by all scripts |
| `print`, `warn` | Output |

`game:GetService` knows `Workspace`, `Players`, `Lighting`, `ReplicatedStorage`,
`ServerStorage` (server only), `ScriptService` / `ServerScriptService`,
`StarterGui`, `StarterPlayer`, `SoundService`, `RunService`, `UserInputService`,
`TweenService`, `Debris`, `CollectionService`, `HttpService` and `DataStoreService`.

`game:Message(text [, seconds])` shows a banner (3 s by default). (`game:Win` and `game:Lose` went in 0.8:
show your own end screen with a ScreenGui.)

## Instances

Everything in the Explorer is an Instance. Members are accessed by name:
properties (`part.Color`), methods (`part:Clone()`), events (`part.Touched`) and,
when nothing else matches, children (`workspace.Map.Door`). Reading or writing a
name that does not exist is an error (`'Colour' is not a valid member of Part
"Workspace.Brick"`), so typos never silently give `nil`.

### Members every instance has

| | |
|---|---|
| `Name` | string |
| `ClassName` | read-only |
| `Parent` | Instance or nil |
| `Archivable` | false: not saved, not cloned |
| `:Clone()` | Copy with all descendants, not parented (nil when Archivable is false) |
| `:Destroy()` | Removes it and its descendants for the rest of the run. `Parent` is locked afterwards |
| `:ClearAllChildren()` | Destroys the children |
| `:GetChildren()`, `:GetDescendants()` | Arrays |
| `:FindFirstChild(name [, recursive])` | Instance or nil |
| `:FindFirstChildOfClass(class)`, `:FindFirstChildWhichIsA(class [, recursive])` | |
| `:FindFirstAncestor(name)`, `:FindFirstAncestorOfClass(class)`, `:FindFirstAncestorWhichIsA(class)` | |
| `:FindFirstDescendant(name)` | |
| `:WaitForChild(name [, timeout])` | Yields until the child exists (nil after the timeout) |
| `:IsA(class)` | Includes the base classes `BasePart`, `GuiObject`, `GuiButton`, `Light`, `ValueBase`, `LuaSourceContainer`, `PVInstance` |
| `:IsDescendantOf(x)`, `:IsAncestorOf(x)` | |
| `:GetFullName()` | `"Workspace.Map.Door"` |
| `:GetAttribute(name)`, `:SetAttribute(name, value)`, `:GetAttributes()` | Custom values (nil, boolean, number, string, Vector3, Vector2, Color3, UDim2) |
| `:GetAttributeChangedSignal(name)`, `:GetPropertyChangedSignal(prop)` | Signals |
| `:AddTag(tag)`, `:RemoveTag(tag)`, `:HasTag(tag)`, `:GetTags()` | Tags (see CollectionService) |

Attributes and tags set in the editor's Properties panel are visible to scripts.

### Creating and destroying

```lua
local crate = Instance.new("Part")
crate.Name = "Crate"
crate.Size = Vector3.new(2, 2, 2)
crate.Position = Vector3.new(0, 20, 0)
crate.Parent = workspace          -- nothing is in the world until it has a Parent

local copy = crate:Clone()        -- deep copy; scripts inside start when it enters the world
copy.Parent = workspace
game:GetService("Debris"):AddItem(copy, 5)   -- destroyed after 5 seconds

crate:Destroy()
```

Parts made with `Instance.new` are **unanchored** (they fall), like Roblox;
parts placed in the editor are anchored. Scripts cannot be created with
`Instance.new` (their code is a file): put a Script in ReplicatedStorage and
`Clone()` it.

A destroyed Instance is gone from the world for good. Scripts that still hold it
can read its last properties (handy for messages: `part.Name`), but setting its
`Parent` is an error.

Everything a game changes, creates or destroys exists only while it runs: Stop
returns the editor's scene exactly as it was.

## Classes and properties

Positions are in **studs**, rotations in **degrees** (`Rotation` / `Orientation`)
or radians (`CFrame` functions, like Roblox). A part's `Position`, `Rotation` and
`CFrame` are in the world, wherever it is in the tree, and it stays where it is
when you change its `Parent`. A Model's `Position` and `Rotation` and an
Attachment's are relative to its parent. A child's `Size` is never scaled by its
parent.

**Part, SpawnLocation, MeshPart** (`BasePart`)

| Property | |
|---|---|
| `Position`, `Rotation` (= `Orientation`), `Size` | Vector3 |
| `CFrame` | World position and rotation |
| `WorldPosition` | read-only Vector3 |
| `Shape` | `Enum.PartType` Block, Ball, Cylinder, Wedge, CornerWedge (Part only). A cylinder's length runs along its X axis, as in Roblox |
| `Color` | Color3 |
| `Material` | `Enum.Material` Plastic, SmoothPlastic, Metal, Neon, Glass, Wood, Concrete, Rubber, ... |
| `Transparency`, `Reflectance` | 0..1 |
| `Texture`, `TextureScale` | Image file drawn on the faces, repeats per stud (0 = stretch) |
| `CastShadow`, `Visible` | |
| `Anchored`, `CanCollide`, `CanTouch` | |
| `CustomPhysicalProperties`, `Density`, `Friction`, `Elasticity` | off: as its Material (see [Materials](#materials)) |
| `Velocity` (= `AssemblyLinearVelocity`), `AngularVelocity` (degrees/s), `AssemblyAngularVelocity` (radians/s) | Runtime |
| `Enabled` | SpawnLocation: can players spawn here |
| `MeshId` | MeshPart: the model file (.obj, .fbx, .gltf, .glb, .vox). The first one gives a part that still has its default size the model's own size |
| `MeshSize` | MeshPart, read-only Vector3: the size the model was made in, in studs |

Methods: `:GetTouchingParts()`, `:ApplyImpulse(v)`, `:ApplyAngularImpulse(v)`,
`:GetMass()`, `:GetPivot()`, `:PivotTo(cframe)`, `:GetBoundingBox()`, `:Fracture(point, options)` (see [Physics](#physics)), `:IsSleeping()` (RIFT: a loose part at rest,
not simulated until something wakes it; an anchored part never is, nor any part on a client, where nothing is simulated). Events:
`Touched(otherPart)`, `TouchEnded(otherPart)`.

**Model**: `Position`, `Rotation`, `CFrame`, `PrimaryPart`; `:GetPivot()`,
`:PivotTo(cf)`, `:SetPrimaryPartCFrame(cf)`, `:MoveTo(position)`,
`:GetBoundingBox()` (CFrame, size), `:GetExtentsSize()`. Moving a model moves
everything inside it.

**Folder**: groups instances; has no position.

**PointLight / SpotLight**: `Enabled`, `Color`, `Brightness`, `Range`, `Shadows`,
`Position`; SpotLight also `Rotation` and `Angle` (degrees; it shines along its
-Z axis). Inside a part, a light moves with it. `Volumetric` (off) shows the light in
the air as well, a glow or a beam, as thick as `Atmosphere.Density` (0.4 without an
Atmosphere). The 8 nearest are drawn. Walls stop the beam (of the nearest: a SpotLight counts
for 1 and a PointLight for 6 of 14), also with `Shadows` off; what the light shines on is still lit through them. They need Lighting's HDR and the player's graphics setting "Light in the air".

**Sound**: see [Sound](#sound).

**Humanoid**: see [Players and characters](#players-and-characters).

**Value objects** (`IntValue`, `NumberValue`, `StringValue`, `BoolValue`,
`Vector3Value`, `Color3Value`): `Value`. Their `Changed` event passes the new value.

**Workspace**: `Gravity` (studs/s², default 196.2, like Roblox), `TimeScale`, `FallenPartsDestroyHeight`
(parts below it are destroyed; default -60), the simulation's settings (see [Physics](#the-worlds-settings)), the wind
(see [Fire, smoke and better particles](#fire-smoke-and-better-particles)), `CurrentCamera`; methods
`:Raycast`, `:GetPartBoundsInBox`, `:GetPartsInPart` (see [Physics](#physics)).

**Lighting**: `ClockTime` (0-24, moves the sun; `:GetSunDirection()` and `:GetMoonDirection()` say where it is), `Brightness`, `SunColor`,
`GlobalShadows`, `SoftShadows` (three cascades out to 600 studs with soft edges), `Ambient`, `SkyColor`, `HorizonColor`, `ExposureCompensation`,
`FogColor`, `FogStart`, `FogEnd`, `EnvironmentDiffuseScale` (light from the sky itself), `EnvironmentSpecularScale` (how much shiny things show the sky), and `Technology` (`Enum.Technology`: `ShadowMap`, the default for new places, gives soft sun shadows; `Future` adds highlights from point and spot lights; `Voxel`, `Compatibility` and `Legacy` draw hard shadows). Since 0.8.1 every place is lit one way, as Roblox lights it. The extras are off unless a game turns them on: `HDR`, `AmbientOcclusion` (with `AmbientOcclusionStrength`, `AmbientOcclusionRadius`), `ScreenSpaceReflections`, `GlobalIllumination`; and bloom only glows from Neon. `GlobalIllumination` (with `Technology` `Future` and `HDR`) lets light bounce once: a red wall in the sun lights the floor beside it red, Neon lights what is near it, and shiny things show what is on screen in finer detail. It knows only what is on screen: light from behind the camera or around a corner is not there, and it fades out 200 to 400 studs away. `PortalLighting` lets light through portals as through an open door: the sun, the sky and the lamps of the place behind one shine out of it. The player can turn them off on their machine too.

**Sky** (in Lighting): `SkyboxBk`, `SkyboxDn`, `SkyboxFt`, `SkyboxLf`, `SkyboxRt`, `SkyboxUp` are six pictures that make the sky (any left empty: the drawn sky shows there); `CelestialBodiesShown` draws the sun and the moon; `SunAngularSize` (21) and `MoonAngularSize` (11) are how big they look in degrees; `StarCount` (3000) is how many stars there are at night. Below the horizon the sky is haze, never black.

**LightingZone** (in a part): whoever is inside the part's box has this light instead of Lighting's, and so has what is seen of the place through a portal. It has Lighting's `ClockTime`, `Brightness`, `SunColor`, `GlobalShadows`, `ShadowSoftness`, `Ambient`, `OutdoorAmbient`, `SkyColor`, `HorizonColor`, `ExposureCompensation`, fog and `Environment` scales, and takes a Sky, Atmosphere, Clouds, Weather and post effects of its own. Of zones inside each other the smallest counts; `Enabled` turns one off. The other switches stay on Lighting.

**Post effects** are objects in Lighting or a LightingZone; scripts change them like anything else, and `Enabled` turns each off:

| Class | Properties |
|---|---|
| `BloomEffect` | `Intensity`, `Size`, `Threshold`: what is brighter than that glows. White in full sun is about 1.5, Neon 3. Needs `Lighting.HDR`. |
| `SunRaysEffect` | `Intensity`, `Spread`: god rays around the sun, past what stands in front of it |
| `ColorCorrectionEffect` | `Brightness`, `Contrast`, `Saturation` (-1 to 1), `TintColor` |
| `BlurEffect` | `Size` |
| `DepthOfFieldEffect` | `FocusDistance`, `InFocusRadius`, `NearIntensity`, `FarIntensity` |

```lua
local blur = Instance.new("BlurEffect")
blur.Size = 16
blur.Parent = game:GetService("Lighting") -- on the client: only this player's view
```

**StarterPlayer**: `WalkSpeed` (16), `JumpPower` (50), `CharacterScale` (1: 5 studs tall; games from before 0.3.1 load with 0.4, the size they were built for), `CharacterColor`, `CameraMode`
(`Enum.CameraMode` ThirdPerson / FirstPerson), `CameraMaxZoomDistance`, `CameraMinZoomDistance` (both at 0.5: first person only). Setting `workspace.CurrentCamera.CFrame` also turns a Custom camera, for recoil and the like.

**SoundService**: `Volume` (master volume).

**Script**, **LocalScript**: `Enabled`. **ModuleScript**: (none).

**RemoteEvent**, **RemoteFunction**, **BindableEvent**, **BindableFunction**:
see [Client and server](#client-and-server).

GUI classes are under [GUI](#gui).

## Events

Events are signals:

```lua
local connection = part.Touched:Connect(function(hit) print(hit.Name) end)
part.Touched:Once(function(hit) print("first touch") end) -- disconnects itself after one call
local hit = part.Touched:Wait()              -- yields until the next time it fires
connection:Disconnect()
print(connection.Connected)
```

Handlers are **deferred**: they run right after the code that caused the event
yields or finishes, never in the middle of it. Each handler runs in its own
thread, so it may call `task.wait`.

| Event | On | Arguments |
|---|---|---|
| `Changed` | every instance | property name (value objects: the new value) |
| `ChildAdded`, `ChildRemoved` | every instance | child |
| `DescendantAdded`, `DescendantRemoving` | every instance | descendant |
| `AncestryChanged` | every instance | instance, new parent |
| `AttributeChanged` | every instance | attribute name |
| `Destroying` | every instance | |
| `Touched`, `TouchEnded` | parts | the other part |
| `Died`, `HealthChanged(health)`, `Jumping`, `Running(speed)` | Humanoid | |
| `CharacterAdded`, `CharacterRemoving` | Player | character |
| `PlayerAdded` | Players | player |
| `Ended`, `Played`, `Stopped`, `Paused`, `Resumed` | Sound | SoundId |
| `Activated`, `MouseButton1Click`, `MouseButton1Down`, `MouseButton1Up`, `MouseButton2Click`, `MouseButton2Down`, `MouseButton2Up` | TextButton, ImageButton | |
| `MouseClick`, `RightMouseClick`, `MouseHoverEnter`, `MouseHoverLeave` | ClickDetector | player |
| `MouseEnter`, `MouseLeave` | GUI elements | |

GUI elements and ScreenGuis also have read-only `AbsolutePosition` and `AbsoluteSize`: where the last layout put them, in pixels. Text elements have `TextBounds` (how big the text came out when last drawn, in pixels) and `TextFits`.

`:GetPropertyChangedSignal("Position")` fires when that one property changes.

## Players and characters

A published game has one player. When testing in the editor you can start
several (the players button next to Play): each gets a character, a client with
its own LocalScripts and GUI, and a slot in `Players:GetPlayers()` on the server.
`game.Players.LocalPlayer` is the client's own player. `Players.PlayerAdded`
fires for every player after every script had the chance to connect, so the
usual pattern works:

```lua
local Players = game:GetService("Players")
Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        print(player.Name .. " spawned")
    end)
end)
```

**Player**: `Name`, `DisplayName`, `UserId` (1), `Character`, and the folders
`PlayerGui` (copies of StarterGui), `Backpack` and `PlayerScripts` (copies of
StarterPlayerScripts, client only); `:LoadCharacter()` (respawn now, server),
`:GetMouse()` (client), `:Kick([message])` (stops the game for that player, the message staying on screen).

**Players**: `LocalPlayer`, `:GetPlayers()`, `:GetPlayerFromCharacter(model)`.

`RemoteEvent:FireClient(player, ...)` reaches only that player's client,
`:FireAllClients(...)` every client, and `OnServerEvent` tells the server which
player fired.

The **character** is a Model named after the player, in Workspace, with a
`Humanoid`, a `HumanoidRootPart` (a 2 by 2 by 1 block at the torso, as in Roblox, whose centre is 3 studs above the feet) and a body. It appears on
an enabled SpawnLocation (a random one if there are several).
`StarterPlayer.CharacterRigType` picks the body, and `Humanoid.RigType` tells which
one a character has (`Enum.HumanoidRigType`):

- **R15** (the default): `Head`, `UpperTorso`, `LowerTorso`, `LeftUpperArm`,
  `LeftLowerArm`, `LeftHand`, `LeftUpperLeg`, `LeftLowerLeg`, `LeftFoot` and the same
  on the right. Each Motor6D is in the part it moves: `Root`, `Waist`, `Neck`,
  `LeftShoulder`, `LeftElbow`, `LeftWrist`, `LeftHip`, `LeftKnee`, `LeftAnkle` ...
- **R6**: `Head`, `Torso`, `Left Arm`, `Right Arm`, `Left Leg`, `Right Leg`. The
  Motor6Ds (`RootJoint`, `Neck`, `Left Shoulder`, `Left Hip` ...) are in the Torso.

Scenes saved before RIFT 0.4 keep R6. Animations are by the name of the part they
move, so a clip made for one body does not move the other: each has its own default
set (`data/animations` and `data/animations/r15`). The face is a Decal named `face`
in the Head. Put your own Model named **StarterCharacter** (with a Humanoid and a
HumanoidRootPart) in StarterPlayer to replace the body. Scripts and LocalScripts in
StarterPlayer.StarterCharacterScripts are copied into every new character.

Touch handlers usually find the character from the part that touched:

```lua
part.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChildOfClass("Humanoid")
    local player = game.Players:GetPlayerFromCharacter(hit.Parent)
end)
```

**Humanoid**: `Health`, `MaxHealth`, `WalkSpeed`, `JumpPower`, `MoveDirection`
(read-only), `FloorMaterial` (read-only: the `Enum.Material` under its feet, a part's or the terrain's; `Air`
while jumping, falling, swimming or climbing), `Jump` (set to true to jump), `RootPart`; `:TakeDamage(amount)`,
`:MoveTo(position)` (walks there). When `Health` reaches 0 the character falls
apart, `Died` fires and the player respawns 3 seconds later.

**How a character moves and gets hurt.** These are on the Humanoid and on StarterPlayer: StarterPlayer's go
to each player's Humanoid when its character spawns (like `WalkSpeed`); the Humanoid's apply at once while it
plays. On StarterPlayer the two jump settings have Roblox's names `CharacterJumpHeight` and
`CharacterUseJumpPower`. Their defaults are what characters always did.

| Property | Default | |
|---|---|---|
| `UseJumpPower` | true | true: a jump leaves the ground at `JumpPower`, so it goes higher in lower gravity. false: it always reaches `JumpHeight` |
| `JumpHeight` | 7.2 | studs, with `UseJumpPower` false (the speed is worked out from `Workspace.Gravity`) |
| `AirControl` | 1 | how much it steers in the air: 0 not at all, 2 twice as quickly |
| `CoyoteTime` | 0 | seconds after running off an edge that a jump still works |
| `StepHeight` | 0 | studs it walks up without jumping; 0: a third of its height (1.65 for a 5 stud character) |
| `ClimbSpeed`, `SwimSpeed` | 0, 0 | studs/s; 0: 0.75 and 0.85 of its walking speed |
| `RagdollOnDeath` | false | a body that dies falls limp on limited ball-socket joints, in one piece, instead of falling apart |
| `TurnSpeed` | 12 | how quickly it turns to face where it walks, a second; 0: never |
| `PushStrength` | 4000 | how hard it pushes loose parts, in newtons |

Parts with `Climbable` on are climbed like a TrussPart: rock walls, ladders, vines.

**Ready-made character scripts.** Sprinting, ledge grabs, fall damage and health coming back are scripts, as in
Roblox, not settings. Insert > Gameplay has four, each put in StarterPlayer > StarterCharacterScripts so every
character gets a copy. Each starts with a comment saying what it does and its settings, which are constants at the
top (or attributes of the same name on the script):

| Script | Kind | Does | Settings |
|---|---|---|---|
| Sprint | LocalScript | holding Left Shift (or the left stick) sets `WalkSpeed` to the sprint speed | `SprintSpeed` (24) |
| LedgeGrab | LocalScript | jumping at a ledge just out of reach hangs from it (`workspace:Raycast`, `GetPartBoundsInBox`, `PlatformStand`, the climb animation); jump or forward pulls up, back lets go | reach, hang depth, pull time, at the top |
| FallDamage | Script | landing faster than the safe speed costs health per stud/s over it; water, ladders and seats break a fall | `SafeSpeed` (100), `DamagePerSpeed` (1) |
| Health | Script | like Roblox's default Health script: health comes back a bit at a time up to `MaxHealth` | `RegenRate` (1/100 of MaxHealth a second), `RegenStep` (1 s), `RegenDelay` (0 s) |

Scenes saved before 0.8 that used the old `LedgeGrabEnabled`, `FallDamage*`, `HealthRegen*` or `SprintEnabled`
StarterPlayer settings get the matching script when they load, with those settings as its attributes.

**Ragdolls.** With `RagdollOnDeath` on, a dying character's Motor6Ds become `BallSocketConstraint`s named
`RagdollJoint` (with `LimitsEnabled` and `TwistLimitsEnabled`, set per joint), so it falls limp; it is seen
the same way by everyone online, like any body that dies. Alive, `humanoid:ChangeState(Enum.HumanoidStateType.Physics)`
(or `Ragdoll`) does the same without killing it, and `ChangeState(Enum.HumanoidStateType.GettingUp)` stands it
up where it lies. That works for characters moved by this machine: in an online game, call it from a server
Script for the host's players; other players see a ragdoll only when it dies. `RequiresNeck` (on, as in Roblox)
kills a character whose `Neck` Motor6D is destroyed, and `BreakJointsOnDeath` off keeps a dead body's joints.

```lua
-- Knocked down for two seconds by an anomaly.
humanoid:ChangeState(Enum.HumanoidStateType.Physics)
task.wait(2)
humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
```

`PathfindingService:CreatePath()` follows StarterPlayer and the gravity: how high its paths jump, what they
step up, and (with fall damage on) how far they drop before it would hurt. `AgentJumpHeight` still overrides
the jump.

Moving the character: set `character.HumanoidRootPart.CFrame` (teleports the
whole character, turned the way the CFrame faces) or `AssemblyLinearVelocity`
(a push or a launch pad). A push faster than walking carries the character
through the air and fades; the player can still steer. A `LinearVelocity` or `BodyVelocity` in the
character holds it to its speed while it is there (a dash, flying), and a `VectorForce` or `BodyForce`
pushes it (a jetpack: `root.AssemblyMass` is the whole character's). `AlignPosition` and `BodyPosition`
do not move a character yet.

```lua
-- A launch pad: throws whoever steps on it towards another island.
local pad = script.Parent
pad.Touched:Connect(function(hit)
    local root = hit.Parent:FindFirstChild("HumanoidRootPart")
    if root then root.AssemblyLinearVelocity = Vector3.new(20, 24, -12) end
end)
```

**Leaderboard**: a Folder named `leaderstats` inside the Player, with IntValue /
NumberValue / StringValue / BoolValue children, is shown in the top right corner.

## Tools and the Backpack

A **Tool** is something a character can hold: a sword, a flashlight, a
building tool. Tools in **StarterPack** are copied into every player's
`Backpack` when the character spawns; the backpack bar at the bottom of the
screen shows them, and the number keys (or a click) equip them. The bar has ten
numbered slots; tools that don't fit wait in the **inventory**, which the
<kbd>`</kbd> key (the key left of 1) or the backpack button opens, like Roblox's:
every tool in a grid with a search box. Drag a tool onto a slot to put it on the
bar, or from the bar into the inventory to take it off. A tool needs a
part named **Handle** (unless `RequiresHandle` is false): the character's right
hand holds it, placed by `GripPos` and `GripRotation`.

```lua
-- A Script inside the Tool (Insert > Gameplay > Sword has a full example)
local tool = script.Parent
tool.Activated:Connect(function()        -- clicked while equipped
    local character = tool.Parent
    print(character.Name .. " swings")
end)
tool.Equipped:Connect(function() print("out") end)
tool.Unequipped:Connect(function() print("away") end)
```

**Tool**: `Enabled`, `RequiresHandle`, `CanBeDropped` (Backspace drops it),
`ManualActivationOnly` (clicks do not activate; call `:Activate()`), `ToolTip`,
`TextureId` (the icon in the backpack bar), `GripPos`, `GripRotation`;
events `Equipped`, `Unequipped`, `Activated`, `Deactivated`. An equipped tool is
a child of the character; an unequipped one lives in the player's Backpack.
`Humanoid:EquipTool(tool)` and `Humanoid:UnequipTools()` do the same from code. An NPC holds a tool too: `EquipTool` on its Humanoid (or a Tool put in its Model) is in its right hand.
A dropped tool lies in Workspace until a character touches it.

**Built-in GUI**: `StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Backpack, false)`
hides the backpack bar and inventory (`PlayerList` the leaderboard and the Esc
menu's Players page, `Chat` the chat window, `All` everything);
`:GetCoreGuiEnabled(type)` reads it. Call it from a LocalScript.

**The Esc menu** has Resume, Settings, Players (online), Play online, the game's
own buttons, Reset Character, Restart and Quit. Its look and which of them show are
the **MainMenu** service's properties (select it to see a preview). From a LocalScript:

| | |
|---|---|
| `StarterGui:SetCore("ResetButtonCallback", false)` | no Reset Character (as in Roblox) |
| `StarterGui:SetCore("ResetButtonCallback", bindableEvent)` | Reset Character fires the BindableEvent instead of killing the character |
| `MainMenu:AddButton(name, text, callback)` | RIFT: a button of the game's own (up to 8); pressing it closes the menu and calls `callback()`. The same name again changes its text |
| `MainMenu:RemoveButton(name)` | RIFT: takes it away |
| `MainMenu:OpenMenu()`, `:CloseMenu()`, `:QuitGame()`, `:RestartGame()` | RIFT: what the menu's buttons do |
| `MainMenu.CustomMenu` | a ScreenGui in StarterGui that Esc shows instead of the whole menu |

Other `SetCore` names are taken and do nothing; `GetCore("ResetButtonCallback")` reads it back.
In a game joined over the network there is no Reset Character (the host's server owns the character).

```lua
-- A LocalScript: a Shop button in the Esc menu that opens the game's own shop screen
local menu = game:GetService("MainMenu")
local shop = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui"):WaitForChild("ShopGui")
menu:AddButton("Shop", "Shop", function() shop.Enabled = true end)
```

## Chat

Players chat like in Roblox: <kbd>/</kbd> (or a click on the box, top left)
opens the chat box, Enter says it, Esc closes the box. Every player sees the
line in the chat window, and a speech bubble rises over the speaker's head.

```lua
-- Script: chat commands
game.Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(message)
        if message == "!reset" and player.Character then
            player.Character.Humanoid.Health = 0
        end
    end)
end)
```

```lua
-- LocalScript: every chat line, and lines of your own
local TextChatService = game:GetService("TextChatService")
TextChatService.MessageReceived:Connect(function(message)
    local who = message.TextSource and message.TextSource.Name or "(system)"
    print(who, "said", message.Text)
end)
TextChatService.TextChannels.RBXGeneral:DisplaySystemMessage("Welcome to my game!")
```

- **Player.Chatted** (server) passes the message.
- **TextChatService** (`game:GetService("TextChatService")`): `MessageReceived`
  (each client, every line; a message has `Text`, `PrefixText` and `TextSource`
  with `Name` and `UserId`, or no `TextSource` for system lines), `SendingMessage`
  (the speaker's client), `TextChannels.RBXGeneral` with `:SendAsync(text)` (say
  it as the local player) and `:DisplaySystemMessage(text)` (a line with no
  speaker: on a client for that player, on the server for everyone, a RIFT
  extra), `:DisplayBubble(partOrCharacter, text)`,
  `ChatWindowConfiguration.Enabled` and `BubbleChatConfiguration.Enabled`
  (LocalScript).
- The older **Chat** service: `Chat:Chat(partOrCharacter, text)` shows a bubble.

## Teams

Put **Team** objects in the **Teams** service (Insert > Objects > Team). Players
entering the game join the smallest team with `AutoAssignable` on; the leaderboard
groups players by team and the chat shows names in team colours. A **SpawnLocation**
with `Neutral` off is only for the team with its `TeamColor`; with
`AllowTeamChangeOnTouch` stepping on it joins that team.

```lua
local Teams = game:GetService("Teams")
Teams.Red.PlayerAdded:Connect(function(player) print(player.Name, "joined Red") end)
player.Team = Teams.Blue           -- on the server, so everyone sees it
print(#Teams.Blue:GetPlayers())
```

- **Team**: `TeamColor` (BrickColor), `AutoAssignable`, `:GetPlayers()`, events `PlayerAdded`, `PlayerRemoved`.
- **Teams**: `:GetTeams()`.
- **Player**: `Team`, `TeamColor`, `Neutral`.
- **SpawnLocation**: `TeamColor`, `Neutral`, `AllowTeamChangeOnTouch`.

## Seats and ProximityPrompts

A **Seat** is a part characters sit on when they touch it; Space (a jump) gets
them up. `Seat.Disabled` keeps everyone off, `Seat.Occupant` is the Humanoid on
it, and `Seat:Sit(humanoid)` (server) sits one down. The Humanoid has `Sit`
(set it false to stand up), `SeatPart` and the `Seated(active, seat)` event; its
state is `Enum.HumanoidStateType.Seated` and the Animate script plays a sitting
pose.

A **ProximityPrompt** inside a part (or an Attachment or Model) shows "E Interact"
when a character is within `MaxActivationDistance` (and can see it, with
`RequiresLineOfSight`). Pressing the key, or clicking the prompt, fires
`Triggered(player)` on the server and on that player's client.

```lua
-- Script inside a door part
local prompt = Instance.new("ProximityPrompt")
prompt.ActionText = "Open"
prompt.ObjectText = "Door"
prompt.HoldDuration = 0.5           -- hold E for half a second
prompt.Parent = script.Parent
prompt.Triggered:Connect(function(player)
    script.Parent.Transparency = 0.8
    script.Parent.CanCollide = false
end)
```

**ProximityPrompt**: `ActionText`, `ObjectText`, `KeyboardKeyCode` (Enum.KeyCode,
default E), `HoldDuration`, `MaxActivationDistance`, `RequiresLineOfSight`,
`ClickablePrompt`, `Enabled`; events `Triggered`, `TriggerEnded`,
`PromptButtonHoldBegan`, `PromptButtonHoldEnded` (with the player), and on the
client `PromptShown`, `PromptHidden`.

**ProximityPromptService** fires the same events for every prompt, with the prompt first:
`PromptTriggered(prompt, player)`, `PromptTriggerEnded`, `PromptButtonHoldBegan`, `PromptButtonHoldEnded`,
and on the client `PromptShown(prompt)`, `PromptHidden(prompt)`. One script can then handle every door or
zipline in the place, by tag or by where the prompt is.

## Terrain

`workspace.Terrain` is smooth voxel terrain, like Roblox's: a grid of 2-stud
voxels, each with a material and how full it is. Make it with the **Terrain
Editor** (View > Terrain Editor) or from scripts:

```lua
local terrain = workspace.Terrain
terrain:FillBlock(CFrame.new(0, -4, 0), Vector3.new(200, 8, 200), Enum.Material.Grass)
terrain:FillBall(Vector3.new(20, 6, 0), 10, Enum.Material.Rock)
terrain:FillCylinder(CFrame.new(-30, 0, 0), 4, 12, Enum.Material.Water) -- height, radius
terrain:FillBall(Vector3.new(0, 0, 0), 6, Enum.Material.Air)             -- Air carves
terrain:SetMaterialColor(Enum.Material.Grass, Color3.fromRGB(110, 160, 70))
terrain:Clear()
```

One edit reaches at most 16,777,216 voxels (such as 1024 x 256 x 512 studs): a bigger one, or one far out past a
million voxels from the middle, is an error and changes nothing. Fill a big world in pieces.

Its water: `WaterColor`, `WaterTransparency`, `WaterFlow`, `WaterWaveSize` (how high the waves are, in
studs, 0.12; 0 is still water) and `WaterWaveSpeed` (10; 0 stops them). From a `WaterWaveSize` of 0.25 up to
20, realistic water is a sea: its surface goes up and down, with foam on high crests. That is the open sea's
waves: they grow with the open water around them and need depth under them, so a pond, a lake or a river in the
same world is calmer. That is only how it looks: swimming and floating still go by the level it would have
without waves.

Loose parts float in it when their `Density` is below 1 (Plastic, Wood and Ice do, Brick and Metal sink): half under water at
0.5, a quarter at 0.25. A load presses them deeper, water slows them down, and `WaterFlow` takes them along.
`EnableFluidForces` off: the water does nothing to that part. Parts welded together float as one, by the
`EnableFluidForces` of the part the others are in.

Terrain materials: Grass, LeafyGrass, Ground, Mud, Sand, Sandstone, Rock,
Slate, Basalt, Limestone, CrackedLava, Salt, Snow, Glacier, Ice, Asphalt,
Pavement, Concrete, Brick, Cobblestone, WoodPlanks and Water (others raise an
error). Characters stand on terrain and swim in terrain water: they float at
the surface, swim where the camera looks, and Space leaves the water. `workspace:Raycast` hits terrain: `result.Instance` is the Terrain and
`result.Material` the voxel's material. The Terrain's `WaterColor` and
`WaterTransparency` properties colour the water. Changes made by the server
reach every client.

Voxel by voxel, as in Roblox (a cell of `resolution` studs covers whole 2-stud voxels):

```lua
local region = Region3.new(Vector3.new(0, 0, 0), Vector3.new(16, 8, 16))
terrain:FillRegion(region, 4, Enum.Material.Sand)
local materials, occupancies = terrain:ReadVoxels(region, 4) -- [x][y][z], and .Size the counts
materials[1][1][1] = Enum.Material.Rock
terrain:WriteVoxels(region, 4, materials, occupancies)
terrain:ReplaceMaterial(region, 4, Enum.Material.Sand, Enum.Material.Snow)
print(terrain:WorldToCell(Vector3.new(5, 1, -1)), terrain:CellCenterToWorld(2, 0, -1))
```

## VoxelGrid

A `VoxelGrid` is a part made of small coloured cubes that scripts can add and take away, for
destructible walls, building games and voxel art. Insert one (Insert > Parts > VoxelGrid; it starts as a
floor) or make it with `Instance.new("VoxelGrid")`. Its position is the middle of the box.

- `GridSize` (Vector3): how many voxels along each side, 1 to 1024. Shrinking it drops what is outside.
- `VoxelSize`: one voxel's size in studs (1). `Size` is read-only: `GridSize * VoxelSize`.
- It has every part's colour, material, physics and collision properties. Each voxel has its own colour;
  up to 255 colours per grid (after that, the nearest one is used).

Voxels are numbered from 0 to `GridSize - 1` along each axis, from the box's lowest corner.

```lua
local wall = Instance.new("VoxelGrid")
wall.Anchored = true
wall.GridSize = Vector3.new(32, 16, 4)
wall.VoxelSize = 0.5
wall.Position = Vector3.new(0, 4, 0)
wall:Fill(Vector3.new(0, 0, 0), Vector3.new(31, 15, 3), Color3.fromRGB(180, 90, 60)) -- corners, both included
wall:SetVoxel(5, 5, 0, nil)                         -- a Color3, or nil to empty it
print(wall:GetVoxel(6, 5, 0), wall:GetVoxelCount())  -- its Color3 (nil if empty), how many are full
wall.Parent = workspace

-- An explosion: empty every voxel within 2 studs, then let go of what no longer holds on.
local removed = wall:Carve(Vector3.new(0, 4, 0), 2)
for _, piece in wall:SplitLoose() do
    piece:ApplyImpulse(Vector3.new(0, 20, 0) * piece:GetMass())
    game:GetService("Debris"):AddItem(piece, 10)
end
print(wall:WorldToVoxel(Vector3.new(0, 4, 0)), wall:VoxelToWorld(Vector3.new(0, 0, 0)))
```

`grid:LoadVox("assets/house.vox")` puts a MagicaVoxel model in the grid instead of what was there, with
its colours, and makes `GridSize` its size (`#2` after the name takes one model of the file); it returns how
many voxels it has. `Fill` returns how many voxels changed, and `Carve` how many it emptied. `SplitLoose` keeps the largest piece
that holds together (voxels touching by a face) and makes each other piece a VoxelGrid of its own, just big
enough, unanchored, where it was, with this grid's properties and speed; it returns them. `Clear()` empties the
grid. The grid is drawn and collides chunk by chunk (32 voxels a side): only the chunks that change are built
again. Changes made by the server reach every client, and the voxels are saved with the scene.

## Animations

Animations work like Roblox's. A model is animated through its **Animator**
(inside its Humanoid, or inside an AnimationController for models without
one), which turns the model's **Motor6D** joints:

```lua
local animation = Instance.new("Animation")
animation.AnimationId = "assets/animations/Wave.anim"   -- made with the Animation Editor
local track = character.Humanoid.Animator:LoadAnimation(animation)
track:Play()                -- fade in over 0.1 s; Play(fadeTime, weight, speed)
track:GetMarkerReachedSignal("Hit"):Connect(function(value) print("hit", value) end)
track.Stopped:Wait()
```

- **AnimationId**: a `.anim` file saved by the Animation Editor (`assets/animations/Name.anim`), one of the engine's (`engine:animations/walk.anim`, `run`, `idle`, `jump`, `fall`, `swim`, `toolnone`), or a KeyframeSequence in the game: `game:GetService("KeyframeSequenceProvider"):RegisterKeyframeSequence(kfs)` returns an id for it.
- **AnimationTrack**: `:Play([fadeTime, weight, speed])`, `:Stop([fadeTime])`, `:AdjustSpeed(speed)`, `:AdjustWeight(weight [, fadeTime])`, `:GetTimeOfKeyframe(name)`, `:GetMarkerReachedSignal(name)`; `Animation`, `IsPlaying`, `Length`, `Looped`, `Priority`, `Speed`, `TimePosition`, `WeightCurrent`, `WeightTarget`; events `Stopped`, `Ended` (after the fade out), `DidLoop`, `KeyframeReached(name)`.
- **Animations in a model file**: `AnimationId` can also be a `.glb` or `.gltf` file, for the first animation in it, or `assets/robot.glb#Walk` (its name) or `#2` (its number, from 0). It bends every MeshPart of the model that uses a file with the same skeleton (skins, or plain moving nodes, matched by name), and turns the Motor6Ds whose `Part1` is named after a node. No Motor6D is needed: a Model with an AnimationController and one MeshPart plays. Such a track has priority Action and does not loop until you set `Looped`. Morph targets are not played, and the part still collides in its rest pose.
- **Bones**: a `.anim` made in the Animation Editor on a model with bones bends its MeshParts the same way (a pose is named after the bone). A KeyframeSequence made from such an animation moves Motor6Ds only, and drops Bezier curves.
- **Animator**: `:LoadAnimation(animation)`, `:GetPlayingAnimationTracks()`, event `AnimationPlayed(track)`. `Humanoid:LoadAnimation` works too.
- **Priority** (`Enum.AnimationPriority`): `Core` < `Idle` < `Movement` < `Action` < `Action2..4`. On each joint the highest priority playing wins; tracks of the same priority mix by weight. The default walk and run are Core, so anything you play goes over them.
- **Motor6D**: `Part0`, `Part1`, `C0`, `C1`, `Transform` (what animations set); `Part1 = Part0 * C0 * Transform * C1:Inverse()`. Animations name their poses after the Part1 (`"Right Arm"`).
- **IKControl** (in the Humanoid or Model): `ChainRoot` (the first part that turns), `EndEffector` (the part, or an attachment in it, that should get there), `Target` (a part or attachment), `Weight`, `Enabled`. The joints in between turn so that the end reaches the target, on top of the animations: a hand on a weapon, a foot on a step. Motor6D's `Transform` is left as the animations made it, so switching it off puts the pose back. There are no joint limits yet: a chain can bend any way to get there.
- **KeyframeSequence** > **Keyframe** (`Time`) > **Pose** (named after a part; `CFrame`, `Weight`, `EasingStyle`, `EasingDirection`) and **KeyframeMarker** (`Name`, `Value`): an animation as objects.

Every character gets a LocalScript named **Animate** that plays idle, walk,
run, jump, fall, swim and the tool-holding pose. Put your own LocalScript named
Animate in StarterPlayer > StarterCharacterScripts to replace it (its source is
in the RIFT folder, `data/scripts/Animate.lua`). **Humanoid** also has
`:GetState()` and the events `StateChanged(old, new)` (`Enum.HumanoidStateType`:
Running, Jumping, Freefall, Climbing, Swimming, Seated, PlatformStanding, Physics, Dead), `FreeFalling(active)` and
`Swimming(speed)`.

**Taking over the movement.** As in Roblox:

- `humanoid.PlatformStand = true` makes the character let go: it stops walking, jumping and turning by itself
  (state `PlatformStanding`), and only physics and scripts move it. Gravity still pulls it down.
- `humanoid:SetStateEnabled(state, false)` keeps it out of a state, and `:GetStateEnabled(state)` says whether it
  may enter it. `Jumping` off: it cannot jump. `Climbing` off: trusses and ladders are not climbed. `Swimming` off:
  water does not hold it up. `Running` off: it does not walk. `Freefall` off: it falls without that state.
  `Dead` off: health 0 does not kill it (turn it back on and it dies). `ChangeState` to a state that is off does
  nothing.

Both work from the player's own LocalScript on its character (the usual place) and from server Scripts.

```lua
-- No double jumps while a dash is going on.
humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)
task.wait(0.4)
humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
```

## Effects

An **Attachment** is a point on a part (`Position` and `Orientation` in the
part's own space; `WorldPosition`, `WorldOrientation`, `WorldCFrame`, `Axis`, `SecondaryAxis`,
`WorldAxis` and `WorldSecondaryAxis` can be read and set too). Effects use them:

- **ParticleEmitter**: in a part, particles come out of the face named by `EmissionDirection` (anywhere on it); in an Attachment, out of its point. `Rate` per second, `Lifetime` and `Speed` (NumberRange), `SpreadAngle`, `Acceleration`, `Drag`, `Rotation` / `RotSpeed`, and over each particle's life `Color` (ColorSequence), `Size` and `Transparency` (NumberSequence). `LightEmission` 1 makes them add light (fire, magic), `LockedToPart` moves them with the part, `Texture` is an image (without one: a soft round dot). `:Emit(n)` sends out n at once (also with `Enabled` off), `:Clear()` removes them all.
- **Beam**: a band from `Attachment0` to `Attachment1`, bent along each attachment's X axis by `CurveSize0` / `CurveSize1`, `Width0` / `Width1`, `Segments`, `FaceCamera`, and along its length `Color` and `Transparency`. A `Texture` repeats with `TextureMode` / `TextureLength` and scrolls with `TextureSpeed`.
- **Trail**: a ribbon left behind as its two attachments move (put them at the top and bottom of a sword's blade). `Lifetime`, `MinLength`, `MaxLength`, `WidthScale`, and `Color` / `Transparency` from the newest end (0) to the oldest (1).

```lua
local emitter = Instance.new("ParticleEmitter")
emitter.Color = ColorSequence.new(Color3.fromRGB(255, 200, 80), Color3.fromRGB(255, 60, 20))
emitter.Size = NumberSequence.new(1, 0)
emitter.Lifetime = NumberRange.new(0.5, 1)
emitter.Speed = NumberRange.new(8)
emitter.SpreadAngle = Vector2.new(180, 180)
emitter.LightEmission = 1
emitter.Enabled = false
emitter.Parent = part
emitter:Emit(40)   -- a burst
```

Effects are only drawn, never simulated by physics: every client draws its own
particles, and `:Emit` on the server reaches all of them.

## Physics

Anchored parts never move by themselves (scripts can still move them).
Unanchored parts fall, collide and
bounce; unanchored parts inside an unanchored part or model are welded to it and
move as one body. `CanCollide = false` makes a part pass-through (Touched still
fires unless `CanTouch` is false).

```lua
part:ApplyImpulse(Vector3.new(0, 500, 0))   -- mass x velocity change
print(part:GetMass())
part.AssemblyLinearVelocity = Vector3.new(0, 30, 0) -- and of everything welded to it
```

**Joining and cutting parts**: `part:UnionAsync(parts, fidelity)` makes one solid of the part and the others,
`part:SubtractAsync(parts, fidelity)` cuts the others out of it, and `part:IntersectAsync(parts, fidelity)` keeps only
what is in all of them. Each gives a new MeshPart with the part's looks and physical properties and leaves the parts
as they are; put it in the world and destroy what it replaces:

```lua
local drill = workspace.Drill
local ok, wall = pcall(function() return workspace.Wall:SubtractAsync({ drill }) end) -- an error when nothing would be left
if ok then
    wall.Name = "Wall"
    wall.Parent = workspace
    workspace.Wall:Destroy()
end
```

`fidelity` is an `Enum.CollisionFidelity` (`Default` without it: the exact shape while Anchored, convex pieces while it
moves). The result has one colour and material, `part`'s. It is made at once, so scripts wait for it: a few blocks
take no time to notice, but joining balls and detailed models does. A result can be cut again; each cut adds triangles,
so cut the first part with everything in one call when you can. Imported models work if they are closed.
`GeometryService:UnionAsync(part, parts, options)` and the others give the same in a table.

**Breaking parts** (RIFT): `part:Fracture(point, options)` puts pieces in the part's place and destroys it, with
everything in it. The pieces fit together exactly, are smaller near `point` (a world position), and keep the part's
name, colour, material, other looks, physical properties and speed. What breaks, how much it takes and what happens
to the pieces is up to your script:

```lua
part.Touched:Connect(function(hit)
    if hit.AssemblyLinearVelocity.Magnitude < 60 then return end
    for _, piece in ipairs(part:Fracture(hit.Position, { Pieces = 12, Impulse = 2000, Anchored = false })) do
        game:GetService("Debris"):AddItem(piece, 10)
    end
end)
```

| Option | Default | |
|---|---|---|
| `Pieces` | 8 | 2 to 128. A shape with corners cut off may give a few less |
| `Seed` | random | the same seed, point and part give the same pieces |
| `Impulse` | 0 | pushes the pieces away from the point, shared evenly between them (as `ApplyImpulse`) |
| `Anchored` | the part's | `false`: the pieces of an anchored wall fall |

It works on every part shape and on MeshParts whose model is closed and convex (at most 256 corners); others raise an
error. A piece is a MeshPart and can be broken again. Pieces go in the nearest parent that is not a part. From a Script
every player gets them; each is drawn on its own, so clear away what nobody needs any more.

**Touched** fires when another part starts touching this one (resting contact
counts; parts welded into the same body do not touch each other), **TouchEnded**
when they separate. `part:GetTouchingParts()` lists what touches it now.

**Collision groups** let some parts pass through others. A part is in the group its
`CollisionGroup` names (`"Default"` until you change it), and `PhysicsService` makes the
groups and says which of them collide:

```lua
local PhysicsService = game:GetService("PhysicsService")
PhysicsService:RegisterCollisionGroup("Team door")
PhysicsService:RegisterCollisionGroup("Team")
PhysicsService:CollisionGroupSetCollidable("Team door", "Team", false)

game.Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        character:WaitForChild("HumanoidRootPart").CollisionGroup = "Team" -- walks through the team's doors
    end)
end)
```

A character is in its `HumanoidRootPart`'s group. There can be 32 groups. They are saved with
the place, so they can also be made in the editor (**World Settings > Collision Groups**).
`Touched` still fires between parts that pass through each other, unless
`workspace.TouchesUseCollisionGroups` is on. Characters never bump into each other, whatever their groups.

**Raycasts**:

```lua
local params = RaycastParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = { character }
local result = workspace:Raycast(origin, direction * 100, params)
if result then
    print(result.Instance, result.Position, result.Normal, result.Distance, result.Material)
end
```

`RaycastParams`: `FilterDescendantsInstances`, `FilterType` (Exclude / Include),
`RespectCanCollide`, `CollisionGroup` (parts whose group passes through this one are
not hit), `:AddToFilter(instances)`.

A ray hits a character's parts one by one (`Head`, `RightHand`, an accessory), whatever their `CanCollide`, as they
stand at that moment; leave one out with its `CanQuery`. With `RespectCanCollide` it hits what the character collides
with instead, one capsule that counts as its `HumanoidRootPart`.

`workspace:GetPartBoundsInBox(cframe, size)` and `workspace:GetPartsInPart(part)`
return the parts in a box.

Shape casts move a shape along a direction and return what it hits first, like `:Raycast`
(`Distance` is how far the shape got): `workspace:Spherecast(position, radius, direction, params)`,
`workspace:Blockcast(cframe, size, direction, params)`, `workspace:Shapecast(part, direction, params)`.

### The world's settings

These are Workspace properties. Their defaults are what RIFT always did, they apply at once while the game
runs (and reach every player who joined), and they are saved with the scene.

| Property | Default | |
|---|---|---|
| `Gravity` | 196.2 | studs/s². Never below 0 (turn it round with `GravityDirection`); setting it lower gives 0. Changing it wakes parts at rest, so in 0 they float. |
| `GravityDirection` | (0, -1, 0) | RIFT: which way gravity pulls. Characters stand against it, on a ceiling or a wall, and walk, jump and turn their camera as on the ground. |
| `TimeScale` | 1 | 0.1 to 4: how fast the game's clock runs (physics, scripts, animations). `ScreenEffects:SlowMotion` multiplies it. |
| `PhysicsStepRate` | 60 | physics steps a second, 30 to 240 (120 or 240 for fast or stacked things) |
| `MaxSubsteps` | 8 | the most steps in one frame, 1 to 16; a slower frame takes longer steps |
| `SolverVelocityIterations`, `SolverPositionIterations` | 10, 2 | how hard each step works on contacts and joints |
| `AllowSleep` | true | parts at rest stop being simulated until something touches them |
| `SleepThreshold`, `SleepDelay` | 0.03, 0.5 | RIFT: a part is at rest when nothing of it moves faster than this (studs/s), and sleeps after this many seconds of it |
| `DetailDistance` | 1 | how far meshes and small parts keep their detail, times the usual |
| `RenderDistance` | 0 | RIFT: parts farther from the camera than this (studs) are not drawn. 0: no limit. Without it too, a solid part wholly behind walls, hills or other parts is left out, and meshes far away are drawn with fewer triangles. |
| `LinearDamping`, `AngularDamping` | 0.05, 0.1 | how fast loose parts lose speed and spin by themselves, a second |
| `MaxLinearSpeed`, `MaxAngularSpeed` | 500, 2700 | studs/s and degrees/s that loose parts never go past |
| `TerrainFriction`, `TerrainElasticity` | 0.7, 0 | how the terrain grips and bounces what slides on it |

`workspace:ApplyWorldPreset(name)` (RIFT) applies a World Settings preset: a built-in one ("Moon", "Storm", ...)
or the game's own `presets/<name>.riftpreset`, with its sky, lighting and physics. From a Script it changes
everyone's world; from a LocalScript only that player's. Gravity set in a LocalScript is that player's
character's, as in Roblox, where each client moves its own character: a low-gravity room for one player
is `workspace.Gravity = 40` when they walk in.

`GravityDirection` works the same way: from a Script it is everyone's (characters and loose parts), from a
LocalScript only that player's character. A pad that drops one player onto a ceiling:

```lua
-- LocalScript
pad.Touched:Connect(function(hit)
    if hit.Parent == game.Players.LocalPlayer.Character then
        workspace.GravityDirection = Vector3.new(0, 1, 0) -- up
    end
end)
```

The character turns over as it falls, lands on its feet, and `Humanoid.FloorMaterial` tells what it stands on.
Swimming and climbing still assume gravity pulls down, and non-player characters stay upright.

### Materials

A part with `CustomPhysicalProperties` off weighs, grips and bounces as its `Material` does. New parts
(Insert, `Instance.new`) start with it off; parts saved before RIFT 0.7.7 have it on, so they keep the
`Density`, `Friction` and `Elasticity` they were built with. Setting one of those three from a script turns it
on, and so does `part.CustomPhysicalProperties = PhysicalProperties.new(density, friction, elasticity)`;
`= nil` turns it off. Reading it gives a `PhysicalProperties`, or nil. `part.Density`, `Friction` and `Elasticity`
read what the part goes by (its Material's while it has none of its own), as does `part.CurrentPhysicalProperties`;
`PhysicalProperties.new(Enum.Material.Wood)` gives a Material's. Turning `CustomPhysicalProperties` on, in the
editor or by setting one of the three, starts the others from the Material's.

Densities are the real ones, as in Roblox: water is 1, so a part lighter than that floats. In physics, Density 1
is 100 kg a cubic stud. `part:GetMass()` and `part.Mass` are its own: Density times the volume of its shape (a ball
or a cylinder is lighter than its box, a wedge half of it); `part.AssemblyMass` adds every part welded to it.
Frictions are Roblox's scaled so that Plastic's is 0.5. Two touching parts grip with the square root of their two
frictions multiplied; they bounce with the larger elasticity. Only Rubber bounces.

| Material | Density | Friction |
|---|---|---|
| Wood, WoodPlanks | 0.35 | 0.8 |
| Plastic, Neon, ForceField | 0.7 | 0.5 |
| SmoothPlastic | 0.7 | 0.33 |
| Fabric | 0.7 | 0.58 |
| Grass, LeafyGrass / Ground | 0.9 | 0.67 / 0.75 |
| Mud, Snow | 0.9 | 0.5 |
| Ice / Glacier | 0.919 | 0.03 / 0.08 |
| Water | 1 | 0.1 |
| Rubber | 1.3 | 2 (Elasticity 0.6) |
| Sand / Salt | 1.6 / 2.16 | 0.83 |
| Brick | 1.92 | 1.33 |
| Asphalt | 2.36 | 1.33 |
| Glass / Concrete / Pebble | 2.4 | 0.42 / 1.17 / 0.67 |
| Marble | 2.56 | 0.33 |
| Granite, Slate | 2.69 | 0.67 |
| Cobblestone, Rock, Sandstone, Limestone, Pavement | 2.69 | 0.83 |
| Basalt / CrackedLava | 2.69 | 1.17 / 1.08 |
| Foil | 2.7 | 0.67 |
| Metal / DiamondPlate / CorrodedMetal | 7.85 | 0.67 / 0.58 / 1.17 |

Terrain grips with `Workspace.TerrainFriction`, whatever its material. Characters walk the same on every
material: these are for loose parts.

#### MaterialService and MaterialVariant

A **MaterialVariant** is a look for one material: `BaseMaterial`, `ColorMap`, `NormalMap`, `RoughnessMap`, `MetalnessMap` (pictures in the project's assets) and `StudsPerTile` (how many studs one repeat covers, 10). Put it in **MaterialService**. A part uses it when its `MaterialVariant` is the variant's name and its `Material` is the variant's `BaseMaterial`; the part's `Color` tints the pictures. To give every part and terrain cell of a material the look, set `MaterialService.<Material>Name` (for example `MaterialService.GrassName = "MyGrass"`). A SurfaceAppearance on a part wins over a variant. New places from the Baseplate template draw the plate's grid with a variant called Baseplate.

Colour, roughness, metalness and AO pictures (of a MaterialVariant, a SurfaceAppearance or a model) are kept compressed in video memory, an eighth of the size. The first time a picture is loaded it is compressed and kept in `%LOCALAPPDATA%\RIFT\texture cache` (on this computer only, never in the roaming profile), so the next load is quicker. The folder is kept under 512 MB: the pictures used longest ago go first. Normal maps are kept as BC5 (their x and y, a quarter of the size; the shader works out the third direction), and terrain pictures too: colour as BC1, relief as BC5.

### Models

`MeshPart.MeshId` is a model file, or one mesh in it (`assets/rocks.gltf#2`).
A **SpecialMesh** in a part draws the part as something else, while it still collides and is hit as its own box:
`MeshType` (`Enum.MeshType`) is `FileMesh` for the model file in `MeshId`, at its own size times `Scale`, or `Brick`,
`Sphere`, `Cylinder`, `Head` or `Wedge` at the part's `Size` times `Scale`. `Offset` moves it, in studs.
MagicaVoxel's `.vox` files work too: one voxel is one stud, faces of one colour are joined into large ones, and
the palette's colours are on the mesh, multiplied by the part's `Color` (leave it white). Hidden models and layers are left out.
`MeshPart.CollisionFidelity` is what it collides as (`Enum.CollisionFidelity`):

| | Anchored | Moving |
|---|---|---|
| `Default` (new MeshParts) | Its exact shape, hollows too | Up to 8 convex pieces, enough for a chair or an arch |
| `PreciseConvexDecomposition` | Its exact shape | Up to 24 convex pieces |
| `Hull` | One convex hull around it: no hollows | The same |
| `Box` (MeshParts from before 0.9) | Its box: the fastest | The same |

Set `Box` or `Hull`, or `CanCollide` off, on small things there are many of (grass, pebbles).

Colours painted on the vertices of a .glb or .gltf (`COLOR_0`) show, multiplied by the part's `Color` and
texture: leave `Color` white to see them as they were painted. Pictures packed inside a .glb are not read yet:
export them next to it (.gltf), or set the part's `Texture`.

### Constraints

Constraints join two parts by an Attachment in each (welds and NoCollision name the parts themselves). A hinge turns around, and a slider moves along, the attachments' X axis. Joined parts do not collide with each other, except with rods, ropes, springs and planes.

| Class | Properties |
|---|---|
| `HingeConstraint` | `ActuatorType` (None, Motor, Servo), `AngularVelocity` (radians/s), `MotorMaxTorque`, `TargetAngle` (degrees), `AngularSpeed`, `ServoMaxTorque`, `LimitsEnabled`, `LowerAngle`, `UpperAngle` |
| `PrismaticConstraint` | `ActuatorType`, `Velocity`, `MotorMaxForce`, `TargetPosition`, `Speed`, `ServoMaxForce`, `LimitsEnabled`, `LowerLimit`, `UpperLimit` |
| `BallSocketConstraint` | free to turn any way; `LimitsEnabled` keeps Attachment1's X axis within `UpperAngle` (degrees) of Attachment0's, `TwistLimitsEnabled` its twist between `TwistLowerAngle` and `TwistUpperAngle` |
| `RodConstraint` / `RopeConstraint` | `Length`: exactly / at most this far apart (0: as far as they start) |
| `RopeConstraint` | `WinchEnabled`, `WinchTarget`, `WinchSpeed`: `Length` goes to `WinchTarget` at `WinchSpeed` studs/s (a winch, a grappling hook) |
| `SpringConstraint` | `FreeLength`, `Stiffness`, `Damping`, `Coils`, `Radius`; with `LimitsEnabled` it stops hard at `MinLength` and `MaxLength` |
| `UniversalConstraint` | tilts any way but does not twist: parts turn together, as on a drive shaft; `LimitsEnabled` keeps the tilt within `MaxAngle` (degrees) |
| `CylindricalConstraint` | slides along the X axis like a PrismaticConstraint (the same properties) and turns around it: `AngularActuatorType`, `AngularVelocity`, `MotorMaxTorque`, `TargetAngle`, `AngularSpeed`, `ServoMaxTorque`, `AngularLimitsEnabled`, `LowerAngle`, `UpperAngle` |
| `PlaneConstraint` | keeps Attachment1 on a flat plane through Attachment0, whose X axis points out of it |
| `TorsionSpringConstraint` | turns the parts until the attachments' Y axes point the same way: `Stiffness`, `Damping`, `MaxTorque`; `LimitsEnabled` with `MaxAngle`. It does not hold them together: add a HingeConstraint |
| `WheelConstraint` | RIFT: a car's wheel, see below |
| `WeldConstraint` | `Part0`, `Part1` |
| `NoCollisionConstraint` | `Part0`, `Part1`: these two pass through each other |

All have `Enabled`, and all but the last two `Attachment0`, `Attachment1`. While the game runs they say
where they are (read-only): `HingeConstraint.CurrentAngle` (degrees), `PrismaticConstraint.CurrentPosition`,
both on a `CylindricalConstraint`, `TorsionSpringConstraint.CurrentAngle`,
`SpringConstraint.CurrentLength`, and `CurrentDistance` on ropes and rods.

Ropes, rods and springs are drawn when `Visible` is on (off by default, as in Roblox): `Thickness` studs thick,
in `Color` (a Color3; a BrickColor can be set too). A rope sags along its real length and straightens when pulled tight; a spring is a
coil of `Coils` turns, `Radius` studs out.

**VehicleSeat** is a Seat that drives: `MaxSpeed`, `Torque`, `SteerAngle`, and read-only `ThrottleFloat`, `SteerFloat` (and `Throttle`, `Steer`: the same as -1, 0 or 1). Whoever sits on it drives the HingeConstraints in its Model: W and S turn the Motor ones so the wheels roll towards the seat's front, A and D turn the Servo ones. See **Go Kart** in the Toolbox.

#### Cars from WheelConstraints

RIFT only. A **WheelConstraint** is a wheel on a spring that finds the ground with a ray: no hinges, no round parts, and it holds at any speed. It does not drive by itself, and a VehicleSeat does not touch it: a script reads `seat.ThrottleFloat` and `seat.SteerFloat` and tells each wheel what to do.

| | |
|---|---|
| `Attachment0` | In the car's body: where the wheel's middle is with the spring pushed all the way in. The spring goes down from it, its X axis is the axle, and forwards is its -Z |
| `Attachment1` | Optional, in the part that shows the wheel (Anchored, CanCollide off; a cylinder lies along X already): it moves, turns and steers with the wheel |
| `Radius`, `Friction` | Of the tyre, in studs, and how it grips, together with the Friction of the ground (on Ice it slides) |
| `SuspensionLength`, `Stiffness`, `Damping` | Studs of travel, force per stud, force per stud a second. A wheel that carries mass `m` sinks by `m * workspace.Gravity / Stiffness` |
| `MotorTorque`, `BrakeTorque`, `SteerAngle` | What scripts set: turns it forwards (below 0: backwards), holds it back, degrees to the right. They stay until they are changed |
| `Grounded`, `TurnSpeed`, `Slip`, `CurrentLength` | Read-only: it stands on something, radians a second, how fast the tyre slides in studs a second (skid sounds, smoke), and how far it hangs below Attachment0 |

```lua
local car, seat = script.Parent, script.Parent.Chassis.Seat
game:GetService("RunService").Heartbeat:Connect(function()
    for _, wheel in { car.FrontLeft, car.FrontRight } do wheel.SteerAngle = seat.SteerFloat * 30 end
    for _, wheel in { car.RearLeft, car.RearRight } do
        wheel.MotorTorque = seat.ThrottleFloat * 80000
        wheel.BrakeTorque = seat.ThrottleFloat == 0 and 20000 or 0
    end
end)
```

The wheels never stand on anything in the car's own Model. They move on the server, like every loose part. A ray is thin: a wheel can drop into a gap narrower than itself.

## Pathfinding and non-player characters

A Model with a Humanoid and an unanchored `HumanoidRootPart` walks by itself: `humanoid:MoveTo(position)`, `humanoid.Jump = true`, and `humanoid.MoveToFinished` (true when it got there, false after 8 seconds). It gets the default animations, and falls apart at 0 Health. **Insert > Animation > Character Rig** makes one; turn off Anchored on its parts.

```lua
local PathfindingService = game:GetService("PathfindingService")
local path = PathfindingService:CreatePath({ AgentRadius = 2, AgentHeight = 5, AgentCanJump = true, WaypointSpacing = 4 })
path:ComputeAsync(root.Position, target)
if path.Status == Enum.PathStatus.Success then
    for _, waypoint in path:GetWaypoints() do
        if waypoint.Action == Enum.PathWaypointAction.Jump then humanoid.Jump = true end
        humanoid:MoveTo(waypoint.Position)
        humanoid.MoveToFinished:Wait()
    end
end
```

`ComputeAsync` waits for the answer: a short way is there at once, a long search goes on over several frames so
that the game does not stutter. The characters may have moved by then.

**Costs**, as in Roblox, make some ground dearer or cheaper to walk: a price per stud for a material's
name, or for the `Label` of a **PathfindingModifier** in a part (`math.huge`: never there). A labelled space
sets the price inside it, so a crossing over a road can be cheap while the road is dear; standing on a
labelled part counts too, however thin. A modifier with `PassThrough` makes its part a door paths go through.

```lua
local path = PathfindingService:CreatePath({ Costs = { Asphalt = 5, Crossing = 1, Grass = 2, Danger = math.huge } })
```

Characters can be made from scripts: `Players:CreateHumanoidModelFromDescription(description, Enum.HumanoidRigType.R15)`
returns a Model with a Humanoid, not yet in the world. A **HumanoidDescription** sets `HeadColor` (head and hands),
`TorsoColor` (the shirt), `LeftLegColor` / `RightLegColor` (the trousers), `HeightScale`, and `Accessories`: ids from
RIFT's accessory catalogue, separated by commas (`"top_hat, round_glasses"`). Parent it to the Workspace and it can
walk at once.

**Accessories** are hats, hair, glasses, scarves, backpacks and belts. Players wear the ones they own in RIFT Launcher
in every game, online too (a game with its own StarterCharacter keeps its look). The catalogue is in RIFT's
`data/accessories` folder: `top_hat`, `baseball_cap`, `beanie`, `cowboy_hat`, `crown`, `party_hat`, `wizard_hat`,
`hard_hat`, `viking_helmet`, `headphones`, `cat_ears`, `bunny_ears`, `spiky_hair`, `ponytail`, `long_hair`, `afro`,
`mohawk`, `bob_cut`, `round_glasses`, `shades`, `eyepatch`, `monocle`, `visor`, `scarf`, `bowtie`, `gold_chain`,
`backpack`, `angel_wings`, `jetpack`, `sword_sheath` and `tool_belt`.

```lua
local description = Instance.new("HumanoidDescription")
description.Accessories = "cowboy_hat, scarf"
humanoid:ApplyDescription(description)      -- the body's colours, and these instead of what it wore
print(#humanoid:GetAccessories())           -- 2
humanoid:RemoveAccessories()
local applied = humanoid:GetAppliedDescription() -- a copy of the last one applied
```

An **Accessory** of your own works as in Roblox: a Part named `Handle` inside, and in the Handle one Attachment named
after a point of the body, placed where that point should be. `humanoid:AddAccessory(accessory)` puts it on; it
errors if the body has no such point or something is already on it (one accessory per point). The points are on the
default characters, R15 and R6 alike: `HatAttachment`, `HairAttachment`, `FaceFrontAttachment`, `FaceCenterAttachment`
(head); `NeckAttachment`, `BodyFrontAttachment`, `BodyBackAttachment`, `LeftCollarAttachment`, `RightCollarAttachment`,
`LeftShoulderAttachment`, `RightShoulderAttachment` (chest); `WaistCenterAttachment`, `WaistFrontAttachment`,
`WaistBackAttachment` (hips). Worn, its parts never collide, touch or block rays; the engine keeps the Handle on its
point as the body moves. When the character dies its accessories fall off, and the next character gets them again.
`ApplyDescription` does not change the height of a body that exists; `GetAppliedDescription` on a character nothing
was applied to gives its body colours.

Nothing has to be baked: paths are searched from the world as it is. `path:CheckOcclusionAsync(start)` gives the first waypoint now blocked, or -1. `Status` is `Success`, `NoPath`, `FailStartNotEmpty` or `FailFinishNotEmpty`. `Blocked` and `Unblocked` exist but do not fire: check again yourself.

## Time and tasks

```lua
task.wait(0.5)                 -- yields; returns the time actually waited
task.spawn(fn, 1, 2)           -- runs fn(1, 2) now in a new thread
task.defer(fn)                 -- runs fn at the end of this step
task.delay(2, fn)              -- runs fn in 2 seconds
local thread = task.delay(5, explode)
task.cancel(thread)
```

`RunService` events (all receive `dt`, the frame time in seconds):

| | |
|---|---|
| `RenderStepped(dt)` | Before physics, every frame |
| `Stepped(time, dt)` | Before physics |
| `Heartbeat(dt)` | After physics: the usual place for per-frame code |

`RunService:BindToRenderStep(name, priority, fn)` / `:UnbindFromRenderStep(name)`,
`:IsStudio()` (true in the editor), `:IsRunning()`, `:IsClient()`, `:IsServer()`.

Game time stops while the game is paused.

## Input

Input is the client's: use it from a LocalScript. On the server nothing is ever
pressed and the input events never fire.

```lua
local UserInputService = game:GetService("UserInputService")

UserInputService.InputBegan:Connect(function(input, processedByGui)
    if processedByGui then return end
    if input.KeyCode == Enum.KeyCode.E then
        print("E pressed")
    elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
        print("click at", input.Position)
    end
end)

if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
    print("sprinting")
end
```

**UserInputService**: `InputBegan`, `InputEnded`, `InputChanged` (mouse movement
and wheel) with `(input, processedByGui)`; `:IsKeyDown(key)`,
`:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)`, `:GetMouseLocation()`,
`:GetMouseDelta()`, `:GetKeysPressed()`, `MouseBehavior`
(`Enum.MouseBehavior.LockCenter` locks the mouse for first-person controls).

**InputObject**: `KeyCode`, `UserInputType`, `UserInputState`, `Position`, `Delta`.

**Mouse** (`player:GetMouse()`): `Hit` (CFrame of the point under the mouse),
`Target` (the part under it), `X`, `Y`, `ViewSizeX`, `ViewSizeY`, `UnitRay`;
events `Button1Down`, `Button1Up`, `Button2Down`, `Button2Up`, `Move`,
`WheelForward`, `WheelBackward`.

Key names: `A`-`Z`, `Zero`-`Nine`, `F1`-`F12`, `KeypadZero`-`KeypadNine`,
`Space`, `Return`, `Tab`, `Escape`, `Backspace`, `Delete`, `Insert`, `Home`,
`End`, `PageUp`, `PageDown`, `Up`, `Down`, `Left`, `Right`, `LeftShift`,
`RightShift`, `LeftControl`, `RightControl`, `LeftAlt`, `RightAlt`, `CapsLock`,
`Minus`, `Equals`, `LeftBracket`, `RightBracket`, `Semicolon`, `Quote`, `Comma`,
`Period`, `Slash`, `BackSlash`, `Backquote`. `IsKeyDown` also accepts the name
as a string (`IsKeyDown("E")`).

Keys only reach the game while its view has the keyboard (in the editor: after
clicking the viewport).

## Camera

`workspace.CurrentCamera` is the player's camera: the **Camera** object in the
client's Workspace (while playing, the Explorer's Client view shows it, and its
CFrame, FieldOfView and CameraType can be changed in Properties). Control it from
a LocalScript. Zoomed all the way in (first person), the player's own character
is not drawn, only the tool it holds. First person holds the mouse in the middle of the
screen; while a TextButton or ImageButton with `Modal` on shows (its ScreenGui enabled, it and
the frames around it visible), the mouse is free, for a menu.

| | |
|---|---|
| `CFrame` | Where the camera is and looks |
| `CameraType` | `Enum.CameraType.Custom` (follows the character), `Scriptable` (you set CFrame), `Fixed` |
| `FieldOfView` | Vertical, degrees |
| `ViewmodelFieldOfView` | RIFT: the same for Viewmodels alone (70), see below |
| `Focus`, `CameraSubject`, `ViewportSize` | read-only |
| `:ScreenPointToRay(x, y)`, `:ViewportPointToRay(x, y)` | `{ Origin, Direction }` |
| `:WorldToScreenPoint(v)`, `:WorldToViewportPoint(v)` | Vector3 (x, y in pixels, z depth) and whether it is on screen |

```lua
local camera = workspace.CurrentCamera
camera.CameraType = Enum.CameraType.Scriptable
camera.CFrame = CFrame.lookAt(Vector3.new(0, 30, 40), Vector3.new(0, 0, 0))
```

In Custom mode the player turns the camera with the right mouse button and zooms
with the wheel; walls pull the camera in. StarterPlayer.CameraMode =
FirstPerson gives a first-person camera.

`Camera.ViewOffset` (a CFrame, RIFT only) moves the view alone: it does not change where the camera is aiming or what `CFrame` says, and setting it again replaces it, so it never adds up. It is meant for a hand that shakes: see Canyon's HandheldCamera script.

### Viewmodels: first-person arms and weapons

RIFT only. `Viewmodel` on a Model inside `workspace.CurrentCamera` draws it over the world, with a near plane and a field of view of its own (`camera.ViewmodelFieldOfView`), so a weapon never goes into a wall and zooming with `FieldOfView` does not stretch it. The sun, the lights and the world's shadows still fall on it; it casts none itself. Place it from a LocalScript each frame; it keeps to the camera exactly, also when the character moves the camera after the script ran.

```lua
local RunService = game:GetService("RunService")
local camera = workspace.CurrentCamera
local arms = game.ReplicatedStorage.Arms:Clone()  -- a Model: parts Anchored, CanCollide off, with a PrimaryPart
arms.Viewmodel = true
arms.Parent = camera
camera.ViewmodelFieldOfView = 55
RunService.RenderStepped:Connect(function()
    arms:PivotTo(camera.CFrame * CFrame.new(0.6, -0.7, -1.5))
end)
```

A **Tool** with `Viewmodel` on is drawn that way for the player who holds it, while in first person; others see it in the character's hand as always. Particles, beams and lights inside a Viewmodel belong to the world: they are where its parts are, seen with `FieldOfView`. Depth of field, ambient occlusion and reflections leave Viewmodels alone.

### Camera paths: cutscenes and trailers

A **CameraPath** is a way for the camera to go: put **CameraKey**s in it, each a place, a direction (it looks along its -Z, like a Camera) and a `FieldOfView` at its `Time` in seconds. The camera goes through every key at its time, on a smooth curve that starts and ends at rest and does not jerk at a key; the direction and the field of view turn the same way.

In the editor, select the path (Insert > Effects > CameraPath), fly to a spot and press **Add Key**: a key where the view is, two seconds after the last one. Change the times in the Properties panel. **Move Key to View** puts a selected key where the view is now, and **Preview** flies the view along the path. The path is drawn in the view while it or one of its keys is selected.

From a LocalScript:

```lua
local intro = workspace.Intro
intro:Play()              -- the camera follows it, then goes back to what it was (CameraType and FieldOfView)
task.wait(intro.Duration) -- the last key's Time
intro:Stop()              -- (stops it early; setting CameraType does too)
local cf, fov = intro:GetCFrameAt(2.5)
```

With `Looped` on, it starts again after the last key until `Stop()`. While it plays the camera is `Scriptable`. To film one: `RiftPlayer "My Game" --camera-path Intro --record intro.mp4` plays the path from the start and stops at its end.

### Other cameras, and a minimap

A Camera made with `Instance.new("Camera")` is a camera of its own: it never moves the player's view. Put it in a ViewportFrame and set the frame's `CurrentCamera` to it, and the frame shows what is inside it from there. Its `CFrame`, `FieldOfView`, `:WorldToViewportPoint(v)` and `:WorldToScreenPoint(v)` work as on the player's camera (for its points, the screen is the game window).

A minimap is a ViewportFrame with a copy of the map in it, a camera high above looking down, and GUI markers on top. A narrow field of view from far up is nearly flat:

```lua
-- A LocalScript in StarterPlayerScripts
local player = game:GetService("Players").LocalPlayer
local gui = Instance.new("ScreenGui")
gui.IgnoreGuiInset = true -- it places itself from the screen's corner
gui.Parent = player:WaitForChild("PlayerGui")
local view = Instance.new("ViewportFrame")
view.Size = UDim2.fromOffset(200, 200)
view.AnchorPoint = Vector2.new(1, 1)
view.Position = UDim2.new(1, -16, 1, -16) -- bottom right: clear of the chat and the player list
view.Parent = gui
local camera = Instance.new("Camera")
camera.FieldOfView = 10
camera.Parent = view
view.CurrentCamera = camera
workspace:WaitForChild("Map"):Clone().Parent = view -- the parts to show

local RADIUS = 150 -- studs from the middle of the map to its edge
local height = RADIUS / math.tan(math.rad(camera.FieldOfView / 2))
game:GetService("RunService").RenderStepped:Connect(function()
    local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if root then
        -- straight down, with north (-Z) at the top
        camera.CFrame = CFrame.lookAt(root.Position + Vector3.new(0, height, 0), root.Position, Vector3.new(0, 0, -1))
    end
end)
```

GUI objects turn with `Rotation` (degrees, clockwise), for an arrow or a map that turns with the player. The ready-made **Minimap** script (Insert > Gameplay, or the Toolbox) does all of this: it turns with the camera, puts a marker on every part tagged `Waypoint` (a `Color` attribute colours it) and keeps markers that are off the map at its edge. Terrain is not drawn in a ViewportFrame: give the map folder a few big flat parts for the ground.

## GUI

ScreenGuis in StarterGui are templates: when the character spawns, they are
copied into `player.PlayerGui`, and those copies are what the player sees (a
ScreenGui with `ResetOnSpawn = false` keeps its copy across respawns). Change the
GUI from a LocalScript inside the ScreenGui (`script.Parent`) or through
`player.PlayerGui`; the server can change PlayerGui too and it replicates.

The top 36 pixels of the screen are the top bar: the health bar is there, and the chat starts just under it.
A ScreenGui starts under the top bar (`IgnoreGuiInset = false`, the same as `ScreenInsets = CoreUISafeInsets`),
as in Roblox; `GuiService:GetGuiInset()` returns `Vector2.new(0, 36), Vector2.zero`. Set `IgnoreGuiInset = true`
(`ScreenInsets = None`) for anything that covers the whole screen (fades, menus, a vignette) or places itself from
the screen's edges (a crosshair, which must sit where the camera aims; a HUD in the corners). `TopbarSafeInsets`
puts a ScreenGui in the top bar's strip. Keep game HUDs clear of the chat (top left), the player list (top right,
under the health bar) and the backpack (bottom middle).

| Class | |
|---|---|
| `ScreenGui` | `Enabled`, `DisplayOrder`, `ResetOnSpawn`, `IgnoreGuiInset`, `ScreenInsets`, `SafeAreaCompatibility` |
| `Frame` | Rectangle |
| `TextLabel`, `TextButton` | + `Text`, `RichText`, `ContentText`, `TextColor3`, `TextSize`, `TextScaled`, `LineHeight`, `TextTruncate`, `MaxVisibleGraphemes`, `Font`, `FontFace`, `TextTransparency`, `TextStrokeColor3`, `TextStrokeTransparency`, `TextXAlignment`, `TextYAlignment`, `TextWrapped` |
| `ImageLabel`, `ImageButton` | + `Image`, `ImageColor3`, `ImageTransparency`, `ScaleType` (Stretch, Fit, Crop), `ImageRectOffset` and `ImageRectSize` (Vector2, in the picture's pixels: show only that piece of it, for a sprite sheet; a size of 0 shows all) |
| `UIGradient` | Inside an element: shades its background, text and image. `Color` (ColorSequence), `Transparency` (NumberSequence), `Rotation` (0 left to right, 90 top to bottom), `Offset`, `Enabled` |
| `BillboardGui` | GUI floating over a part, always facing the camera. `Adornee`, `Size` (Scale in studs, Offset in pixels), `StudsOffset`, `StudsOffsetWorldSpace`, `AlwaysOnTop`, `MaxDistance`, `Enabled` |
| `ViewportFrame` | GUI that shows the parts inside it through its own Camera, in front of the game. `CurrentCamera` (or the first Camera inside), `Ambient`, `LightColor`, `LightDirection`, `ImageColor3`, `ImageTransparency`. Nothing in it has physics. See the FPS Range example for a first-person weapon built on it. |
| `Portal` | Put it in a part: one face of the part looks out of its `Target` portal, and whatever goes in comes out there, facing and moving the way it went in. `Target`, `Face` (Enum.NormalId), `Enabled`, `RecursionDepth` (how many portals deep the view goes, 1-8), `PassesLight` (with `Lighting.PortalLighting`: the light of the place it leads to shines out of it), `ChangesSize` (what goes through grows or shrinks as much as the one opening is higher than the other; at either end). A part's, a Tool's and a Humanoid's `PortalScale` (read-only) says how many times its own size portals have made it: 1 at first. `WalkSpeed`, `JumpHeight`, the camera's zoom and the speeds `Running`, `Climbing` and `Swimming` tell stay those of a character of its own size, so scripts need not change |
| `LightingZone` | Put it in a part: the sun, sky, fog and effects of those inside the part's box, also seen through a portal (see [Classes and properties](#classes-and-properties)). Lighting's properties for the place, and `Enabled` |
| `Decal` | An image on a face of the part it is in. `Texture`, `Face` (Enum.NormalId), `Color3`, `Transparency`, `ZIndex` (several on one face: the higher one is on top) |
| `Texture` | A Decal that repeats over the face. Also `StudsPerTileU` and `StudsPerTileV` (how big one image is, 2 by 2 studs), `OffsetStudsU` and `OffsetStudsV` (moves them right and down from the face's top left corner; change them over time for a moving belt) |
| `SurfaceGui` | GUI on a face of a part. `Adornee`, `Face` (Enum.NormalId), `SizingMode` (FixedSize, PixelsPerStud), `CanvasSize`, `PixelsPerStud`, `AlwaysOnTop`, `Enabled` |

Every element has `Position` and `Size` (UDim2), `AnchorPoint` (Vector2),
`ZIndex`, `Visible`, `Rotation` (degrees, clockwise; children turn with it),
`BackgroundColor3`, `BackgroundTransparency`, `CornerRadius`, `BorderSizePixel`,
`BorderColor3`.

A `UICorner` in an element rounds its corners as in Roblox: `CornerRadius = UDim.new(0, 12)` by 12 pixels, `UDim.new(0.5, 0)` by half
of its shorter side, a circle or a pill at any size.

- **Font** (`Enum.Font`) takes Roblox's names so scripts carry over: `Gotham`, `GothamMedium`, `GothamBold`, `GothamBlack` (the heaviest), `SourceSans`, `SourceSansSemibold`, `SourceSansBold`, `Arial`, `ArialBold` and `Code` (monospaced).
- **FontFace** takes a `Font`: `Font.new("assets/fonts/Title.ttf")` draws the text with a .ttf or .otf file of your game's, with accents and every other letter the file has. `Font.new` with a built-in family, `Font.fromEnum` and `Font.fromName` choose one of the fonts above by `Enum.FontWeight`. In the editor, the same file is the element's **FontFile**. `TextService:GetTextBoundsAsync` measures text in it.
- **RichText** on: tags in `Text` change how parts of it look, as in Roblox. `<b>`, `<i>`, `<u>`, `<s>`, `<font color="#FF7800" size="30" weight="bold" face="Code" transparency="0.5">`, `<stroke color="#000000" thickness="2">`, `<mark color="#009966">`, `<uc>`, `<sc>`, `<br/>` and `<!-- comments -->`; write `&lt;`, `&gt;` and `&amp;` for the characters themselves. Text with a mistake in its tags is shown as you wrote it. **ContentText** is the text without the tags.
- **MaxVisibleGraphemes** shows only the first so many letters, each where it will stay, to type text out: count it up from 0 (-1 shows all). **TextTruncate** ends text that does not fit in `...` (`AtEnd` after a whole word, `SplitWord` anywhere). **LineHeight** (1 to 3) sets lines further apart.
- A `UIPadding` in a text element keeps its text off the edges, as it does the elements inside.
- A **Frame** (or any element) made now lets its children hang over its edges unless `ClipsDescendants` is on, as in Roblox; a ScrollingFrame always starts with it on. Elements saved by 0.8.2 and before keep clipping.
- **TextScaled** makes the text as large as fits the element (up to 100), or as a `UITextSizeConstraint` inside it allows (`MinTextSize`, `MaxTextSize`); **TextStrokeTransparency** 0 draws a solid outline in `TextStrokeColor3`.
- **BillboardGui** and **SurfaceGui** put GUI in the world. Put one inside a part (or set its `Adornee` to a part, e.g. from PlayerGui) and give it elements like a ScreenGui. A BillboardGui hides behind walls unless `AlwaysOnTop`; a SurfaceGui is drawn on the face like paint, and its buttons can be clicked in the game.

```lua
-- A name tag over every character's head (a Script)
game.Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        local tag = Instance.new("BillboardGui")
        tag.Size = UDim2.new(4, 0, 1, 0)          -- 4 studs by 1 stud
        tag.StudsOffset = Vector3.new(0, 2, 0)
        local label = Instance.new("TextLabel")
        label.Size = UDim2.new(1, 0, 1, 0)
        label.BackgroundTransparency = 1
        label.Text = player.Name
        label.TextScaled = true
        label.Parent = tag
        tag.Parent = character:WaitForChild("Head")
    end)
end)
```

- Everything inside a button (a label, an icon, a gradient fill) is part of it: clicks on it go to the button. A UIGradient also shades the button's own text, so a gradient button usually carries its text in a TextLabel inside it.
- All these properties can be tweened, which is how menus slide, fade and pop:

```lua
local TweenService = game:GetService("TweenService")
local title = script.Parent.Title
title.TextTransparency = 1
title.Rotation = -6
TweenService:Create(title, TweenInfo.new(0.6, Enum.EasingStyle.Back), { TextTransparency = 0, Rotation = 0 }):Play()

local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new(Color3.fromRGB(139, 92, 246), Color3.fromRGB(236, 72, 153))
gradient.Parent = script.Parent.PlayButton
```

```lua
-- LocalScript in StarterPlayerScripts
local player = game.Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Parent = player.PlayerGui

local button = Instance.new("TextButton")
button.Size = UDim2.fromOffset(200, 50)
button.Position = UDim2.fromScale(0.5, 0.9)
button.AnchorPoint = Vector2.new(0.5, 0.5)
button.Text = "Jump!"
button.Parent = gui

button.Activated:Connect(function()
    local humanoid = player.Character.Humanoid
    humanoid.Jump = true
end)
```

Clicks on GUI elements are reported to `InputBegan` with `processedByGui = true`.

### Menus with a controller

One element at a time is selected, with a blue ring around it: the left stick or the D-pad goes to the nearest one
that way, A presses it (`Activated`, as a click does; a TextBox starts typing), the right stick scrolls, and lists
scroll along. Until nothing is selected, the character does not walk or jump. In a built game the player presses
Select to start and B to leave, and a game's own menu (`MainMenu.CustomMenu`) starts on its first button. Your scripts can
start it too:

```lua
-- LocalScript in a ScreenGui with a shop in it
local GuiService = game:GetService("GuiService")
local shop = script.Parent.Shop

local function open()
    shop.Visible = true
    if game:GetService("UserInputService").GamepadEnabled then
        GuiService.SelectedObject = shop.BuyButton
    end
end

shop.CloseButton.Activated:Connect(function()
    shop.Visible = false -- what is hidden is no longer selected
end)
```

- `Selectable`: a gamepad can go to it (on for buttons and text boxes). `SelectionOrder`: the lowest is where Select starts, then the topmost.
- `NextSelectionUp`, `NextSelectionDown`, `NextSelectionLeft`, `NextSelectionRight`: go there instead of to the nearest.
- `SelectionImageObject`: a GuiObject drawn over the selected element in place of the ring; its Scale is of that element. Keep it with `Visible` off.
- `SelectionGained` and `SelectionLost` fire on the elements, and `GuiService:GetPropertyChangedSignal("SelectedObject")` for any.
- `GuiService:Select(parent)` selects the first in `parent`. `GuiService.GuiNavigationEnabled = false` turns all of this off, `AutoSelectGuiEnabled = false` only the Select button.

## Sound

**Sound**: `SoundId` (an audio file: .wav, .mp3, .ogg, .flac), `Volume`,
`PlaybackSpeed`, `Looped`, `Playing` (set in the editor: plays when the game
starts), `RollOffMaxDistance`; read-only `IsPlaying`, `TimePosition`,
`TimeLength`, `IsPaused`. Methods `:Play()`, `:Stop()`, `:Pause()`, `:Resume()`; events `Ended`,
`Played`, `Stopped`, `Paused` and `Resumed` (each passes the SoundId).

A Sound inside a part is positional: it gets quieter with distance and comes from
the part's direction. Anywhere else (SoundService, a GUI) it plays flat.

### More languages

A **LocalizationTable** (GUIDE.md, More languages) translates GUI text and prompts by itself. Scripts can ask for texts too:

```lua
local LocalizationService = game:GetService("LocalizationService")
local translator = LocalizationService:GetTranslatorForPlayerAsync(game.Players.LocalPlayer)
label.Text = translator:FormatByKey("coins", { n = 12500 })  -- "You have {n:num} coins" -> "You have 12,500 coins"
print(translator:Translate(label, "Play"))                    -- by its Source text; the same text when no table has it
```

| | |
|---|---|
| `LocalizationService.RobloxLocaleId` | The player's language, such as `cs-cz`. `SystemLocaleId`: the one Windows is in |
| `:GetTranslatorForPlayerAsync(player)`, `:GetTranslatorForLocaleAsync(locale)` | A `Translator` for all tables |
| `:SetLocale(locale)`, `:GetLocales()` | RIFT's own, for a language menu in your game (LocalScripts). A built game remembers the choice |
| `Translator:FormatByKey(key, args)` | The text with that Key, filled in from `args`: `{name}` or `{1}`; `{n:int}`, `{n:fixed}` (2 decimals), `{n:num}` (1,234.50), `{n:hex}` and `{x:translate}` say how. An error if there is no such key |
| `Translator:Translate(context, text)` | `context` can be a string from the Context column, for a text that means two things |
| `Player.LocaleId` | Works on the server too. Somebody online: the language they joined with |
| `GuiObject.AutoLocalize` | Off: this text and what is inside it stays as it is. Also on ScreenGui, BillboardGui, SurfaceGui and ProximityPrompt |
| `LocalizationTable:SetEntryValue(key, source, context, locale, value)`, `:SetEntries(list)`, `:GetEntries()`, `:RemoveEntry(key, source, context)`, `:RemoveEntryValue(key, source, context, locale)`, `:GetTranslator(locale)` | Texts that scripts add win over the file's. Set on the server, every player has them |

`label.Text` stays what you wrote; only what is drawn is translated.

## Services

### TweenService

```lua
local TweenService = game:GetService("TweenService")
local info = TweenInfo.new(2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, -1, true)
local tween = TweenService:Create(part, info, { Position = part.Position + Vector3.new(0, 10, 0), Color = Color3.new(1, 0, 0) })
tween:Play()
tween.Completed:Connect(function(state) print(state) end)
```

`TweenInfo.new(time, easingStyle, easingDirection, repeatCount, reverses, delayTime)`;
repeatCount -1 repeats forever. Any number, Vector3, Vector2, Color3, UDim2 or
CFrame property can be tweened. `Tween`: `:Play()`, `:Pause()`, `:Cancel()`,
`PlaybackState`, `Completed`. A new tween of the same property replaces the old
one. `TweenService:GetValue(alpha, style, direction)` gives the eased value.

### Debris

`Debris:AddItem(instance, seconds)` destroys the instance later (10 s by default).

### CollectionService

`GetTagged(tag)`, `HasTag`, `AddTag`, `RemoveTag`, `GetTags`,
`GetInstanceAddedSignal(tag)`, `GetInstanceRemovedSignal(tag)`. Tags added in the
editor work too:

```lua
local CollectionService = game:GetService("CollectionService")
for _, lava in ipairs(CollectionService:GetTagged("Lava")) do
    lava.Touched:Connect(function(hit)
        local h = hit.Parent:FindFirstChildOfClass("Humanoid")
        if h then h:TakeDamage(10) end
    end)
end
```

### DataStoreService

Saves data between runs, with Roblox's API. Use it from server Scripts (on the client it is an error, as in
Roblox). In an online game it runs on the host. Calls are `pcall`-safe: bad keys and values raise Roblox's
errors (`101` empty key, `102` name or key over 50 characters, `104` a value that cannot be stored, such as a
function or an Instance, `105` over 4 MB).

```lua
local Players = game:GetService("Players")
local DataStoreService = game:GetService("DataStoreService")
local playerData = DataStoreService:GetDataStore("PlayerData")

Players.PlayerAdded:Connect(function(player)
    local ok, data = pcall(function()
        return playerData:GetAsync("Player_" .. player.UserId)
    end)
    if not ok then warn("Could not load: " .. data) end
    data = data or { coins = 0 }
    -- ...
end)

Players.PlayerRemoving:Connect(function(player)
    pcall(function()
        playerData:UpdateAsync("Player_" .. player.UserId, function(old, keyInfo)
            return { coins = 10 }, { player.UserId }
        end)
    end)
end)
```

`game:BindToClose(function)` (server Scripts) runs the function when the game shuts down: the window
closes, the host stops or Play stops in the editor. Save everyone there, since PlayerRemoving may not get
the chance. The bound functions run at the same time, may yield, and have 30 seconds in all, as in Roblox.

```lua
game:BindToClose(function()
    for _, player in Players:GetPlayers() do
        save(player)
    end
end)
```

- `DataStoreService:GetDataStore(name [, scope])` (scope "global" by default), `GetOrderedDataStore(name [, scope])`, `GetGlobalDataStore()`, `GetRequestBudgetForRequestType()`.
- A DataStore: `GetAsync(key)` gives the value and its `DataStoreKeyInfo` (`Version`, `CreatedTime`, `UpdatedTime`, `:GetUserIds()`, `:GetMetadata()`); `SetAsync(key, value [, userIds])` gives the new version; `UpdateAsync(key, function(old, keyInfo) ... end)` (return nil to leave it as it is; a second return value sets the user ids) gives the new value and key info; `IncrementAsync(key [, delta [, userIds]])`; `RemoveAsync(key)` gives the old value; `ListKeysAsync([prefix [, pageSize]])` gives pages of `DataStoreKey` (`KeyName`).
- An OrderedDataStore keeps whole numbers only, for leaderboards: `GetSortedAsync(ascending, pageSize [, minValue [, maxValue]])` gives `DataStorePages`: `GetCurrentPage()` is a list of `{ key = ..., value = ... }`, `IsFinished`, `AdvanceToNextPageAsync()`.

```lua
local wins = DataStoreService:GetOrderedDataStore("Wins")
local pages = wins:GetSortedAsync(false, 10)
for rank, entry in ipairs(pages:GetCurrentPage()) do
    print(rank, entry.key, entry.value)
end
```

Values can be nil, booleans, numbers, strings and tables of them (and, unlike Roblox, Vector3, Vector2 and
Color3). Keys are whatever the script passes: `"Player_" .. player.UserId`, as in Roblox, keeps each player's
data apart. Everything is saved on this computer, in one JSON file per data store:

- a built game: `%APPDATA%\<game>\DataStores\` (saves from before 0.8, in `%APPDATA%\RIFT Games\<game>\datastores\`, are copied there once);
- Play in the editor: `%APPDATA%\RIFT\datastores\<game>\`, and only with **Enable Studio Access to API Services** on in Project Settings > Security. Off (the default), every call fails with Roblox's `502` "Studio access to APIs is not allowed" error, so playtests never change saved data.

A call that could not save or read gives an error, so use `pcall` as in Roblox. A failed save changes nothing. A file that is damaged is set aside as `<name>.unread1.json` and the store starts empty; keys and text values must be valid UTF-8.

Nothing is sent anywhere: a game that wants its saves online calls its own server with `HttpService` instead.

### HttpService

`JSONEncode(value)`, `JSONDecode(text)`, `GenerateGUID([wrapInBraces])`. There
is no network access.

## Data types

All data types are immutable values: `v.X = 1` is an error, make a new one.

**Vector3**: `Vector3.new(x, y, z)`, `Vector3.zero`, `.one`, `.xAxis`, `.yAxis`,
`.zAxis`; `X`, `Y`, `Z`, `Magnitude`, `Unit`; `:Dot(v)`, `:Cross(v)`,
`:Lerp(v, t)`, `:Angle(v)`, `:Abs()`, `:Floor()`, `:Ceil()`, `:Sign()`,
`:Min(v)`, `:Max(v)`, `:FuzzyEq(v [, eps])`; `+ - * /` with vectors and numbers,
unary `-`, `==`.

**Vector2**: `Vector2.new(x, y)`, `.zero`, `.one`; `X`, `Y`, `Magnitude`, `Unit`;
`:Dot`, `:Lerp`; arithmetic.

**CFrame** (position + rotation):

| | |
|---|---|
| `CFrame.new()`, `CFrame.new(pos)`, `CFrame.new(x, y, z)`, `CFrame.new(pos, lookAt)`, `CFrame.new(x, y, z, r00 ... r22)` | |
| `CFrame.new(x, y, z, qX, qY, qZ, qW)` | from a quaternion |
| `CFrame.lookAt(pos, target [, up])` | |
| `CFrame.Angles(rx, ry, rz)` = `fromEulerAnglesXYZ`, `fromEulerAnglesYXZ`, `fromOrientation`, `fromAxisAngle(axis, angle)` | radians |
| `CFrame.identity` | |
| `Position` (`p`), `X`, `Y`, `Z`, `LookVector`, `RightVector`, `UpVector`, `XVector`, `YVector`, `ZVector`, `Rotation` | |
| `:Inverse()`, `:Lerp(cf, t)`, `:ToWorldSpace(cf)`, `:ToObjectSpace(cf)`, `:PointToWorldSpace(v)`, `:PointToObjectSpace(v)`, `:VectorToWorldSpace(v)`, `:VectorToObjectSpace(v)`, `:ToEulerAnglesXYZ()`, `:ToOrientation()`, `:GetComponents()` | |
| `cf * cf`, `cf * v`, `cf + v`, `cf - v` | |

```lua
part.CFrame = part.CFrame * CFrame.Angles(0, math.rad(90), 0)   -- turn 90 degrees
```

**Color3**: `Color3.new(r, g, b)` (0..1), `Color3.fromRGB(255, 128, 0)`,
`Color3.fromHSV(h, s, v)`, `Color3.fromHex("#FF8000")`; `R`, `G`, `B`;
`:Lerp(c, t)`, `:ToHSV()`, `:ToHex()`.

**BrickColor**: Roblox's named colours. `BrickColor.new("Bright red")`,
`BrickColor.new(21)` (by number), `BrickColor.new(r, g, b)` or
`BrickColor.new(color3)` (the nearest), `BrickColor.Random()`, `BrickColor.White()`,
`.Gray()`, `.DarkGray()`, `.Black()`, `.Red()`, `.Yellow()`, `.Green()`, `.Blue()`;
`Name`, `Number`, `Color`, `r`, `g`, `b`. Parts have `BrickColor` too (the
nearest named colour; setting it sets `Color`).

**UDim**: `UDim.new(scale, offset)`; `Scale`, `Offset`.
**UDim2**: `UDim2.new(xScale, xOffset, yScale, yOffset)`, `UDim2.new(udimX, udimY)`,
`UDim2.fromScale(x, y)`, `UDim2.fromOffset(x, y)`; `X`, `Y`, `Width`, `Height`;
`:Lerp(u, t)`; `+`, `-`.

**NumberRange**: `NumberRange.new(min [, max])`; `Min`, `Max` (particle
lifetimes and speeds are picked at random between them).

**NumberSequence**: a number that changes over 0..1 (a particle's life, along a
beam). `NumberSequence.new(n)`, `NumberSequence.new(from, to)`,
`NumberSequence.new({ NumberSequenceKeypoint.new(time, value [, envelope]), ... })`
(2 to 20 points, the first at time 0 and the last at 1); `Keypoints`. A keypoint
has `Time`, `Value`, `Envelope` (random spread around the value).

**ColorSequence**: the same with colours. `ColorSequence.new(color)`,
`ColorSequence.new(from, to)`, `ColorSequence.new({ ColorSequenceKeypoint.new(time, color), ... })`;
`Keypoints` (each has `Time` and `Value`). Properties of these types also accept
a plain number or Color3 (`emitter.Transparency = 0.5`).

**EnumItem**: `Name`, `Value`, `EnumType`, `:IsA(typeName)`. Properties also
accept the item's name as a string (`part.Material = "Neon"`).

## Enums

`Enum.<Type>.<Item>`, and `Enum.<Type>:GetEnumItems()`:

| Type | Items |
|---|---|
| `PartType` | Block, Ball, Cylinder, Wedge, CornerWedge |
| `Material` | Plastic, SmoothPlastic, Metal, Neon, Glass, Wood, Concrete |
| `KeyCode` | see [Input](#input) |
| `UserInputType` | None, Keyboard, MouseButton1, MouseButton2, MouseButton3, MouseMovement, MouseWheel |
| `UserInputState` | Begin, Change, End, Cancel, None |
| `EasingStyle` | Linear, Sine, Quad, Cubic, Quart, Quint, Exponential, Circular, Back, Bounce, Elastic |
| `EasingDirection` | In, Out, InOut |
| `PlaybackState` | Begin, Playing, Paused, Completed, Cancelled, Delayed |
| `RaycastFilterType` | Exclude, Include (also Blacklist, Whitelist) |
| `MouseBehavior` | Default, LockCenter, LockCurrentPosition |
| `CameraType` | Custom, Scriptable, Fixed |
| `CameraMode` | ThirdPerson, FirstPerson |
| `TextXAlignment` / `TextYAlignment` | Left, Center, Right / Top, Center, Bottom |
| `ScaleType` | Stretch, Fit, Crop |

## Lua libraries and limits

`string.upper` and `string.lower` change only A to Z, as in Roblox. For other letters (á, č, ř, д) RIFT has `utf8.upper(text)` and `utf8.lower(text)`.

Available: `math`, `string`, `table`, `utf8`, `coroutine`, and from `os` only the
time functions (`os.time`, `os.clock`, `os.date`, `os.difftime`). Not available:
`io`, `package`, `debug`, `load`, `loadstring`, `dofile`, `loadfile`,
`collectgarbage`, `string.dump` and the `raw*` functions. Scripts cannot reach
files, the network or the engine's internals.

RIFT adds the Luau helpers people use most: `math.clamp`, `math.sign`,
`math.round`, `math.lerp`, `math.map`, `table.find`, `table.clear`,
`table.clone`, `table.create`, `table.freeze`, `table.isfrozen`, `string.split`,
`math.noise`, `bit32`.

All the scripts of a frame share 30 milliseconds; past that they wait for the next frame. The project can
change that, and three online limits, in File > Project Settings > **Engine limits** (saved in `project.json`
under `"engine"`): `scriptBudgetMs` (5 to 100), `networkTickRate` (how often an online game sends what moved,
10 to 60 a second; 30) and `maxTravelSpeed` (studs a second a joined player's character may move before it is
refused as cheating, 100 to 20000; 400: raise it for very fast characters). `checkMovement` (off unless set) has the host
check every move a joined player's machine reports: one that goes through something solid and anchored, or rises higher than a
jump above where the character last stood, is refused, and the character is put back on that player's screen too. Moves a
server Script makes (`PivotTo`, a velocity) are let through for 3 seconds. Moves the player's own LocalScripts make beyond
walking and jumping (a double jump, a jetpack, a dash through a wall) are refused, so make those in a server Script. A
player whose machine says it is climbing, swimming or sitting is believed there.

### Luau syntax

```lua
type Point = { x: number, y: number }             -- types are not checked while the game runs (see below)
local function add(a: number, b: number): number return a + b end
local n = 1
n += 2                                            -- also -= *= /= //= %= ^= ..=
for i = 1, 10 do
    if i % 2 == 0 then continue end
end
for key, value in { a = 1 } do print(key, value) end -- no pairs needed; __iter works too
local size = if n > 2 then "big" else "small"
print(`n is {n}, {size}`)                         -- \{ for a literal brace
local big = 1_000_000 + 0b1010
local anything = n :: any
```

`goto` and labels from Lua 5.4 still work. `table.freeze` only marks a table: writes are not stopped.

- A script that runs too long without yielding (`while true do end`) is paused and continues a little each frame, so the game never freezes; the Output says so. Objects made per frame are limited the same way. Unlike Roblox, code longer than a frame's budget can therefore be interrupted by other scripts; put `task.wait()` in long loops.
- All scripts together may use 512 MB of memory.
- An error stops only the thread it happened in; the rest of the game keeps running.

## Differences from Roblox

- Online, everyone needs the game's files. Places are not downloaded on joining, and there are no servers to find: you join an address.

- **Luau's syntax, Lua 5.4's VM.** Types are not checked while the game runs, and `getfenv` / `setfenv` do not exist. The script editor warns as you type when a plain value (`5`, `"text"`, `true`) is of the wrong type: for a local declared `local speed: number`, an argument to a function with typed parameters, or a property of a part it is sure of (`part.Anchored = "yes"`). It stays quiet about anything it cannot be sure of, so this is not Roblox's strict mode.
- **Playing alone, both sides run in one program**, so remotes are never lost and arrive one frame later. Online (one machine hosts, others join by address), they go over the network as in Roblox.
- `Instance.new("Script")` is not supported (code lives in files): clone a Script instead.
- Reading or writing a member that does not exist is an error.
- Only the classes listed above exist; [how much of Roblox's API RIFT has](COMPATIBILITY.md) lists what is missing. A MeshPart collides as its `CollisionFidelity` says, and its exact shape only works while it is anchored.
- DataStores save to local files and never throttle; `HttpService` has no network functions.
- `game:Message` and the global service shortcuts are RIFT additions.
- **Movers.** `LinearVelocity`, `AngularVelocity`, `VectorForce`, `Torque`, `LineForce`, `AlignPosition` and `AlignOrientation` work on `Attachment0` when it is set, otherwise on the part they are in. Their forces are in RIFT's units (a part weighs 100 times what it does in Roblox). `VectorForce`, `LinearVelocity` and `AngularVelocity` keep `RelativeTo = World` by default, as RIFT always had them (Roblox's VectorForce starts at Attachment0); `AngularVelocity` is in degrees a second. `AlignPosition` / `AlignOrientation` in TwoAttachment mode without an Attachment1 go to `Position` / `CFrame`.
- **The older Body movers** (`BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyForce`, `BodyAngularVelocity`) take Roblox's numbers: RIFT scales their `MaxForce`, `MaxTorque`, `P`, `D` and `Force` by 100, so a script written for Roblox behaves the same.
- `Weld` puts Part1 at `Part0.CFrame * C0 * C1:Inverse()` when it is made and whenever C0 or C1 change, then holds it; two parts in the same unanchored model (one inside the other) already move as one, and a Weld between them does not move them.
- `ForceField` stops `TakeDamage` and explosions, and shows as a shimmering bubble while `Visible` is on. `UnreliableRemoteEvent` delivers every message, in order. An `Actor`'s scripts run one after another. `Mouse.KeyDown` / `KeyUp` only report keys that type a character. `TextBox.ReturnPressedFromOnScreenKeyboard` never fires (there is no on-screen keyboard). `Players:GetHumanoidDescriptionFromUserId` only knows the players in the game. `SoundService:SetListener` and `PlayLocalSound` work in LocalScripts. `TextChatService.OnIncomingMessage` must not wait: it runs before the message is shown.

## Examples

The starter examples (examples/Obby, examples/CoinCollector, examples/TileFall, examples/Firefight, or Examples on the home
screen) are small whole games made the way a Roblox developer would: server Scripts that find their parts by
tags and attributes, a ModuleScript that keeps each player's saved data (DataStores with `BindToClose`), a
round loop, and LocalScripts for the HUD. Read them alongside this page.

**Kill brick**

```lua
script.Parent.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChildOfClass("Humanoid")
    if humanoid then humanoid.Health = 0 end
end)
```

**Spinning part**

```lua
local part = script.Parent
game:GetService("RunService").Heartbeat:Connect(function(dt)
    part.CFrame = part.CFrame * CFrame.Angles(0, math.rad(90 * dt), 0)
end)
```

**Moving platform**

```lua
local TweenService = game:GetService("TweenService")
local platform = script.Parent
local info = TweenInfo.new(3, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
TweenService:Create(platform, info, { Position = platform.Position + Vector3.new(16, 0, 0) }):Play()
```

**Coins and a leaderboard**

```lua
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
    local stats = Instance.new("Folder")
    stats.Name = "leaderstats"
    stats.Parent = player
    local coins = Instance.new("IntValue")
    coins.Name = "Coins"
    coins.Parent = stats
end)

for _, coin in ipairs(workspace.Coins:GetChildren()) do
    coin.Touched:Connect(function(hit)
        local player = Players:GetPlayerFromCharacter(hit.Parent)
        if not player or not coin.Parent then return end
        player.leaderstats.Coins.Value = player.leaderstats.Coins.Value + 1
        coin:Destroy()
    end)
end
```

**Spawner**

```lua
local template = game.ReplicatedStorage.Crate
while true do
    local crate = template:Clone()
    crate.Position = Vector3.new(math.random(-10, 10), 30, math.random(-10, 10))
    crate.Parent = workspace
    game:GetService("Debris"):AddItem(crate, 8)
    task.wait(1.5)
end
```

**Best time with a DataStore**

```lua
local store = game:GetService("DataStoreService"):GetDataStore("Records")

script.Parent.Touched:Connect(function(hit)
    if not hit.Parent:FindFirstChildOfClass("Humanoid") then return end
    local t = math.floor(time() * 10) / 10
    local best = store:GetAsync("Best")
    if not best or t < best then
        store:SetAsync("Best", t)
        game:Message("New record: " .. t .. " s!", 5)
    else
        game:Message("Finished in " .. t .. " s (record " .. best .. " s)", 5)
    end
end)
```

## TextBox, ScrollingFrame, UIListLayout

```lua
local box = Instance.new("TextBox")
box.PlaceholderText = "Your name"
box.FocusLost:Connect(function(enterPressed) print(box.Text, enterPressed) end)
```

`TextBox`: `Text`, `PlaceholderText`, `PlaceholderColor3`, `ClearTextOnFocus`, `Focused`, `FocusLost`, `CaptureFocus()`, `ReleaseFocus()`, `IsFocused()`.

`ScrollingFrame`: `CanvasSize`, `CanvasPosition`, `ScrollBarThickness`, `AutomaticCanvasSize` (as big as what is in it), `AbsoluteCanvasSize`.

`UIListLayout`: `FillDirection`, `HorizontalAlignment` (`Enum.HorizontalAlignment`), `VerticalAlignment` (`Enum.VerticalAlignment`), `SortOrder`, `Padding` (a `UDim`, as in Roblox, or a `UDim2`), `Wraps` (what does not fit goes on in another row), `HorizontalFlex` and `VerticalFlex` (`Enum.UIFlexAlignment`: `Fill` makes the elements fill the free room, `SpaceBetween`, `SpaceAround` and `SpaceEvenly` spread them out), `ItemLineAlignment`, `AbsoluteContentSize`. GUI objects have `LayoutOrder`. A `UIFlexItem` in one element lets just that one grow or shrink (`FlexMode`, `GrowRatio`, `ShrinkRatio`).

`UIGridLayout`: `CellSize`, `CellPadding`, `FillDirection`, `FillDirectionMaxCells`, `StartCorner`, `HorizontalAlignment`, `VerticalAlignment`, `SortOrder`, `AbsoluteCellCount`, `AbsoluteCellSize`, `AbsoluteContentSize`.

**AutomaticSize** (`Enum.AutomaticSize`: `X`, `Y`, `XY`) makes any element as big as its text and what is inside it; its `Size` is then the smallest it gets, and a `UISizeConstraint` the biggest. `TextService:GetTextSize(text, size, font, frameSize)` gives how big a text would be, wrapped at `frameSize.X`, and `TextService:GetTextBoundsAsync(params)` the same for a `Font`, with `RichText`.

`CanvasGroup` is a Frame that is one picture with all that is in it: `GroupTransparency` fades it and `GroupColor3` tints it as a whole, and a `UICorner` in it rounds off what is inside too.

```lua
-- A message as tall as its words, on a card that fades out as one
local card = Instance.new("CanvasGroup")
card.Size = UDim2.fromOffset(300, 0)
card.AutomaticSize = Enum.AutomaticSize.Y
local label = Instance.new("TextLabel")
label.Size = UDim2.fromScale(1, 0)
label.AutomaticSize = Enum.AutomaticSize.Y
label.TextWrapped = true
label.RichText = true
label.Text = "You found the <b>old lighthouse</b>. Somebody left the lamp burning."
label.Parent = card
game:GetService("TweenService"):Create(card, TweenInfo.new(1), { GroupTransparency = 1 }):Play()
```


## RIFT Launcher accounts

Every player has a RIFT Launcher account, and `LauncherService` (RIFT's own, Roblox has none) tells a script the public part of it. `Player.Name` is the account's username and `Player.DisplayName` its display name.

```lua
local launcher = game:GetService("LauncherService")
game.Players.PlayerAdded:Connect(function(player)
    local info = launcher:GetPlayerInfo(player)
    if info then
        print(info.DisplayName, "is level", info.Level)
        -- info.UserId, info.AccountId, info.Username
        -- info.Avatar: Skin, Shirt, Pants, Shoes (Color3), Rig ("R15" or "R6"), Accessories (a list of ids)
    end
end)
```

`GetPlayerInfo(player)` returns that table for a player who is in the game now, and `nil` for anyone else (someone who left, or a player whose account could not be checked). `IsVerified(player)` is `true` when there is an account to tell about. The table is read from what the game already knows, so it is cheap to ask again. Playing in the editor or on your own, your player is the account signed in to the launcher. On a machine that joined someone else's game, only its own player's info is there; ask the server for the rest.

`Player.UserId` of a player with an account is the lowest 52 bits of the 64-bit FNV-1a hash of the account id: the same number on every machine and in every game, so it can be a DataStore key. Players without an account are numbered 1, 2, 3, ... as before.

**Safety.** A joining player's launcher gives it a ticket that works once, for five minutes; the host's launcher trades it for that player's public card, and the name, look and account come only from that card, never from what the joiner says. If the ticket can't be checked, a released RIFT refuses the join ("Couldn't check your RIFT Launcher account"); a Debug build lets the player in as an unchecked guest under the name it asked for. Scripts can't change `Name`, `DisplayName` or `UserId`, and no script ever sees an email address, friends, roles, sanctions or a login token.


### Friends, invites and joining

A game started from RIFT Launcher has its friends with it. **F2** opens the friends overlay: who is online, **Invite** while you host, **Join** on a friend hosting the same game, and a few messages with one friend. While a game hosts, the launcher shows friends that they can join it, and **Join** there (or on an invite message) starts the game and joins. Started any other way (by itself, from the editor, from a folder), a game has none of this, F2 does nothing, and nothing else changes: no game needs the launcher. `SetCoreGuiEnabled(Enum.CoreGuiType.PlayerList, false)` (or `All`) turns the overlay off.

`SocialService` works from LocalScripts:

```lua
local social = game:GetService("SocialService")
local player = game.Players.LocalPlayer
if social:CanSendGameInviteAsync(player) then -- hosting, from the launcher
    social:PromptGameInvite(player)           -- opens the overlay with the friends you can invite
end
```

`CanSendGameInviteAsync` is `true` only while this player hosts a game the launcher started; a player who joined someone's game can't invite (friends join the host). `GameInvitePromptClosed` never fires yet.

Games can also be opened with a link: `riftengine://play/<game>` starts a game installed through the launcher, and `riftengine://join/<game>/<address>` joins one. The launcher checks the game and the address first.

### Badges

A game's badges are kept by the launcher, each with a key such as `"first-win"`. `BadgeService` works as in Roblox, from Scripts (the server), except that a badge is named by its key, a string, where Roblox uses a number:

```lua
local badges = game:GetService("BadgeService")
local function won(player)
    if not badges:UserHasBadgeAsync(player.UserId, "first-win") then
        badges:AwardBadge(player.UserId, "first-win")
    end
end
local info = badges:GetBadgeInfoAsync("first-win") -- { Name, Description, IsEnabled }
```

The launcher speaks for one player, the one signed in on that machine, so these work for that player only: for anyone else (a friend who joined your game) they warn and return `false`. They wait while the launcher answers, so call them where a script may wait. In the editor, or in a game not started from the launcher, nothing is awarded: `AwardBadge` writes `BadgeService: would award <key>` to the output and returns `false`, as do the other two (`GetBadgeInfoAsync` returns an empty `Name` and `IsEnabled = false`). A launcher older than RIFT 0.8.6 has no badges, and the calls warn and return `false`.

## Save files, settings and the mouse

`SaveFileService` keeps whole tables in named slots on the player's computer. It works from Scripts and LocalScripts, and tables may hold Vector3, Vector2 and Color3 values.

```lua
local saves = game:GetService("SaveFileService")
saves:Save("slot1", { level = 3, at = Vector3.new(1, 2, 3) })
local data = saves:Load("slot1")     -- nil if there is none
saves:Exists("slot1")
saves:Delete("slot1")
for _, s in saves:List() do print(s.Name, s.SavedAt) end
```

`PlayerSettings` (LocalScripts) keeps small settings: `:Set("volume", 0.5)` and `:Get("volume", 1)`.

`UserInputService.MouseIcon` or `Mouse.Icon` choose the mouse icon: `Hand`, `Grab`, `Grabbing`, `Move`, `Rotate`, `Crosshair`, `IBeam`, `ResizeNS`, `ResizeEW`, `ResizeNWSE`, `ResizeNESW`, `Wait`, `NotAllowed`, or a PNG in the project up to 128 x 128. An empty string goes back to the normal behaviour. `UserInputService.MouseIconEnabled` hides it, and `ClickDetector.CursorIcon` sets the icon over that detector.

`WindowService` (LocalScripts, in built games) has `Title`, `Size`, `Fullscreen`, `CursorVisible`, `FrameRateLimit`, `:GetResolutions()`, `:LoadScene(name)` and `:OpenSceneInNewWindow(name)`.

## Fire, smoke and better particles

Fire, Smoke and Explosion pour into one moving air for the whole world (on graphics cards with OpenGL 4.3):
their smoke goes wherever the air takes it, round corners, through doors, out of gaps, and stays in a closed room.
The air's own settings are on **Workspace**: `IndoorSmokeDissipation` (how fast smoke thins under a roof, as a
share of in the open; 0 keeps it for ever), `AirDrag` (0.2: how fast smoke and flames lose their own speed and
go with the wind, a second) and `AirCooling` (0.04: how fast hot air stops rising, a second).

**The wind** is `Workspace.GlobalWind`, in studs a second, in the open (not under a roof). Left alone, smoke
moves at exactly that speed. On top of it: `WindGustStrength` (0: steady; 0.5: gusts up to half as strong
again), `WindGustFrequency` (gusts a second, 0.2) and `WindDirectionVariance` (degrees it slowly swings to
either side). The same gusting wind reaches everything it moves, each of which can be switched off:
`WindAffectsSmoke` (Fire and Smoke), `WindAffectsFoliage` (a Scatter with `Wind` above 0 leans and sways
more), `WindAffectsWeather` (rain and snow slant and drift), `WindAffectsClouds` (they drift the way it blows,
at their own `Speed`) and `WindAffectsParticles` (ParticleEmitters with `WindAffectsDrag`, whose `Drag` then
slows them to the wind's speed rather than to a stop). A Fire's or Smoke's own `Wind` blows what it gives off,
on top of all that.

`Fire` and `Smoke` go inside a part or an attachment and are drawn in 3D: you can fly through them, they stop at walls, smoke is lit by the sun and fire lights what is around it. With "Fire and smoke in 3D" off in a game's graphics settings (or on the lowest qualities) they are flat particles instead.

```lua
local fire = Instance.new("Fire")
fire.Size = 6               -- studs
fire.Heat = 12              -- how lively
fire.Color = Color3.fromRGB(236, 139, 70)
fire.SecondaryColor = Color3.fromRGB(139, 80, 55)
fire.Parent = workspace.Campfire

local smoke = Instance.new("Smoke")
smoke.Opacity = 0.5
smoke.RiseVelocity = 2
smoke.Parent = workspace.Chimney
```

`Sparkles` (`SparkleColor`) are little stars. An `Explosion` goes off as soon as it is in Workspace, on the server: it pushes parts and characters (`BlastPressure`), kills characters within `BlastRadius * DestroyJointRadiusPercent`, digs into terrain unless `ExplosionType` is `NoCraters`, and removes itself. `Hit` fires with each part and its distance.

```lua
local blast = Instance.new("Explosion")
blast.Position = Vector3.new(0, 5, 0)
blast.BlastRadius = 12
blast.Hit:Connect(function(part, distance) print(part.Name, distance) end)
blast.Parent = workspace
```

`ParticleEmitter` has more now:

| Property | What it does |
|---|---|
| `FlipbookLayout`, `FlipbookMode`, `FlipbookFramerate`, `FlipbookStartRandom` | The texture is a sheet of frames that play. RIFT's own: `engine:textures/vfx/fire.png`, `smoke.png`, `explosion.png`, all `Grid8x8` |
| `Orientation` `GroundAligned` | Flat on the ground under the emitter, slopes too: ripples, rings, scorch marks (RIFT's own) |
| `Brightness` with `LightEmission` | Above 1 it glows: Bloom spreads its light |
| `SoftEdge` | Studs over which it fades where it meets the ground or a wall (RIFT's own). 0: a hard line |
| `Orientation` `VelocityParallel` with `VelocityStretch` | Sparks as lines, longer the faster they go |
| `Squash` | Over life: above 0 taller and thinner, below 0 wider |
| `Shape`, `ShapeStyle`, `ShapeInOut` | Start from a sphere, cylinder or disc filling the part, on it or in it, going out or in |
| `Bounce` | Bounce off what is under the emitter, 0 to 1 (RIFT's own) |
| `VelocityInheritance` | Start with some of the part's own movement |
| `Distortion`, `DistortionMode` | Draw nothing and bend what is behind instead: `Heat` shimmers, `Ring` is a shock wave (RIFT's own) |
| `LightInfluence` | Above 0, also shaded from the side the sun is on, as if each were a ball |

An emitter with more than about 500 particles moves them on the graphics card (OpenGL 4.3), up to 32768 at once, and they look the same. Without it, or with the environment variable `RIFT_CPU_PARTICLES=1`, the processor does it, up to 4000.

`Beam` has `Jitter` and `JitterRate` for lightning (with enough `Segments`; try the texture `engine:textures/vfx/lightning1.png`), and `Beam` and `Trail` have `Distortion`.

Other built-in textures in `engine:textures/vfx/`: `glow.png`, `spark.png`, `ring.png`, `star.png`, `lightning2.png`, `energy.png`.

## Screen effects, graphics, sound groups and the clipboard

`ScreenEffects` (LocalScripts, except the clock):

```lua
local fx = game:GetService("ScreenEffects")
fx:Shake(1, 0.4)                      -- how hard, how long
fx:FadeOut(0.5, Color3.new(0, 0, 0))  -- then fx:FadeIn(0.5)
fx:SlowMotion(0.3, 2)                 -- a third of the speed for 2 real seconds
fx:Rumble(0.8, 0.8, 0.3)              -- gamepad motors, how long
```

`GraphicsService` (LocalScripts, in built games) has `QualityLevel` (0 to 3), `Shadows`, `Reflections`, `Bloom`, `Foliage`, `RenderScale` (0.5 to 1) and `AutoScale`. They are saved like the built-in menu's settings.

A `SoundGroup` in SoundService shares its `Volume` with every `Sound` whose `SoundGroup` points at it.

`ClipboardService` (LocalScripts): `:SetText(text)` copies. `:GetText()` only answers while the player is pressing Ctrl+V, so a game cannot read the clipboard behind their back.

## Hot reload

Save a script while the game plays in the editor (Ctrl+S, or in VS Code or another editor: within a second) and it
starts again in place, without stopping the game:

- Its threads, connections, `OnServerInvoke` and other callbacks, `BindToClose` functions and bound actions end, then
  the new version runs from the top. With a syntax error the old one keeps running and the Output says why.
- A changed **ModuleScript** is loaded anew, and so is every module that requires it; the scripts that use them start
  again. Modules that did not change keep their state.
- The world stays as it is: what the script made or changed is still there, and so are attributes, `shared` and `_G`.
- `Players.PlayerAdded` fires for the script again for every player who is here, as at the start of the game.

`script.Reloading` (RIFT) fires just before the old version ends. Use it to hand over state, and to clear away what the
new version makes again. It cannot wait (`task.wait` there never returns):

```lua
local score = script:GetAttribute("Score") or 0
local sign = Instance.new("Part", workspace)

script.Reloading:Connect(function()
    script:SetAttribute("Score", score)
    sign:Destroy()
end)
```

It works in the editor's Play, for every simulated player; players who joined over the network keep their LocalScripts as
they were. Preferences > Playing > Hot reload scripts turns it off: scripts saved then wait for the next Play.

## Debugging

In the script editor press F9 on a line, or right-click it, to set a breakpoint. When the game reaches that line in the editor's Play, it stops and shows the code, the call stack and the local variables.

The same breakpoints stop a game that runs on its own, on the same computer:

- **Run in Player** always lets the debugger in. With breakpoints set, the editor attaches by itself, and the game waits for it (10 seconds at most) before its scripts start.
- **Test > Attach Debugger** attaches to the game that started last and is waiting for one; pressed again, it lets go. Closing the game lets go too.
- A build made with **Testers can attach the debugger** (in Build Game) waits for one whenever it runs; its scripts keep their line numbers and local names, though still not their text. Leave it off for the build you release. Builds without it cannot be debugged.
- `RiftPlayer <folder> --debug` does the same for a project folder, and `--debug-wait` also waits for the debugger before the scripts start.

Stop in the debugger's screen closes the game. The game listens on this computer only, and a debugger must show a code the game wrote to the user's own temp folder.
