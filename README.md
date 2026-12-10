# Hushwater

*The water took the town. It did not take him.*

Hushwater is a first-person stealth-horror game made in Unity 6. A drought has drained the reservoir that drowned a mill town in 1953. You play Nell Varga, who has five nights to photograph the town, recover the parish register and find her grandfather's tapes, then transmit the proof from the dam's radio room. The Sexton still walks the streets. He is blind and hunts only by sound, and every action that moves the mission forward makes noise.

![Night 1 in Millrow: a photo scene glows on the right and the Sexton stands on the left](Docs/screenshot.jpg)

## Links

- **Final Game Design Document:** [Docs/gdd/Hushwater_Final_GDD.pdf](Docs/gdd/Hushwater_Final_GDD.pdf)
- **Gameplay video:** [VIDEO LINK]
- **Honest trailer:** [TRAILER LINK]

## Unity version and technologies

- Unity **6000.6.1f1** (Unity 6), C#, built-in render pipeline, Linear colour space
- uGUI for every menu and the HUD, built in code
- Unity NavMesh, baked at runtime after the town is generated
- Legacy Input Manager with an Xbox-layout gamepad mapping
- Unity `Microphone` API (your real voice is in-game noise)
- All sound effects are generated in code (`ProceduralSounds`)

## Setup

1. Install Unity Hub and Unity **6000.6.1f1**.
2. Clone the repository: `git clone https://github.com/Youdahe123/dsa-project.git`
3. In Unity Hub, choose **Add → Add project from disk** and select the `dsa-project` folder. The first import takes a few minutes.
4. Open `Assets/Scenes/HushwaterPrototype.unity` and press **Play**. Everything (menus, town, Sexton, HUD) is built in code by `HushwaterBootstrap`.
5. Optional: on macOS, allow Unity to use the microphone (System Settings → Privacy & Security → Microphone) for the voice feature. You can turn the mic off in Settings.

## Major features

- A blind enemy with five states (patrol, investigate, hunt, search, toll), driven by one noise system with wall muffling
- Five nights over three districts, with the lake rising every night
- Photos, register pages and tapes as evidence; four endings
- Hiding and holding your breath, throwing lures, lantern posts as checkpoints
- The Congregation, Silt Hands, Lantern Moths and Eels
- Upgrades bought at the boat, a journal and map, saving between nights
- Three difficulty levels, directional captions for every sound, full gamepad support
- On-screen guide, evidence markers, minimap, and microphone input

## Team

| Member | What they did |
| --- | --- |
| Youdahe | The Sexton, the noise system and the player: the Sexton's AI and body animation (`SextonController`, `SextonBody`), noise pulses and hearing (`NoisePulse`, `NoiseDebugView`), Nell's movement, breath, hiding and lures (`PlayerController`, `HideSpot`, `Throwable`, `MudTracks`), the camera and lantern (`NellKit`), microphone input (`MicListener`), procedural audio (`ProceduralSounds`) and controls (`GameInput`). |
| Ibraheem | The world, the five nights and the UI: town generation and props (`TownBuilder`, `TownObjects`, `Scenery`), campaign, story and endings (`Campaign`, `Story`, `NightDirector`), creatures (`Threats`), items and checkpoints (`Pickup`, `Interactables`), the HUD, menus, guide, minimap and How to Play (`HudController`, `Screens`, `PauseMenu`, `UiKit`, `Guide`, `Minimap`, `Instructions`, `Icons`), settings, startup and asset loading (`GameSettings`, `HushwaterBootstrap`, `HushwaterAssets`, `HushwaterAssetImport`). |

## Credits (third-party assets)

