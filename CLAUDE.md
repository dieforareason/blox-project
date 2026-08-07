# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## The code is not in this repo

This git repo is intentionally empty. The whole project lives inside a **Roblox place file** and is edited live through the **Roblox Studio MCP server** (`mcp__Roblox_Studio__*`). There is nothing here to build, lint, or test from a shell — no npm, no Rojo, no `.luau` files on disk.

- Place: **Neyshi BAR**, `placeId 121896102770274` (published)
- **Roblox Studio must be open with the place loaded** or every MCP call fails.
- If a call reports the Studio session disconnected, call `list_roblox_studios`. The session ID changes whenever Studio restarts; the tool re-selects automatically when only one instance is open.

Ask before adding a Rojo/filesystem workflow — the owner explicitly chose "Studio only" so edits appear live without extra tooling.

## Working loop

Everything goes through `execute_luau`, which takes a `datamodel_type`:

| Mode | When | Persists? |
|---|---|---|
| `Edit` | building, editing script `.Source`, moving parts | **yes** — saved into the place |
| `Server` / `Client` | inspecting or driving a running playtest | **no** — discarded on stop |

**The single biggest trap:** `datamodel_type: "Edit"` errors with *"Edit datamodel is not available in Play mode"* while a playtest is running, and any change made in Play mode is thrown away on stop. Always `start_stop_play(false)` before editing, then start play again to test.

Scripts are edited by assigning `.Source`. For small changes prefer an exact-string splice over pattern matching — `string.find(src, needle, 1, true)` then slice — because Lua patterns need `(`, `)`, `.`, `-` escaped and silently no-op when they miss. Always report which splices hit so a miss isn't mistaken for success.

### Verifying

There is no test suite. Verification is done by driving the live game:

- `start_stop_play(true)` → `get_console_output` (empty means no errors)
- Fire remotes from the `Client` datamodel to exercise real code paths end to end
- `screen_capture` with `camera_position` / `look_at_position` for visual checks (Edit mode only; in Play it captures the current view)
- `Workspace:Raycast` / `Workspace:Spherecast` grids to prove geometric properties rather than eyeballing them

`user_mouse_input` accepts an `instance_path`, which is far more reliable than screen coordinates — the screenshot resolution does not map 1:1 to input space.

## Architecture

**The server owns all state; clients only ask.** This is the load-bearing decision. The `Sound` instance lives in `Workspace` and is played by the server, so every player hears the same track at the same position, and the admin jukebox lock is real rather than cosmetic.

```
ServerScriptService/
  PubServer          Script  — bootstrap; requires MusicService and AdminService, calls .Start()
  MusicService       Module  — jukebox: playback, playlist CRUD, persistence, custom audio IDs
  NoGear             Script  — strips any BackpackItem (gear) from players
  NoDamage           Script  — makes everyone unkillable
  EmoteService       Module  — dance/emote playback, server-side so the rank gate is real
  Admin/
    AdminConfig      Module  — role data + permission table. SERVER ONLY, never replicated
    RoleService      Module  — rank resolution, runtime grants, bans, persistence
    AdminService     Module  — validates and dispatches every admin command

ReplicatedStorage/
  PubRemotes/                — see contract below
  PubModules/DefaultPlaylist — SEED ONLY, not the live playlist
  PubModules/EmoteCatalog    — 241 dances + 62 emotes, PRUNED to what actually loads

StarterPlayer/StarterPlayerScripts/
  PubClient          Local   — now-playing HUD, volume, jukebox picker
  PubAdminClient     Local   — staff panel (tabs built from the server's capability map)
  PubNameplates      Local   — overhead name + animated role title, from a Player attribute
  PubDisco           Local   — dance floor + ball animation, from a DanceFloor attribute
  PubEmotes          Local   — DANCE/EMOTE toggles + searchable picker, bottom-left

Workspace/Bar/
  Structure  walls, floor, ceiling, beams    Counter  bar, shelves, 88 bottles, stools
  Seating    booths, pub tables              Props    Fireplace, Jukebox
  Lights     15 pendants                     Door     sealed double doors
  DanceFloor 96 tiles, trim, disco ball

ServerStorage/BottleTemplates/  5 AI-generated MeshParts, cloned onto the shelves
```

### Two invariants worth preserving

**1. Event wiring lives inside `Start()`, behind a `started` guard.** Registering connections at module require-time means a second `require` from any other context duplicates handlers and clobbers `OnServerInvoke`. This has already bitten once.

**2. Rank checks run per-call, not per-session.** `RoleService.Can(player, command, isSelf)` is re-evaluated inside the dispatch loop for every command. Hiding a GUI grants nothing — any client can fire any remote it can see. The UserId tables never leave the server; a client only ever learns booleans about *itself* via `GetRoleInfo`.

