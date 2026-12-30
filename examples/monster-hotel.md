# Example: Run a Monster Hotel

The idea comes from Run a Monster Hotel, a Roblox game made by the author of this skill. The
request uses the author's own words from the game's notes, joined into one message. The prompt
below is what Rage gave back in a test run, unedited.

## The request

> I'm making a Roblox game where monsters check into your hotel. When a rare monster arrives I
> want a really intricate, fitting and special cutscene cinematic, so that when they arrive, the
> player feels like it's a special moment, that the monster that they got is really unique.

## The prompt

```
**Role:** Senior Roblox developer and real-time cinematics director, experienced in character reveals and Luau.

**Goal:** Build the arrival cutscene for rare monsters in a Roblox game where monsters check into the player's hotel. The player should feel that something special is happening and that the monster they got is one of a kind.

**Context:**
- Roblox Studio, Luau. Players are on phone and PC, so design for a phone screen first.
- Each player runs their own hotel on a shared server.
- You have not seen the game yet. Before building, check how monsters spawn, how rarity is stored, how the hotel entrance is laid out, and how the monsters are rigged. If something is missing, use a clearly labelled placeholder.
- Rare monsters that get a cutscene: [names, with one line on each one's look and personality]
- First one to finish: [name]

**Requirements:**
1. Trigger: the server decides which monster arrives and how rare it is. When it is rare, the server tells only the hotel owner's client to play the cutscene, using a RemoteEvent. Other players keep control of their cameras. If two rare monsters arrive close together, play them one after the other.
2. Intricate: direct it as a multi-shot in-engine cinematic of about 8 seconds, with camera, animation, lighting, effects and sound all timed to each other:
   - 0.0-1.5 s, omen: close-up on part of the hotel reacting (lights, door, desk bell). The monster is not visible.
   - 1.5-4.0 s, build-up: low angle, slow push-in, backlit silhouette or a single body part in the doorway.
   - 4.0-4.3 s, held breath: near silence, almost no movement.
   - 4.3-6.3 s, reveal: full view of the monster, key light and rim light, effects burst, musical stinger on the exact reveal frame.
   - 6.3-8.0 s, signature moment: the monster's own action, then a held pose. Ease back to the player's camera as it steps up to check in.
3. Fitting: give each monster one theme (element, mood, way of moving) that drives its camera movement, light color, sound and how the hotel reacts. Stage everything as a check-in inside the player's actual hotel, not on a separate stage or a generic full-screen card.
4. Special: make a clear contrast with ordinary arrivals, which keep normal gameplay with no camera takeover. Do not give away which monster it is before the reveal.
5. Unique: each rare monster gets its own entrance action, sound motif and final pose. It must be recognizable from its outline and movement alone. Never reuse one animation with a different glow color.
6. Structure: build one reusable cutscene player with the shared beats above, and keep each monster's shots, timings, animation, colors and sounds in its own data module, so that adding a monster does not mean rewriting code.

**Style and quality bar:** Film-like pacing: tease, pause, payoff. Strong anticipation before each big move and follow-through after it. Eased camera moves, no abrupt starts or stops. One strong, memorable trait per monster beats many effects at once.

**Constraints:**
- Run the camera on the client with CameraType set to Scriptable and TweenService. Always restore the player's camera and controls afterwards, including if the player dies or the cutscene fails.
- Sync effects and sound to the animation with animation event markers, not guessed delays.
- Preload only the assets this cutscene needs, before it starts. If StreamingEnabled is on, request the area around the entrance first, and still work if it has not fully loaded.
- The monster, its rarity and any reward are decided by the server and never depend on the cutscene finishing.
- No strobing. Never more than 3 flashes in any one second.
- If rare monsters or better luck can be bought with Robux, directly or through a currency bought with Robux, follow Roblox's paid random items policy: show numerical odds before purchase, and block that purchase for players where PolicyService says it is restricted.

**Deliverables:**
- A one-page shot list for the first monster: time, camera, animation, light, effects, sound.
- The reusable cutscene player, the server trigger, and the data module format.
- One finished cutscene for the first monster, using labelled placeholders for any missing animation or sound.
- Short steps for adding the next monster.

**Done when:**
- A test command can trigger the cutscene for a chosen monster.
- It plays start to finish on a phone and a PC, aiming for 60 FPS, with the whole monster in frame at the reveal.
- Camera and controls return correctly every time, including after a death or a second arrival during the cutscene.
- Only the hotel owner's camera is affected.
- With color and effects turned off, the monster is still recognizable by its outline and entrance action.
```

Rage also listed what it had assumed. For example, the 8 seconds is its own starting point to
playtest, not an industry standard.