| Asset | Source | Licence |
| --- | --- | --- |
| Models: Barrel 01, Gothic Cabinet 01, Hanging Picture Frame 01, Street Lamp 01, Wooden Crate 01 | [Poly Haven](https://polyhaven.com) | CC0 |
| Textures: Brown Mud 02, Roof Slates 02, Rusty Metal 02, Weathered Plank Siding, Worn Mossy Plaster Wall | [Poly Haven](https://polyhaven.com) | CC0 |
| Font: Special Elite | Google Fonts | Apache 2.0 (licence in `Assets/Resources/Hushwater/Fonts`) |
| Fonts: IM Fell English, IM Fell English SC | Google Fonts | SIL OFL (licence in `Assets/Resources/Hushwater/Fonts`) |

All code, level generation, the Sexton's body and animation, the icons and every sound effect were made by the team.

---

# Developer reference

Still placeholder: models and animation are primitives and a few Poly Haven props, and sound is generated in code (`ProceduralSounds`). There is no FMOD yet.

## The game

Main menu → the boat → a night in town → back to the boat, for five nights (design doc, "The Five Nights").

| Night | Open | Evidence needed | Pressure |
| --- | --- | --- | --- |
| 1 | Millrow | 3 photos | Learn to move quietly |
| 2 | Millrow, Chapel Hill | 2 photos, 2 register pages | Congregation and Silt Hands appear |
| 3 | All three districts | 3 register pages, 1 tape | Lower Millrow floods (swim it on held breath). Lantern Moths. |
| 4 | Chapel Hill, Dam Works | the bell-tower photo | His route includes every place you took evidence from |
| 5 | The Dam Works | transmit from the radio room (90 s) | He hunts nonstop; the chapel bell tolls every 60 s and drowns all sound |

- **Win a night:** reach the boat with at least one new piece of evidence (hold E). The night advances only once its target is met. Anything extra (18 register pages and 6 tapes in all) changes the ending.
- **Lose a night:** Vitality hits 0 or he lands a full grab. Wake at your last lit lantern post (R), or go back to the boat and lose what you found tonight.
- **The boat:** saves, develops photos, plays Emil's tapes, and sells upgrades for salvage (brass, wire, lens): felt boots, geared crank, quiet shutter, diver's lungs, extra tool slot, rope ladders.
- **Night 5:** shut and brace the radio room door, lure him off with bells, or open the spillway to wash him away (and flood the road). The ending depends on pages, tapes and the spillway: The Record, The Roll Call, Brought In, or Silence if dawn comes first.
- **The lake rises:** the shoreline (and the boat) moves north each night. `TownLayout` holds the numbers.

## Controls

Keyboard & mouse, or an Xbox-layout gamepad (axes are set up for Windows in `ProjectSettings/InputManager.asset`).

| Key | Pad | Action | Noise |
| --- | --- | --- | --- |
| `WASD` | left stick | Move | 6 m (4 m with felt boots, 10 m in deep mud) |
| Mouse | right stick | Look | |
| `Shift` | L3 | Sprint | 18 m |
| `Ctrl` / `C` | B | Crouch and creep (toggle) | 2 m |
| `Space` | RB | Hold your breath (30 s, 40 s with lungs). Running out makes you gasp | 30 m gasp |
| `E` | A | Pick up, hide (wardrobe, pew, jetty), hold to force doors and cabinets, search crates, climb ladders, row out | door/cabinet 25 m |
| `F` | Y | Hold to crank your lantern, or a lantern post (checkpoint) | 12 m (7 m geared) |
| `L` | R3 | Lantern down to nothing / back up (scatters moths) | |
| Right mouse | LT | Raise the survey camera (12 exposures a night) | |
| Left mouse | RT | Take a photo | 4 m, 20 m with flash |
| `E` by a photo scene | A | Photograph it (always comes out, no aiming) | 4 m |
| `R` | X | Flash on/off (dark scenes blur without it) | |
| `1`-`4` / scroll | D-pad | Choose a tool | |
| `Q` | LB | Throw a bottle or handbell, sniff salts, wrap boots, pour lamp oil | lure 22 m, salts 5 m |
| `Tab` | View | Journal & map | |
| `H` | | Show / hide the on-screen guide (What to do, tips) | |
| `Esc` | Menu | Pause, settings, controls, How to Play | |
| `F3` | | Noise debug view | |

## The Sexton

He is blind and hunts only by sound. Every noise is a `NoisePulse` with a radius. His hearing scales by difficulty (0.75× / 1.0× / 1.3×), and each wall between him and the sound halves its reach.

- **Patrol:** walks a route that links the evidence sites. A single sound makes him stop and turn toward it. Every photo Nell takes is added to his route.
- **Investigate:** 2 sounds within 5 s, or any lure. He walks there, then sweeps his hook through the mud. If the hook touches Nell's grooves, he follows the trail.
- **Hunt:** 3 sounds within 5 s. He runs, swipes at 2 m (20 / 35 / 50 damage) and grabs at 1 m.
- **Search:** he lost her nearby, so he feels inside every wardrobe within 10 m, her most-used one first. She is safe only while holding her breath.
- **Toll:** she got more than 20 m away during a hunt. He rings his bell for 30 s and hears nothing at all.
- **Barred doors:** if one stands between him and a sound, he walks to it and smashes it, so you can lure him into opening the door for you.
- A full grab knocks Nell down for 60 / 80 Vitality on Still Water / Standard. On Undertow it ends the night.

The HUD never shows where he is. You track him by captions with direction and distance ("[FAST KNOCKING] · behind you, close"), the same way you would by ear.

## Systems

- `HushwaterBootstrap`: builds whichever screen `Campaign.Next` says (menu, night, boat, ending) on each scene load, plus the night's ambience.
- `TownBuilder`: the three districts, buildings, lake, flooded culvert, spillway, radio room, evidence scenes, items, threats, lantern posts, ladders, the Sexton's route and the NavMesh bake.
- `Campaign` / `Story`: the five-night run and its save (PlayerPrefs, at the boat), salvage and upgrades, evidence placement and text, Emil's tapes, endings. `TownLayout` (in `Campaign.cs`) holds the shoreline per night.
- `NightDirector`: dawn timer, rowing out, losing a night, lantern-post retries, pause and journal, Night 5's transmission, bell and spillway.
- `Threats`: the Congregation, Silt Hands, Lantern Moths and Eels.
- `Guide` (ours, not the doc's): the in-night help. A "What to do" checklist with live counts and an arrow to the next target, step-by-step tips on Night 1 (one tip per new threat on later nights), and the proximity warning (banner at 24 / 13 / 7 m or when he hunts, a pointer toward him, red edges, heartbeat).
- `Instructions`: the five-page illustrated How to Play (story, steps, what to look for, staying alive, controls). It opens before a new game and from the menu, boat and pause screens.
- `MicListener` / `VoiceMeter` (ours): the real microphone (AirPods, headset or built-in, chosen in Settings; on "System default" a connected AirPods or headset mic is preferred) as in-game noise, at a sample rate the device supports (AirPods: 24 kHz). Loudness above the room's own background becomes a noise radius at Nell, up to 30 m for a shout, and the bottom-left MIC bar shows it. The first 3 s calibrate to the room.
- `Minimap` (ours; the doc never shows him): top right, turns with Nell, 30 m to the edge. Shows the explored map, the boat and the Sexton as a red dot (pinned to the rim when he's further away). It can be turned off in Settings.
- `EvidenceBeacon` (ours): every uncollected piece of evidence has a golden column of light, a floating camera/page/tape icon and a warm light. The guide puts a gold marker on screen over the nearest piece you still need (with distance, which building it's in, and how to take it). The camera counts subjects within 12 m and 24° (was 7 m / 14°), and dark scenes come out 60% of the time without flash (was 35%).
- `Icons`: flat icons drawn in code (lantern, boat, camera, page, tape, wardrobe, Sexton and so on), used by the guide, How to Play and the map legend.
- `NellKit`: the survey camera and Nell's crank lantern. `TownObjects`: cabinets, ladders, the boat, radio door, transmitter, spillway, rotten floors, water volumes.
- `Screens`: main menu, boat, journal & map, settings, endings. `HudController` / `PauseMenu` / `UiKit`: the HUD and Esc menu.
- `Scenery`: the valley around the town (moon, stars, ridges, horizon glow), telegraph wires, dead trees, wreckage, crows that scatter when Nell or the Sexton comes near, ground mist, and the 3D backdrops behind the menu, boat and ending screens.
- `Readable` (in `TownObjects`): letters, notices and logs in the back-lane buildings. Hold E to read; they tell the story but aren't evidence.
- `SextonBody`: his 2.4 m stooped body, built and animated in code (stride, swinging coat strips, head turning toward sounds, hook, handbell, dripping water) until the real rig exists.
- `GameInput`: keyboard, mouse and gamepad in one place.
- `GameSettings`: difficulty table from the design doc plus volume, brightness, look sensitivity and the accessibility toggles.
- `NoiseDebugView`: F3 draws each pulse's effective radius (rust if he heard it), his NavMesh path and his state.

Models and textures under `Assets/Resources/Hushwater` are CC0 assets from Poly Haven. Sounds are generated in code (`ProceduralSounds`) until the FMOD banks exist.