**3. Anything targeting another player needs a strictly greater rank.** `RoleService.OutranksTarget` uses `>`, not `>=`, so equal ranks can never kick, freeze, demote or ban each other. Grants are bounded the same way — you cannot hand out a role at or above your own, and `God` is not grantable at runtime at all.

### Roles

`God 100 · Admin 80 · Friend 60 · VIP 40 · Visitor 0`. Rank is the only currency; `AdminConfig.Permissions` maps each command to a threshold, either a plain number or `{self = n, other = n}` when acting on yourself is a lower bar than acting on somebody else. Adding a command means one table entry, not a new `if`.

Roles come from the `AdminConfig` UserId lists plus runtime grants persisted in DataStore `PubRoles` (key `Grants`, and `Bans` for the ban list). A config-derived role cannot be revoked in game — the command says so rather than silently failing.

Each player's role is published as the replicated attributes `PubRole` and `PubRank`, which is how `PubNameplates` and the panel's roster learn it with no extra remote and no polling. **This makes roles public by design** — an overhead title is visible to everyone regardless.

### Remote contract

| Remote | Direction | Notes |
|---|---|---|
| `GetMusicState` (RF) | C→S | now-playing state |
| `GetPlaylist` (RF) | C→S | live track list |
| `GetAdminStatus` (RF) | C→S | boolean, about the caller only. Legacy; prefer `GetRoleInfo` |
| `GetRoleInfo` (RF) | C→S | `{role, rank, can}` about the caller only |
| `MusicState` (RE) | S→all | broadcast on any playback change |
| `PlaylistChanged` (RE) | S→all | broadcast when tracks are added/deleted |
| `OpenJukebox` (RE) | S→one | ProximityPrompt fired; open the picker |
| `RequestMusic` (RE) | C→S | multiplexed: `play` `skip` `stop` `custom` `add` `delete` `reset` |
| `RunAdminCommand` (RE) | C→S | admin panel commands |
| `RequestEmote` (RE) | C→S | `play` (animation id) / `stop` |
| `AdminFeedback` / `AudioResult` (RE) | S→one | toast text / ID-validation result |

`RequestMusic` carries actions at several ranks, each a knob in `AdminConfig.Music`: `play`/`skip` are open to everyone, `stop` and `delete` are Admin, `custom` is VIP+, `add` is Friend+, and `reset` is God only. Curation actions **skip the general cooldown**, so staff can prune several tracks without fighting the rate limit.

`AdminConfig.Music.stop` is `80` rather than `0` on purpose: it was staff-only before the role refactor, and opening it would let any visitor silence the room for everybody.

Room-wide music knobs sit in `Permissions`, not `Music`, because they arrive over `RunAdminCommand`: `music_skip`/`music_resume` are `0`, and `music_stop`, `music_lock` and `music_speed` are all `80` — Admin and God only. `music_speed` is grouped with them rather than with the per-player buffs for the same reason `stop` is staff-only: there is one `Sound`, so retuning it changes the room for everybody at once.

### The playlist is data, not code

The live track list is loaded from a DataStore (`PubJukebox` / key `Playlist`) and seeded from `DefaultPlaylist` **only on a server that has never saved**. Editing `DefaultPlaylist` does not change a jukebox that already has saved state — use the in-game Reset button for that.

Tracks are tracked by **asset Id, not list position**. Deleting a track shifts every index after it, so the server re-locates the currently playing song by Id after a splice. Do not reintroduce index-based identity here.

DataStore writes fail in Studio unless **Game Settings ▸ Security ▸ Enable Studio Access to API Services** is on. All calls are `pcall`-wrapped and degrade to session-only, so this looks like "edits reset every playtest" rather than an error.

### Audio validation

Any pasted audio ID is validated server-side before the live Sound is touched: `GetProductInfo` (exists, `AssetTypeId == 3`) then `PreloadAsync` on a throwaway probe Sound (actually loads *in this experience*). The second check is the one that matters — most Roblox audio is private to its uploader since 2022, so an ID that exists will still refuse to play.

### Emotes go through the server on purpose

`PubEmotes` gives every player DANCE / EMOTE toggles bottom-left (above the music HUD) opening a searchable picker. The catalog is a replicated module, so **the menu needs no remote to populate** — but playback does, via `RequestEmote`.

