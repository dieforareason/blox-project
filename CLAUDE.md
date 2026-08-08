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
    AdminService     Module  — validates and dispatches every admin command; owns the /re /res /rejoin chat commands

ReplicatedStorage/
  PubRemotes/                — see contract below
  PubModules/DefaultPlaylist — SEED ONLY, not the live playlist
  PubModules/EmoteCatalog    — 241 dances + 62 emotes, PRUNED to what actually loads

StarterPlayer/StarterPlayerScripts/
  PubClient          Local   — jukebox panel (now-playing, tracks, audio ID, volume); owns the left HUD rail
  PubAdminClient     Local   — staff panel (tabs built from the server's capability map)
  PubNameplates      Local   — overhead name + animated role title, from a Player attribute
  PubDisco           Local   — dance floor + ball animation, from a DanceFloor attribute
  PubEmotes          Local   — dancer-glyph rail button → DANCE / EMOTE / FAVORITES picker

Workspace/Bar/
  Structure  walls, floor, ceiling, beams    Counter  bar, shelves, 88 bottles, stools
  Seating    booths, pub tables              Props    Fireplace, Jukebox
  Lights     15 pendants                     Door     frame + plaque only — the gate is OPEN
  DanceFloor 96 tiles, trim, disco ball
  Gallery/   south room, through the gate
    Structure  floor, ceiling, 3 walls, wainscot   Art     8 framed empty canvases + picture lights
    Lights     9 downlights (NOT Bar.Lights)       Props   BookCabinet, GrandPiano, PianoBench
    SoundEmitter  own looped ambience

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

Those attributes live on the `Player`, so they **survive a respawn untouched**. That is worth remembering when a title goes missing: the rank is server-side and re-checked per call, so *admin commands still working while the title has vanished* is not a contradiction — it localises the fault to `PubNameplates`, never to `RoleService`. That is exactly how the respawn bug in the gotchas below was diagnosed.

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
| `RequestEmote` (RE) | C→S | `play` (animation id) / `stop` / `fav` / `unfav` |
| `AdminFeedback` / `AudioResult` (RE) | S→one | toast text / ID-validation result |

`RequestMusic` carries actions at several ranks, each a knob in `AdminConfig.Music`: `play`/`skip` are open to everyone, `stop` and `delete` are Admin, `custom` is VIP+, `add` is Friend+, and `reset` is God only. Curation actions **skip the general cooldown**, so staff can prune several tracks without fighting the rate limit.

`AdminConfig.Music.stop` is `80` rather than `0` on purpose: it was staff-only before the role refactor, and opening it would let any visitor silence the room for everybody.

Room-wide music knobs sit in `Permissions`, not `Music`, because they arrive over `RunAdminCommand`: `music_skip`/`music_resume` are `0`, and `music_stop`, `music_lock` and `music_speed` are all `80` — Admin and God only. `music_speed` is grouped with them rather than with the per-player buffs for the same reason `stop` is staff-only: there is one `Sound`, so retuning it changes the room for everybody at once.

### Chat commands

| Alias | Also | Does |
|---|---|---|
| `/re` | `/refresh` | reload your character **where you are standing** |
| `/res` | `/respawn` | reload your character **back at the SpawnLocation** |
| `/rejoin` | `/rj` | `TeleportAsync` into this same place — a fresh server |

This place runs **`TextChatService`, not the legacy chat**, so `Player.Chatted` is not the mechanism: the commands are `TextChatCommand` instances built at runtime by `AdminService.Start()` into a `PubChatCommands` folder under `TextChatService`, and they replicate to clients from there. The folder is destroyed and rebuilt on start so a reload cannot leave two sets of aliases behind.

**They dispatch through the same `dispatch()` the admin panel remote uses.** That is the point of the refactor that introduced it — a chat command must never become a second way in with a weaker check. The rank test, the outrank test and the cooldown are one implementation, not two that drift.

Each command maps onto an ordinary `Commands` entry and always targets the caller, so the threshold that applies is that command's `self` value — all three are `0`, i.e. everyone. Pointing them at *somebody else* is `80`, because a forced respawn or rejoin is a moderation action. `refresh` deliberately does not escape a freeze: `applyPersistent` re-freezes on `CharacterAdded`.

`TeleportAsync` cannot work in Studio, so `/rejoin` there reports `Request Context Failure` as a toast rather than failing silently. That is expected, not a bug.

Testing these through MCP is awkward: typing into the chat box fails with *"CoreGUI has keyboard focus"*, and `TextChannel:SendAsync` **never returns** under an MCP-driven client. Call it inside `task.spawn` and assert on the *effect* (character replaced, position kept) instead of on its return value.

### The playlist is data, not code

The live track list is loaded from a DataStore (`PubJukebox` / key `Playlist`) and seeded from `DefaultPlaylist` **only on a server that has never saved**. Editing `DefaultPlaylist` does not change a jukebox that already has saved state — use the in-game Reset button for that.

Tracks are tracked by **asset Id, not list position**. Deleting a track shifts every index after it, so the server re-locates the currently playing song by Id after a splice. Do not reintroduce index-based identity here.

DataStore writes fail in Studio unless **Game Settings ▸ Security ▸ Enable Studio Access to API Services** is on. All calls are `pcall`-wrapped and degrade to session-only, so this looks like "edits reset every playtest" rather than an error.

### Audio validation

Any pasted audio ID is validated server-side before the live Sound is touched: `GetProductInfo` (exists, `AssetTypeId == 3`) then `PreloadAsync` on a throwaway probe Sound (actually loads *in this experience*). The second check is the one that matters — most Roblox audio is private to its uploader since 2022, so an ID that exists will still refuse to play.

### Emotes go through the server on purpose

`PubEmotes` gives every player **one launcher button** — slot 1 of the left HUD rail — that opens **one panel** beside it with three tabs, DANCE, EMOTE, FAVORITES, over a shared search box and STOP button. The catalog is a replicated module, so **the menu needs no remote to populate** — but playback does, via `RequestEmote`.

That is a deliberate exception to the no-new-remotes habit. An animation played on the client's own Animator replicates to everyone for free and would need no remote at all — but **the client owns that Animator**, so `Permissions.emote` could never be refused and would be pure decoration, exactly the failure this file warns about elsewhere. A knob that cannot be enforced is worse than no knob. The round trip is unnoticeable for an emote. `EmoteService` also keeps its own allow-set built from the catalog, so `play` cannot be pointed at an arbitrary asset id.

Tracks are `AnimationPriority.Action` (so they override idle/walk rather than blending into a mess) and `Looped` (so poses hold and dances repeat).

**Walking deliberately does NOT cancel an emote.** This is a bar with a dance floor and people want to move around while dancing. Only **jumping**, the STOP button, or picking another emote ends one. An earlier version cancelled on `MoveDirection` and it was removed on purpose — do not reintroduce it without asking.

The jump check is **authoritative**: it scans the Animator for an Action-priority track rather than trusting a local `playing` flag, because a flag desyncs the instant an emote starts by any route other than the menu.

The picker renders **only filtered matches, capped at `MAX_ROWS`**. 241 buttons with visibility toggling scrolls badly; search is the real navigation.

The launcher is a six-frame stick figure whose limbs are held in a `limbs` table, so the whole glyph inverts to dark-on-amber while the panel is open. See **The left HUD rail** below for why it is drawn rather than an image.

### Favorites

Any row in DANCE or EMOTE carries a star; starring is the only thing that fills the FAVORITES tab, which merges both catalogs and sorts by name.

They ride `RequestEmote` (`fav` / `unfav`) rather than a new remote, and come back as the **player attribute `PubEmoteFavs`** — a comma-separated id string — which is the same no-remote, no-polling trick `PubRole`/`PubRank` use, so a rejoining client reads its list straight off the `Player` object. As with roles, this makes favorites technically public; they are bookmarks, so that is fine.

**The client never flips a star locally.** It fires and waits for the attribute to come back. The server rewrites the attribute whether or not the DataStore write succeeds, so the star still lights when persistence is unavailable, and there is no optimistic state to desync. When the attribute changes, only the visible stars are repainted — a full `rebuild()` happens *only* on the FAVORITES tab, where the row set itself changed, so starring something never loses your scroll position.

Persistence is DataStore `PubEmoteFavs`, key `u_<UserId>`, value an array of animation ids, with the same `pcall` degradation as everything else here. Writes are debounced `FAV_SAVE_DELAY` seconds and flushed on `PlayerRemoving`. Loaded ids are **merged** into the live set rather than replacing it, because `GetAsync` yields and a star tapped during that window must not be thrown away. Ids are re-checked against the catalog allow-set on the way in *and* out, so a pruned or moderated animation cannot come back from an old save.

`fav`/`unfav` are deliberately **not** gated on `Permissions.emote` — bookmarking is not playback. The id check still applies.

### UI is built in code

None of the GUI exists in `StarterGui`. `PubClient` and `PubAdminClient` construct it at runtime, so **it is invisible in the Explorer until you press Play**, and editing it there is discarded. To change the UI, edit the LocalScript.

### The left HUD rail

Both launcher buttons live in one vertical strip on the **center-left edge**: the dancer glyph (slot 1, `PubEmotes`) over the music note (slot 2, `PubClient`). Each opens a panel and lights amber-on-dark while its panel is up.

`PubClient` builds the rail — its own `ScreenGui` `PubHudRail` holding a Frame `Rail` — because it always runs, whereas `PubEmotes` returns early for a role without `emote`. `PubEmotes` then parents its button in with `LayoutOrder = 1`. It uses a **timed** `WaitForChild`, falling back to a standalone center-left button, so a `PubClient` that never ran cannot hang the script with no error.

The rail is `AutomaticSize.Y` under an anchor of `(0, 0.5)`, so **it recenters itself for however many buttons actually appear** — a script that opts out leaves one fewer button, not an off-center gap. Its `UIListLayout` needs `SortOrder = LayoutOrder` for the same reason the admin tabs do.

The jukebox button paints from `picker.Visible` rather than a flag of its own, so the ProximityPrompt path and the panel's own X keep it in step.

**Both glyphs are drawn from rotated `Frame`s, never an image.** Every "dance icon" decal id on the Creator Store reports `AssetFetchStatus.Failure` when assigned to `ImageLabel.Image` — decal ids do not resolve for that property here, and inserting one only hands back a `Texture` pointing at the same dead id. Drawn glyphs always render and cannot be moderated away. Plain `Frame`s are not `Active`, so clicks fall through to the button underneath them.

### The south gallery

A second room hangs off the south wall: interior **X −30..30, Z −75..−41**, 60 × 34 studs, ceiling underside at **y = 24**, matching the pub. The venue is now 95 studs north–south.

Canvases are **10 × 7 centred at y = 9.5**, sized for the tall room — at the original 7 × 5 they read as postcards. The side-wall slots (`EastNorth` Z −50, `EastSouth` Z −66, `WestNorth` Z −47, `WestSouth` Z −69) are spaced so the wider frames clear each other, the book cabinet at Z −63.5..−52.5, and the divider corner. Widen them further and they will start colliding.

The gallery's 9 downlights are **flush ceiling fixtures, so they rose with the ceiling** and their output was raised to cover the longer drop (`Brightness` 2.4, `Range` 50) — the opposite call to the pub's pendants, which are hanging lamps and kept their height on longer cords instead.

**The gate was already there.** `Bar.Door.Barrier` was the plug sealing the 8 × 10 doorway and the `Leaf` assemblies were the decorative doors; opening the gate meant deleting them. `Structure.FrameL/R/Top` and `Door.Plaque` stay, so the frame still reads as a doorway. `Bar.Door` now contains **only** `Plaque` — do not "restore" the barrier.

The gallery's north wall is the pub's original **brick** south wall while its other three are concrete. That is deliberate and left alone: it reads as a room added onto the original building.

**The lighting isolation is structural, not a flag.** `Bar.Gallery.Lights` is a *sibling* of `Bar.Lights`, and `AdminService.bulbs()` only scans `Bar.Lights:GetChildren()` for a child named `Bulb`. The gallery's lamps are additionally named **`Lamp`, not `Bulb`**, so even an accidental reparent could not enlist them. Verified: `party` recolours the pub's 15 bulbs and leaves all 9 gallery lamps untouched.

What *cannot* be isolated is `Lighting.Ambient`, which `applyHouseLevel` sets globally — turning the disco on drags it from `26,19,15` to `17,12,9` in the gallery too. Roblox has no per-room lighting. The gallery's own lamps dominate, so it is a dip, not a blackout.

**Audio crosses over on distance, by design.** The jukebox emitter is at `(23, 4, 16)` (min 55 / max 110); the gallery's own `SoundEmitter` sits deep at `(0, 5, −62)` (min 18 / max 42). Measured: at the bar's centre the jukebox is full and the ambience is silent; at the gate the jukebox has just begun to fade and the ambience is at full; at the piano the jukebox is far down its curve. Both share the `PubMusic` `SoundGroup`, so the player's one volume slider governs both.

The track is **Neo-Classical Starlight** (`109752772044190`, DistrokidOfficial), verified with the two-stage check — `GetProductInfo` type 3 *and* `PreloadAsync` Success. `Start()` plays it at boot at `GALLERY_DEFAULT_VOLUME` and is authoritative; staff toggles are **not** persisted, so a restart is always a way back, exactly like `DEFAULT_PLAYBACK_SPEED`.

**The eight canvases are empty on purpose.** Each `Art/<slot>/Canvas` carries a pre-aimed `Decal` named `Art` with an empty `Texture`. Hanging real art is one assignment per slot — `Canvas.Art.Texture = "rbxassetid://<id>"` — with no repositioning, because every canvas is aimed with `CFrame.lookAt`. `CFrame.LookVector` **is** the −Z basis and `Decal` "Front" **is** the −Z face, so all eight use `Face = Front` regardless of which wall they hang on. Probe any id with `PreloadAsync` before committing it; decal ids are exactly as unreliable as the audio and animation ids elsewhere in this file.

### There is no permanent music HUD

The bottom-left now-playing strip is **gone**, and so is the volume slider that sat on it. Everything music-related is in the jukebox panel behind the rail's note button — track list, audio ID field, volume, skip/reset.

The panel's **hint line under the heading carries what the HUD used to show**: the lock state, or `NOW PLAYING: / PAUSED:` with title and artist, or the track count when nothing is playing. That line is not decoration — a track played from a pasted custom ID has **no row in the list to mark**, so it is the only place its title ever appears.

The volume slider is per-player and client-only: it sets the local `SoundGroup` and never changes what anyone else hears, which is why it needs no remote and no rank check and can sit below the staff-only buttons. Nothing about it crosses the wire — contrast `music_speed`, which is Admin-only precisely because there is one `Sound` and retuning it changes the room for everybody.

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
| | `MAX_FAVS` | `60` per player |
| | `FAV_SAVE_DELAY` | `3s` trailing debounce — at most one write per player per window |
| `PubEmotes` | `MAX_ROWS` | `80` rendered matches; search narrows |
| `AdminService` | `DISCO_DIMS_HOUSE` | `true` — disco on drops house lights to `low`, off restores `normal` |
| | `GALLERY_DEFAULT_VOLUME` / `GALLERY_MAX_VOLUME` | `0.35` / `0.8` — boot value, and the ceiling staff can raise to |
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
| | `BUILD_TIMEOUT` | `10s` to wait for a respawned `Head`/`Humanoid` to replicate |
| | `RECONCILE_EVERY` | `3s` sweep rebuilding any live character left without a plate |
| `NoDamage` | `ENABLED` | `true` |
| | `RESPAWN_COOLDOWN` | `2s` — debounces the reset-driven `LoadCharacter` |

`StudioRole` is **authoritative in Studio, not a floor** — it replaces the config-derived rank rather than max-ing with it. That is deliberate: the owner is God via both `GodIds` and `AllowPlaceOwner`, so a max() would make the knob useless for the one person most likely to use it. Set it to `"VIP"` or `"Friend"` to genuinely test that tier, or `nil` to fall back to the lists. `IsStudio()` is false on a live server, so it cannot leak.

`DEFAULT_PLAYBACK_SPEED` is applied in `Start()` and is authoritative at boot — the script overwrites whatever the Sound instance holds in Edit mode, so keep the two in sync to avoid confusion (both now read `0.5`).

Playback speed is **live and session-scoped**. Admin and God can retune it from the panel's Music tab; `Music.SetPlaybackSpeed` clamps to `[0.25, 2.0]` server-side and broadcasts, so every client hears the same thing and a second staff panel updates without polling. It is deliberately **not persisted** — a server restart is always a way back to a known-good value. `Music.GetState()` carries `speed`, `speedMin` and `speedMax` so the client never duplicates the bounds.

## Design constraints already decided

- **The building is sealed.** No exit, no Baseplate, no outside world. The gate to the gallery is an *internal* opening, so the seal proof now covers the **combined** interior — re-verified with **80,556 raycasts and 3,360 character-sized shapecasts, zero escapes**, sampling both rooms and the gate mouth itself. If you add geometry to the envelope, re-run that check.
- **Two rooms, and they are TALL.** **Both ceilings are at y = 24** — pub raised from 16 (beams to y=22.8), gallery from 12. One height throughout the venue. Pub: X −30..30, Z −40..20. Gallery: X −30..30, Z −75..−41. They meet at the Z −40.5 wall through an 8 × 10 gate at X −4..4. The pub was 60 × 40 until the dance floor went in; the south wall moved from Z −20.5 to Z −40.5 and the whole door assembly moved with it.
- **Raising a ceiling is not one edit.** Everything that reaches it moves too: the 5 walls, `DoorHeader` (which must still close the gap above the 10-high gate), the 5 beams, and `Fireplace.Chimney`. Everything that *hangs* from it needs a longer drop instead — see the lighting note below. Hung art has to grow with the room as well, or it reads as postcards. Re-run the seal proof afterwards. **While the two rooms topped out at different heights the strip above the divider was the fragile piece;** now that both are 24 the divider covers the seam by itself and the temporary `WallNorthUpper` filler is gone. Do not reintroduce it unless the heights diverge again.
- **Nobody can be hurt.** `NoGear` deletes weapons; `NoDamage` restores health and defuses `Explosion` instances (rocket-style gear kills by blast and joint destruction, not `TakeDamage`). A consequence: the admin panel's HEAL and GODMODE buttons are no-ops.
- **Because nothing can die, `NoDamage` owns respawning too.** `CharacterAutoLoads` only reloads a character when the old one *dies*, and here nothing ever does — the `Dead` state is disabled and health is restored the instant it drops. So `NoDamage` treats `HealthChanged` reaching **zero as a respawn request** and calls `player:LoadCharacter()` explicitly, debounced by `RESPAWN_COOLDOWN`. Zero is unambiguous: gear is stripped and explosions are defused, so nothing else in the bar moves health at all. **Do not "simplify" that branch back into a plain top-up** — that is precisely the bug it fixes (see the gotcha below).
- Tools tagged **`AllowedTool`** (CollectionService) survive `NoGear` — use this for any intentional item.
- Since the room has no windows, `Lighting.ClockTime` has no visible effect. The Venue tab drives interior brightness (`houselights`) instead; the `time` command still exists but is unwired.

## Gotchas learned the hard way

- **Cylinder parts extend along local X.** A vertical cylinder needs `Size = (height, diameter, diameter)` plus `Orientation = (0, 0, 90)`. Getting this wrong produces parts that look plausible from one angle.
- **Rotated cylinders make bad Seats.** A `Seat`'s sit direction follows its local +Y; roll it 90° and players sit sideways. Use an unrotated invisible block `Seat` with a decorative cylinder under it.
- **Parts do not subtract.** A dark box behind a solid block is not a recess. The fireplace opening is built from separate columns and a header.
- **Never name an instance `Remove`, `Destroy`, `Clone`, `Parent`, or `Name`.** Indexing resolves the method first, so the child becomes unreachable by name.
- **`UIListLayout.SortOrder` defaults to `Name`**, not `LayoutOrder`. Naming previously-anonymous buttons silently re-sorted the admin tabs alphabetically.
- **Roblox never draws your own overhead nameplate for you.** You see other players' names, never your own — so a custom plate is the only way to see your own name. `PubNameplates` therefore sets `Humanoid.DisplayDistanceType = None` on each character it adorns and draws the display name itself; leaving the built-in one on would double up for every viewer *except* the player concerned.
- **Invulnerability silently disables the Reset button, and the player pays for it.** Roblox has exactly one respawn path: a character dies, `CharacterAutoLoads` reloads it. Disable the `Dead` state and restore health, and the ESC-menu Reset becomes a no-op *on the server* — measured directly: `Health = 0` leaves `Died` unfired, health back at 100, state `Running`, character never replaced. The client, meanwhile, has already torn its own character down waiting for a replacement that never arrives, so the player is stranded and has to rejoin. **Any place that blocks death must provide its own `LoadCharacter()`.** The admin panel's RESPAWN button had one all along, so staff could always get out — which is exactly why the bug only ever showed up as an ordinary-player report.
- **Lengthen the drop, do not raise the lamp.** When the ceilings went up 8 studs, moving the pendants with them would have put the bulbs at y 20.3 with `Range` 19 — the floor would have gone dark. Instead only `Cord` was resized (bottom held, top taken to the new ceiling); `Shade`, `Bulb` and every `Brightness` stayed exactly as tuned. The disco ball got the same treatment: `Ball` stays at y 12.5 with all its light ranges intact and a new `Hanger` rod reaches up to the raised beam. **`Range` was then widened 19 → 28 so the beams catch light** — `Range` is safe to touch because the `houselights` presets drive `Brightness` only.
- **When a seal proof "fails", check the sample points before the geometry.** Raising one ceiling and not the other produced 1,346 escapes — every one from a sample point above the *gallery's* 18-stud ceiling, i.e. legitimately outside the sealed volume. With per-room ceiling caps the same geometry proved sealed across 137,592 raycasts and 2,400 shapecasts. A proof that samples outside the volume it is proving tells you nothing.
- **Never capture a distant instance once at UI-build time.** `PubAdminClient` builds the moment `GetRoleInfo` answers, which races both the replication of far-away instances and `AdminService.Start()`. The gallery-music toggle originally did `local ambience = emitter and emitter:FindFirstChild("Ambience")` and connected its listener `if ambience` — so on a miss it silently never connected and the button sat reading OFF while the track played audibly. No error, no warning. **Resolve lazily on each read and retry in a spawned loop.** Same family as the nameplate respawn bug: a one-shot lookup against something that arrives late.
- **`MeshPart.Color` does not tint a mesh that has a baked `TextureID`.** The generated piano was asked for in black lacquer, came back ivory, and every attempt to tint it was silently ignored. To recolour a generated mesh you must clear `TextureID` — which also throws away the detail it was carrying (the piano's keys and gold interior). Decide which you want before generating.
- **`generate_mesh` does not honour the `size` you ask for.** A 15 × 6 × 6 request came back 4.8 × 6.0 × 5.6. Since it returns a *single* MeshPart, resize it by setting `Size` directly — non-uniformly if needed. `Model:ScaleTo` is uniform and would have made a piano nine studs tall. Stretching one axis hard distorts it into a blob, so keep near the generator's own proportions.
- **`script_grep` returns false negatives.** A search for `LoadCharacter` reported "No matches found" while `AdminService` plainly contained one; the identical query found it minutes later. Its line numbers also run offset from `script_read`. **Never conclude something is absent from one negative grep** — confirm with a second query or by reading the file.
- **A character model replicates progressively — never sleep a fixed time and then `FindFirstChild` for one of its parts.** `CharacterAdded` fires as soon as the model appears; `Head` and `Humanoid` arrive separately and, on a live server, routinely later than any constant you would pick. This shipped as a real bug: `PubNameplates` slept `0.2s`, missed `Head`, and returned — leaving **no plate and no retry**, because the only other rebuild trigger is a `PubRole` change and a respawn does not fire one. It was invisible in Studio, where replication is instant. Use `WaitForChild(name, timeout)`, then re-validate `p.Character == character` because you have yielded. The tell for this class of bug is **"broken only in the live game, never in Studio."**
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
