# SCARY GORILLA VR  — "Be the Monster" (Quest / Gorilla-Tag-style)

Unity project source for a Gorilla Tag–style VR horror game. Up to **20 players per server**, public + private rooms,
random monster every round, 5-minute rounds, gore, scary music, spectator screen, huge dark map.
**Everything is built from code at runtime** — you only need to set up the project once.

> Honest note: this code was written without being able to open Unity or a headset, so it has NOT been compiled or
> play-tested. Expect to fix a few small errors on first import. Copy any red console error to me and I'll fix it.

## 1. Requirements
* Unity **2022.3 LTS** with Android Build Support (IL2CPP, OpenJDK, SDK/NDK)
* Meta Quest 2 / 3 / Pro, Developer Mode on
* Free Photon account → https://dashboard.photonengine.com (make a **PUN** app, copy the App Id)
  * Free plan = 20 concurrent users total across ALL rooms. One full 20-player room uses all of it. Buy a bigger plan to go public.

## 2. One-time setup (≈10 minutes)
1. New Unity project (3D / URP template recommended for Quest). Copy this project's `Assets/` folder into it.
2. Asset Store / Package Manager → import **"PUN 2 - FREE"** (Photon). Paste your App Id in the Photon wizard (it opens automatically).
3. `Window > TextMeshPro > Import TMP Essential Resources`.
4. `Edit > Project Settings > XR Plug-in Management` → Android tab → tick **OpenXR**, then add the **Oculus Touch Controller Profile**.
5. Menu **Scary Gorilla > 1 - Setup Project (run once)**. It creates the scene, adds shaders, and sets Android/IL2CPP/ARM64 settings.
6. `File > Build Settings > Android > Switch Platform`, plug in your Quest, **Build And Run**.
   (You can also press Play with Quest Link / Air Link to test in the editor.)

## 3. How it plays
* You spawn in a walled stone courtyard (lobby) at the south edge of the map.
* **Computer** (right side of the courtyard): poke the keys with your hands.
  * `PUBLIC` joins/creates a random public server. `PRIVATE` joins the room code you typed (letters/numbers, up to 8).
  * `NAME` toggles name typing (press again to save), `GORE` cycles OFF / LIGHT / FULL, `LEAVE` leaves the room.
* Need 2+ players. 15 s intermission → **a random player becomes the monster** (never the same one twice in a row).
* Survivors get teleported around the map, monster is teleported to the ritual circle at the giant hollow tree and is
  frozen for 12 s so people can run. Monster is **1.8x bigger** (reach and speed scale with it).
* Round = 5:00. It ends early when **every survivor is dead** (monster wins) or time runs out (survivors win).
* Dead players are sent back to spawn (ghosted) and can watch living players on the **big spectator screen**.
* After the round everyone returns to the lobby, normal size, and a new monster is picked.

### Monster controls
| Action | How |
|---|---|
| **Stab** | Swing your **left-hand spike** through a survivor |
| **Chop** | Swing your **right claw hand** fast through a survivor |
| **Pick up** | Hold **right grip** near a survivor — carry them around, release to fling |
| **Crush head** | While holding someone: **right trigger** |
| **Rip apart** | While holding someone: **A** |
| **Scary music** | **B** toggles creepy music for everybody (heartbeat also speeds up for survivors when you're near) |

### Movement (everyone)
Gorilla Tag style: touch walls / ground / trees with your hands and push — release to launch yourself. No thumbstick needed.

## 4. What's in the box
* `Assets/Resources/Textures` — your three sketches converted to transparent game textures
  (`PlayerFace` = the stitched X-eyed Player 1 face, `MonsterHead` = the wraith head, plus poster versions).
* `Assets/Resources/Audio` — generated horror music loop, heartbeat, stab / chop / crush / rip / roar sounds.
* `Assets/Scripts` — all game code (movement, avatars, networking, rounds, combat, gore, map, computer).

## 5. Models — what they really are
There are no rigged 3D meshes (I can't sculpt those from sketches here). Models are built in code from simple shapes and
your drawings:
* **Survivor (Player 1):** burlap head with your stitched X-eyes face on it, patchwork body with pocket, puffy mitt hands, floppy legs.
* **Monster:** tall black wraith with your sketch's head/mouth, glowing eyes, ~36 flowing hair-strands for the cloak, long thin arms,
  **big bone spike on the left hand**, clawed right hand.
Want proper models later? Make them in Blender, then swap them in `AvatarVisual` (Assets/Scripts/Avatar.cs).

## 6. The map
Procedurally generated, identical for every player (fixed seed), ~680 m wide, ringed by tall cliffs, fog, moonlight, flickering lanterns:
giant hollow tree (climbable limbs) with the monster's ritual circle, ~620 dead trees, graveyard with crypts, ruined cathedral,
3-floor haunted mansion with tower, floating bone-island parkour tower, 22 ruined houses, 140 boulders.
Tweak size/density at the top of `Map.cs` (`R`, loop counts) — lower them if Quest FPS drops.

## 7. Known limits / next steps
* Free Photon = 20 CCU (see above).
* No anti-cheat (monster client decides hits). Fine for friends/private games.
* Gore is stylised blood particles, splats and chunky gibs, scaled by the in-game GORE setting. Keep it LIGHT/OFF if you publish to the Meta store (age rating).
* Meta Store release needs more work (age rating, privacy policy, safe-zone reporting etc.).
* Horned creature (your first drawing) is included as `HornedSketch.png` and not used yet — easy to add as a second monster skin.