That is a deliberate exception to the no-new-remotes habit. An animation played on the client's own Animator replicates to everyone for free and would need no remote at all — but **the client owns that Animator**, so `Permissions.emote` could never be refused and would be pure decoration, exactly the failure this file warns about elsewhere. A knob that cannot be enforced is worse than no knob. The round trip is unnoticeable for an emote. `EmoteService` also keeps its own allow-set built from the catalog, so `play` cannot be pointed at an arbitrary asset id.

Tracks are `AnimationPriority.Action` (so they override idle/walk rather than blending into a mess) and `Looped` (so poses hold and dances repeat).

**Walking deliberately does NOT cancel an emote.** This is a bar with a dance floor and people want to move around while dancing. Only **jumping**, the STOP button, or picking another emote ends one. An earlier version cancelled on `MoveDirection` and it was removed on purpose — do not reintroduce it without asking.

The jump check is **authoritative**: it scans the Animator for an Action-priority track rather than trusting a local `playing` flag, because a flag desyncs the instant an emote starts by any route other than the menu.

The picker renders **only filtered matches, capped at `MAX_ROWS`**. 241 buttons with visibility toggling scrolls badly; search is the real navigation.

### UI is built in code

None of the GUI exists in `StarterGui`. `PubClient` and `PubAdminClient` construct it at runtime, so **it is invisible in the Explorer until you press Play**, and editing it there is discarded. To change the UI, edit the LocalScript.

### The dance floor animates on the client

The southern bay holds a 24 × 16 raised tile floor (96 parts) under a disco ball. The server owns **exactly two attributes** on `Workspace.Bar.DanceFloor`: `DiscoOn` (bool) and `DiscoMode` (1–3). Every client watches them with `GetAttributeChangedSignal` and runs the whole animation locally in `PubDisco`, so **nothing crosses the wire per frame** — and a late joiner reads current state off the attributes with no remote and no polling, the same trick `PubRole`/`PubRank` use. The disco added **no new remote**.

`DiscoOn` is forced to `false` on boot; `DiscoMode` is **not** — a saved mode is a staff preference and is kept, only repaired if invalid.

Contrast `setParty`, which drives bulb colours from the server at ~12fps and therefore replicates every change. That is the older pattern; prefer the attribute one for anything purely visual.

`PubDisco` uses **`Heartbeat`, not `RenderStepped`**. `PubNameplates` genuinely needs `RenderStepped` — it orients plates toward the camera and must run before the frame is drawn. Recolouring parts has no such requirement, and `RenderStepped` sits directly in the render path. (`RenderStepped` also does not tick at all under MCP-driven playtests, so a `Heartbeat` loop is the verifiable one.)

**Three floor modes**, picked on the Venue tab and carried by `DiscoMode`. They are visually distinct in a way that is worth preserving — the measured signature of each is how to tell a regression:

| # | Mode | How it works | Distinct colours | Lit tiles | Mean neighbour Δ |
|---|---|---|---|---|---|
| 1 | `WAVE` | `sin()` keyed to tile position — neighbours move together, so bands sweep across | 19 | 23–40 | **0.037** (banded) |
| 2 | `SPARKLE` | random individual tiles struck and decayed independently | 50–60 | 6–8 | **0.113** (independent) |
| 3 | `PULSE` | whole floor one colour, jumping to a new hue on each beat | **1** | 96 | **0.000** (uniform) |

`SPARKLE` strikes `rate` tiles per update, `rate` scaling `STRIKE_IDLE` → `STRIKE_PEAK` with the beat, so roughly `rate × TILE_FADE` are lit at once. A fractional accumulator carries the remainder between frames, so the rate holds regardless of framerate.

`PULSE` detects beats with **hysteresis** (`BEAT_TRIGGER` up, `BEAT_RELEASE` down) so one beat fires one colour change rather than a burst, and each new hue lands `HUE_JUMP_MIN`–`HUE_JUMP_MAX` away from the last so consecutive beats never look like the same colour. With the jukebox stopped it advances on `IDLE_HUE_EVERY` instead.

Switching mode clears per-tile state — otherwise `SPARKLE`'s half-faded tiles linger under `WAVE`.

Loudness (read locally from `Sound.PlaybackLoudness`) idles around 9–13 and only spikes to ~200, so it drives the *rate*, never the brightness directly — keying brightness to it left the floor near-black through every quiet passage. Unlit tiles hold `TILE_IDLE_V` rather than going to black.

**One hue drives everything.** Whichever hue the active mode is showing (`baseHue` for `WAVE`/`SPARKLE`, `pulseHue` for `PULSE`) is also given to the ball, so the room always reads as one palette. The ball is `Neon` at saturation **0.85 while lit — matching the tiles**, reverting to its resting `Foil` on toggle-off. Do not lower that saturation: Neon blows anything softer out to white, which is how the ball first read as a plain white orb.

**The ball's `PointLight` halo takes the ball's hue exactly; only the `SpotLight` beams fan around the wheel.** Treating all six lights as one list gave the halo an arbitrary offset and made the ball read as a different colour from the floor it was lighting. Beams are sorted by name before the fan is applied, because `GetChildren()` order is not guaranteed and the offsets would otherwise shift between sessions.

Tiles sit at y 0.02–0.22, not flush at y=0 — see the coplanar z-fighting note below.

## Config knobs

| Where | Setting | Current |
|---|---|---|
| `MusicService` | `DEFAULT_PLAYBACK_SPEED` | `0.5` — boot value; staff retune live |
| | `MIN_PLAYBACK_SPEED` / `MAX_PLAYBACK_SPEED` | `0.25` / `2.0` |
| | `REQUEST_COOLDOWN` / `CUSTOM_COOLDOWN` | `1.0s` / `5.0s` |
| | `MAX_TRACKS` | `40` |
| `AdminConfig` | `GodIds` | `8880830821` |
| | `AdminIds` / `FriendIds` / `VipIds` | all empty |
| | `AllowPlaceOwner` | `true` |
| | `StudioRole` | `"God"` |
| | `Music.custom` / `Music.reset` | `40` (VIP+) / `100` (God) |
| | `Permissions.party` / `disco` / `disco_mode` | `60` each (Friend+) |
| | `Permissions.emote` | `0` — everyone. Real, not cosmetic: playback is server-side |
| `EmoteService` | `COOLDOWN` | `0.35s` |
| `PubEmotes` | `MAX_ROWS` | `80` rendered matches; search narrows |
| `AdminService` | `DISCO_DIMS_HOUSE` | `true` — disco on drops house lights to `low`, off restores `normal` |
| `PubDisco` | `UPDATE_HZ` / `BALL_DEG_PER_SEC` | `30` / `36` |
| | `LOUDNESS_FLOOR` / `PEAK_DECAY` | `12` / `0.3` — measured idle baseline, adaptive peak |
| | `DEFAULT_MODE` | `2` (Sparkle) — used when `DiscoMode` is missing or invalid |
| | `STRIKE_IDLE` / `STRIKE_PEAK` | `6` / `34` tiles per second — **Sparkle's density knob** |
| | `TILE_FADE` / `TILE_IDLE_V` | `0.45s` / `0.10` |
| | `HUE_DRIFT` / `TILE_HUE_SPREAD` | `0.05`/sec / `±0.12` |
| | `BEAT_TRIGGER` / `BEAT_RELEASE` | `0.35` / `0.15` — Pulse's beat hysteresis |
| | `PULSE_FADE` / `PULSE_BASE_V` | `0.35s` / `0.55` |
| | `HUE_JUMP_MIN` / `HUE_JUMP_MAX` | `0.18` / `0.55` — how far Pulse jumps per beat |
| `PubNameplates` | `SHOW_VISITOR_ROLE` | `false` — name still shows, title line does not |
| `NoDamage` | `ENABLED` | `true` |

`StudioRole` is **authoritative in Studio, not a floor** — it replaces the config-derived rank rather than max-ing with it. That is deliberate: the owner is God via both `GodIds` and `AllowPlaceOwner`, so a max() would make the knob useless for the one person most likely to use it. Set it to `"VIP"` or `"Friend"` to genuinely test that tier, or `nil` to fall back to the lists. `IsStudio()` is false on a live server, so it cannot leak.

`DEFAULT_PLAYBACK_SPEED` is applied in `Start()` and is authoritative at boot — the script overwrites whatever the Sound instance holds in Edit mode, so keep the two in sync to avoid confusion (both now read `0.5`).

Playback speed is **live and session-scoped**. Admin and God can retune it from the panel's Music tab; `Music.SetPlaybackSpeed` clamps to `[0.25, 2.0]` server-side and broadcasts, so every client hears the same thing and a second staff panel updates without polling. It is deliberately **not persisted** — a server restart is always a way back to a known-good value. `Music.GetState()` carries `speed`, `speedMin` and `speedMax` so the client never duplicates the bounds.

## Design constraints already decided

- **The building is sealed.** No exit, no Baseplate, no outside world. Re-verified after the southward expansion with **3,354 raycasts and 560 character-sized shapecasts, zero escapes**. If you add geometry to the envelope, re-run that check.
- **Interior is 60 × 60 × 16 studs**: X −30..30, Z −40..20, floor top y=0, ceiling underside y=16, beams hanging to y=14.8. It was 60 × 40 until the dance floor went in; the south wall moved from Z −20.5 to Z −40.5 and the whole door assembly moved with it.
- **Nobody can be hurt.** `NoGear` deletes weapons; `NoDamage` restores health and defuses `Explosion` instances (rocket-style gear kills by blast and joint destruction, not `TakeDamage`). A consequence: the admin panel's HEAL and GODMODE buttons are no-ops.
- Tools tagged **`AllowedTool`** (CollectionService) survive `NoGear` — use this for any intentional item.
- Since the room has no windows, `Lighting.ClockTime` has no visible effect. The Venue tab drives interior brightness (`houselights`) instead; the `time` command still exists but is unwired.

## Gotchas learned the hard way

- **Cylinder parts extend along local X.** A vertical cylinder needs `Size = (height, diameter, diameter)` plus `Orientation = (0, 0, 90)`. Getting this wrong produces parts that look plausible from one angle.
- **Rotated cylinders make bad Seats.** A `Seat`'s sit direction follows its local +Y; roll it 90° and players sit sideways. Use an unrotated invisible block `Seat` with a decorative cylinder under it.
- **Parts do not subtract.** A dark box behind a solid block is not a recess. The fireplace opening is built from separate columns and a header.
- **Never name an instance `Remove`, `Destroy`, `Clone`, `Parent`, or `Name`.** Indexing resolves the method first, so the child becomes unreachable by name.
- **`UIListLayout.SortOrder` defaults to `Name`**, not `LayoutOrder`. Naming previously-anonymous buttons silently re-sorted the admin tabs alphabetically.
- **Roblox never draws your own overhead nameplate for you.** You see other players' names, never your own — so a custom plate is the only way to see your own name. `PubNameplates` therefore sets `Humanoid.DisplayDistanceType = None` on each character it adorns and draws the display name itself; leaving the built-in one on would double up for every viewer *except* the player concerned.
- **`SurfaceGui.Face`**: Roblox's "Front" is −Z. A sign read from inside the room (+Z side) needs `Back`.
- **Coplanar surfaces z-fight.** The pub floor sat exactly on the Baseplate top at y=0. The dance floor tiles are deliberately raised 0.02 above the floor top for the same reason — do not "tidy" them down to flush.
- **`party` picks up any pendant you add.** `AdminService.bulbs()` scans `Bar.Lights:GetChildren()` for a child named `Bulb`, so a new pendant joins the hue-cycle for free — and anything else parented there with a `Bulb` gets recoloured whether you meant it or not. That is why `DanceFloor` is a sibling of `Lights`, not a child of it.
- **A third of catalog animation IDs are simply dead — and `LoadAnimation` will never tell you.** Of the 455 ids supplied in `dance-floor-code.txt`, **303 load and 152 do not** (67%). The failures are moderated or deleted assets, *not* an ownership problem: third-party animations from other creators load fine in this place, which was the opposite of the initial guess. Test with **`ContentProvider:PreloadAsync` and its status callback** — it reports `AssetFetchStatus.Failure` outright. `Animator:LoadAnimation` on a dead id neither errors nor returns nil; it hands back a track whose `Length` stays `0` forever, so polling `Length` with a short timeout misreports *live* assets as dead too. Same family as the audio trap above.
- **These are R15 animations and this place is R15** (no `StarterCharacter` override, so Game Settings applies). An R6 rig would play none of them, and the failure looks identical to a dead asset.
- **The mesh generator's moderation rejects alcohol words.** "vodka" and "whiskey" are hard blocks; "gin" and "rum" pass. Describe glassware, never contents — and use `segmentation: "none"` for single props or it splits them into sub-parts.
- **`Humanoid:Move` and `AssemblyLinearVelocity` fight the default control scripts.** For physical collision tests set `PlatformStand = true` first, or prefer shapecasts.
- **`Humanoid.Jump = true` does not produce a jump in MCP-driven playtests** — the state never leaves `Running` and `Humanoid.Jumping` fires zero times, so anything hanging off that event looks broken when it is fine. Use `Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)`, which fires the event exactly as a real player's Space does. This cost a false "jump-cancel is broken" diagnosis once; the giveaway is polling `GetState()` and never seeing `Jumping`/`Freefall`.

## Content policy that shapes this project

- Real-world liquor brands are out (trademark and trade dress). All labels are invented — NORTHFROST, KEEPERS RESERVE, HEAVENFEELS, STUDWOOD, OLD BASEPLATE.
- Roblox `Sound` only accepts `rbxassetid://`. YouTube or any external stream is technically impossible, not merely disallowed.
- Playlist audio comes from Roblox's licensed Creator Store library (DistrokidOfficial / APMOfficial), which is cleared for use in published experiences.
