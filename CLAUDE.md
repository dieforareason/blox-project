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
  NoBump             Script  — players pass through each other, and never topple over
  EmoteService       Module  — dance/emote playback, server-side so the rank gate is real
  ScreenService      Module  — the club's LED wall: text, effect, colour, filtering, persistence
  Admin/
    AdminConfig      Module  — role data + permission table. SERVER ONLY, never replicated
    RoleService      Module  — rank resolution, runtime grants, bans, persistence
    TitleService     Module  — cosmetic overhead titles. Carries NO rank; God-only to set
    AdminService     Module  — validates and dispatches every admin command; owns the /re /res /rejoin chat commands

ReplicatedStorage/
  PubRemotes/                — see contract below
  PubModules/DefaultPlaylist — SEED ONLY, not the live playlist
  PubModules/EmoteCatalog    — 241 dances + 62 emotes, PRUNED to what actually loads
  PubModules/BeatReader      — shared loudness→level+beat reader; PubClub and PubScreen only

StarterPlayer/StarterPlayerScripts/
  PubClient          Local   — jukebox panel (now-playing, tracks, audio ID, volume); owns the left HUD rail
  PubAdminClient     Local   — staff panel (tabs built from the server's capability map)
  PubNameplates      Local   — overhead name, animated role title, custom title chip; all from Player attributes
  PubDisco           Local   — dance floor + ball animation, from a DanceFloor attribute
  PubEmotes          Local   — dancer-glyph rail button → DANCE / EMOTE / FAVORITES picker
  PubStage           Local   — live-room lighting rig, from a Rig attribute
  PubClub            Local   — club floor squares + rig, from a Rig attribute
  PubScreen          Local   — club LED wall text animation, from Screen attributes

Workspace/Bar/
  Structure  walls, floor, ceiling, 9 beams   Counter  bar, shelves, 88 bottles, stools
  Seating    booths, pub tables               Props    Fireplace, Jukebox
  Lights     23 pendants                      Door     frame + plaque only — the gate is OPEN
  DanceFloor 96 tiles, trim, disco ball
  LiveRoom/  south room, through the south gate
    Structure  floor, ceiling, 3 walls, wainscot   Stage     deck, stairs, NEYSHI LIVE backdrop
    Lights     9 downlights (NOT Bar.Lights)       Backline  drums, amps, mics, wedges, piano
    Rig        2 trusses, 12 par cans              PA        2 speaker stacks
    Crowd      2 rails, 4 high-tops, 4 gig posters
  Club/      west room, through the west gate — NO Lights folder, by design
    Structure  floor, ceiling, 3 walls, skirt      Floor     70x70 line-square, 80 segments + deck
    Screen     bezel, panel + SurfaceGui, edges    Rig       64x64 ceiling square, cove, 14 battens,
                                                             2 laser projectors x 7 rays (PARKED, off),
    Furniture  DJ booth, 4 banquettes, 6 high tables, service bar, 2 trusses, 12 cans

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

### Custom titles are decoration, not rank

`TitleService` hangs a short line of text and a highlight colour over any player's head. **It carries no authority whatsoever**: `RoleService` never reads it, no entry in `Permissions` consults it, and `CapabilitiesFor` is untouched by it. A titled Visitor is still a Visitor. The only knob is `Permissions.title = 100` — the command that *sets* one is God-only; the title itself grants nothing. Keep it that way, or the panel becomes two competing sources of truth about what a player may do.

It rides the existing `RunAdminCommand` remote as the `title` command (`{userId, text, color}`, or `{userId, clear = true}`) and comes back as the player attributes **`PubTitle`** (string) and **`PubTitleColor`** (Color3) — the same no-remote, no-polling trick `PubRole`/`PubRank` and `PubEmoteFavs` use. **It added no new remote.** Two consequences follow from the attributes living on the `Player` rather than the character: a title survives a respawn, a `/re` and a `/res` untouched, and a client reads someone's current title straight off the `Player` object — which is how the panel's editor opens on the existing value instead of a blank box that would silently overwrite it.

Persistence is DataStore `PubTitles`, key `u_<UserId>`, value `{text, r, g, b}`, with the usual `pcall` degradation to session-only. A title set while the `GetAsync` is still in flight **wins over the loaded one** (`touched[userId]`), the same hazard emote favourites solve by merging: the read yields, and staff work done inside that window is newer than anything on disk.

Text is **filtered server-side** with `FilterStringAsync` + `GetNonChatStringForBroadcastAsync`, exactly as `announce` is — it is author-written text that everybody in the room can read. It is also stripped of control characters and cut to `MAX_LEN` **on a UTF-8 character boundary**, because `sub()` through the middle of a codepoint renders as a broken glyph.

The plate draws it as a **filled pill that hugs its own text** (`AutomaticSize.X`), in a chip slot the plate **reserves at all times** — so `PubNameplates` is now three slots and 72px tall (chip 0..20, role 22..41, name 41..63) for a titled God and an untitled Visitor alike. Reserving it unconditionally is the point: granting or clearing a title never moves anybody's name. The chip drops into the role line's slot when there is no role to sit above, so a titled Visitor gets a pill tight over their name instead of one floating above an empty gap.

An earlier version hung the chip *above* the plate at a negative Y to avoid growing it. That silently draws nothing — see the `BillboardGui` clipping gotcha below.

The pill's `BackgroundColor3` stays **white** and a `UIGradient` carries the colour, so the shimmer reads as a highlight sweeping across it. Tinting a coloured background *with* a coloured gradient multiplies the two and comes out muddy. Text colour is chosen from the chip's luminance (ink on pale, cream on deep), so a title in navy is still readable.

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
| `RunAdminCommand` (RE) | C→S | admin panel commands, including `title`, `club`, `club_mode` and `screen` — no separate remote for any of them |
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

The live track list is loaded from a DataStore (`PubJukebox` / key `Playlist`) and seeded from `DefaultPlaylist` **only on a server that has never saved**. Editing `DefaultPlaylist` does not change a jukebox that already has saved state — use the in-game Reset button for that. Studio never has saved state (DataStore access is off), so a seed edit shows up immediately in a playtest and **not** on the published server until somebody hits Reset. That asymmetry is the thing to say out loud when handing over a playlist change.

The seed is **4 lofi then 4 club**, which is the venue's own arc — bar first, dance floor second — not an arbitrary order. Every Id in it was put through the same two checks `MusicService` runs on a pasted custom Id before it went in; see **Audio validation** below for why the second one is the one that matters.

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

### The live room

The south room **was a gallery** — eight deliberately empty canvases, a book cabinet and a 3×-oversized piano in a beige box. It read as exactly that: nothing to do, nothing to look at. It is now a live-music room.

Interior **X −30..30, Z −89..−41**, 60 × 48 studs, ceiling underside at **y = 24**, matching the pub. The venue is 109 studs north–south. The south wall moved out **14 studs** from Z −75.5 to Z −89.5, and *that new strip is the stage* — so the whole original gallery footprint survives as crowd space instead of being eaten by the platform.

**The gate is 16 wide, not 8.** Widening it is what puts the stage in view from the pub's dance floor, and it is a seven-part edit rather than one: `WallSouthA`/`B` (27 → 23 wide, recentred at X ∓19.5), `DoorHeader` (8 → 16), `FrameL`/`R` (X ∓4.4 → ∓8.4), `FrameTop` (9.6 → 17.6), `WainSA`/`SB` on the pub side and `WainNA`/`NB` on the live-room side. `Bar.Door` still contains **only** `Plaque` — do not "restore" the barrier.

The live room's north wall is the pub's original **brick** south wall while its other three are concrete. That is deliberate and left alone: it reads as a room added onto the original building.

`Stage/Deck` tops out at **y = 3**, X −16..16, Z −89..−75, with two 3-rise stairs at X ±11 and the `NEYSHI LIVE` backdrop on the south wall (`SurfaceGui`, `Face = Back`, because the room is on the wall's +Z side). `Backline` holds the drum kit — its `Seat` stool turned 180°, since an unrotated Seat faces −Z and the drummer has to face the room — plus amp stacks, three mic stands, two monitor wedges and the piano.

**The piano was resized, not rebuilt.** The generated mesh came back **10.70 × 13.52 × 12.58**, roughly 3× life size, which is most of why the gallery looked wrong; `body_geom.Size` is now assigned a uniform **0.40** of that. Do not try to recolour it — the baked `TextureID` is what carries the keys and the gold interior.

**The rig follows the disco floor's contract exactly.** `Bar.LiveRoom.Rig` carries **`StageOn`** (bool, forced false on boot) and **`StageMode`** (1–3, repaired only when invalid), and `PubStage` animates it client-side on `Heartbeat`, so nothing crosses the wire per frame and a late joiner reads current state straight off the attributes. It added **no new remote**.

`PubStage` is a **separate script, not a branch inside `PubDisco`**. That loop is gated on `DiscoOn` alone and is carefully tuned; folding a second rig in would mean restructuring its connect/disconnect around `discoOn or stageOn`. The price is the beat reader existing twice — lift it into a shared `PubModules/BeatReader` only if that ever actually bites.

| # | Mode | How it works |
|---|---|---|
| 1 | `WASH` | every can on one drifting hue, swelling with the music |
| 2 | `CHASE` | a lit window sweeps across the room, faster on the beat |
| 3 | `SLAM` | every can jumps to a new hue on each beat, same hysteresis as `PULSE` |

`CHASE` sweeps in **normalised world X, not slot order**, so the front truss and the back truss light together at the same point across the room rather than the back four chasing along after the front eight.

**The look is carried by Neon geometry, not by lights — this is the load-bearing discovery.** Twelve `SpotLight`s aimed at one deck exceeded what Roblox will actually render: with three enabled the room was measurably *brighter* than with all twelve. So every can drives a Neon `Beam` shaft and a `Pool` disc laid flat on whatever it hits, and only the **front eight** keep a real light at all. Beam and pool transparency must stay high (`0.975 → 0.90` and `0.955 → 0.85`): Neon ignores scene lighting and `Lighting` carries a `BloomEffect`, so a beam at 0.6 renders as a solid coloured slab rather than a shaft of light. Both are `CanQuery = false`, so they cannot be picked up by the seal proof or by the raycasts that verify the rig's own aim.

Every lens is named **`Lamp`, never `Bulb`**, and `Rig` is a *sibling* of `LiveRoom.Lights` — `AdminService.bulbs()` only scans `Bar.Lights:GetChildren()` for a child named `Bulb`, so neither the rig nor the room's 9 downlights can be enlisted by `party`. Re-verified after the rebuild: `party` recoloured **15/15** pub bulbs and **0/9** live-room lamps.

**`stage` dims this room's own lamps and nothing else.** `setStage` deliberately does not call `applyHouseLevel`, which drives `Lighting.Brightness` and `Lighting.Ambient` globally and would black out the pub next door. Roblox still has no per-room lighting; dimming the room's own lamps is as local as this gets. `ROOM_LAMP_SHOW` is **0.45**, measured rather than guessed: at 0.18 the crowd floor rendered as pure black and the rig could not lift it, for the light-budget reason above.

`ROOM_LAMP_NORMAL` came **1.35 → 1.0** and the 9 lamps were re-ranged **46 → 38** for the avatar-clipping reason in the gotchas: over Range 46 they put enough light on someone standing on the deck to clip pale skin to white, while the room itself looked fine. The pub's pendants are 0.95 over 28 and have never had the problem, which is what these were measured against. Note the show value was already clear of it — with `stage` on, this room reads correctly untouched.

**One jukebox feeds the whole venue.** The room's own `SoundEmitter`, its Neo-Classical Starlight ambience and the `gallery_music` command are all gone — every rig beat-syncs to `PlaybackLoudness`, so each room has to hear the track its lights are following. `MusicService.Start()` sets `RollOffMin`/`Max` to **55 / 420**.

The emitter rode the bar north to **(23, 4, 56)** when the pub grew, and the venue now spans X −151..50 / Z −89..60. Modelling `InverseTapered` as `min(min/d, ((max−d)/(max−min))²)`:

| distance from the emitter | 24 bar | 51 pub centre | 87 dance floor | 132 club centre | 178 LED wall | 196 club SW | 140 stage |
|---|---|---|---|---|---|---|---|
| max = 200 (old) | 1.00 | 1.00 | 0.44 | 0.22 | 0.02 | ~0.00 | 0.17 |
| max = 420 (now) | 1.00 | 1.00 | 0.71 | 0.42 | 0.31 | 0.28 | 0.39 |

420 is a **ceiling, not a guess**: past it the `min/d` term dominates everywhere in the venue, so raising it further changes nothing. Nothing inside the 55-stud min changes either, so the bar and the dance floor sound exactly as they did; only the long tail opens up.

**`PlaybackLoudness` is not distance-attenuated.** It is the Sound's raw playback amplitude, identical everywhere, so `PubDisco`, `PubStage` and `PubClub` all beat-sync identically no matter which end of a 201-stud venue they are animating. Rolloff governs only what players *hear* — never treat a quiet room as a reason the lights are out of sync.

**Gig posters and the backdrop use `SurfaceGui` text, never decals.** Four boards on the side walls carry invented band names. Side-wall `Face` is `Right` on the west wall and `Left` on the east — the Front = −Z rule only settles the end walls. Decal ids are exactly as unreliable as the audio and animation ids elsewhere in this file, which is why none are used here.

The stage-front rails sit **only at the outer edges** (X −18..−14 and 14..18). A full barrier would wall off the stairs, and the whole point of a stage players can stand on is that they can get onto it.

### The club

The third room, west of the pub through a **24-wide gate** in `WallWestA`/`WallWestB`. Interior **X −151..−51, Z −40..60** — 100 × 100, matching the enlarged pub, ceiling underside at **y = 24** like everywhere else.

It went west because the pub's north wall is full: the back bar spans X −27..3 and the jukebox X 20..26.5, leaving ~17 studs of clear wall — not enough for a proper gate without relocating a signature prop. The west wall was completely clear from Z −41 to 21, so it took a wide centred gate for free.

**The glowing line-squares are the whole point — one on the floor, one on the ceiling.**

- `Club.Floor.Square` — **70 × 70**, centred (−100, 10), X −135..−65, Z −25..45. 4,900 sq studs of dance floor, one stud clear of the DJ step at X −136. A dark polished `Deck` panel sits inside it so the area reads as a surface rather than an empty gap inside a glowing border.
- `Club.Rig.Ceiling` — **64 × 64**, same centre, X −132..−68, **Z −22..42**, at y 23.7, with a dark `Shroud` frame just outside and below it so it reads as a recessed light well.

Those Z edges are **chosen, not rounded**. The truss drops sit at X −124/−92 and Z −18/−2/14/30, so the ring threads between all eight of them — closest clearance 4 studs. Pick any other size and the rig has to move. The `Shroud` is deliberately a **frame, not a filled panel**: a filled one would be pierced by every drop.

Floor segments sit at **y 0.02..0.30**, proud of the floor, and the `Deck` at 0.01..0.11 — the same lift the pub's tiles use, for the same z-fighting reason. **Nothing here may be coplanar with the floor top at y 0.** Widening the segments once pushed their inner face past the deck's edge and the two interpenetrated along the whole perimeter, rendering as a stripe; the deck is now 68 wide against inner faces at ∓134.35/−65.65, a 0.35-stud gap.

**Each square is built from SEGMENTS, not four long tubes** — floor 80 (20 per side), ceiling 64 (16 per side) — and **every segment carries its perimeter position 0..1 as attribute `T`**. That is load-bearing twice over:

- it is what lets `CHASE` run a light *around* an outline at all;
- it is what makes `SWEEP` genuinely spatial. Four long tubes each span a whole side, so an X-keyed sweep could only ever flash all of them at once. This is why the earlier nine-nested-ring floor had to fake its sweep through the battens.

`T` is baked into the part rather than derived from `GetChildren()` order, which is not guaranteed.

**There is no `Club.Lights` folder, and that is deliberate — do not "fix" it.** The Neon lines *are* the house light. With the show off `PubClub` still paints every line and leaves the 8 SpotLights on, rather than reverting material to plastic and disabling lights the way `PubDisco` does. The room is never dark, and there is nothing for the server to dim — so `Commands.club` flips one attribute and nothing else, where `Commands.stage` also drops its room's lamps.

**The house state is a different palette, not a dim version of the show.** With the show off the room is neutral **cool grey work light** — lines `#767E92`, spotlights `#E1E6F0` at brightness 2.0 — the way a real venue looks with the house lights up and nothing on. `paintIdle()` therefore paints explicitly and does **not** go through `tone()`, because the house palette sits deliberately *outside* the violet band. Measured separation: house saturation **0.19**, show **0.59–0.64**. Keeping idle inside the band left the room reading as barely lit and wasted the contrast — grey → violet is a far bigger jump than navy → violet.

⚠ **Both halves of that were reached by overshooting, so do not "restore" the bright version.** Lines at `#969EB2` with spotlights at brightness 14 produced a flat, blown-out white box. Two compounding causes: the surfaces had just been lifted ~2× to the grey set, *and* Neon is emissive at full strength under a `BloomEffect`, so a pale grey line flares to white — the same trap that first made the pub's disco ball read as a plain white orb. When the surfaces get lighter, the lights must come **down**, not up: `LIGHT_IDLE`/`LIGHT_PEAK` were halved to `4`/`16` at the same time for exactly this reason.

They were **halved again to `1.8`/`6.5`, and `HOUSE_BRIGHTNESS` to `2.0`**, once a playtest looked at the people in the room rather than at the room. All 8 spotlights reach every point of the floor, so what lands on a player is their **sum** — 25.6 with the show off, 89 in `PULSE`'s steady state and 128 on a beat. That clipped avatar skin to pure white and washed the floor's line-square into a flat lavender slab. Whenever this rig is retuned, measure `8 × brightness`; one light's number tells you nothing here.

Three consequences follow:

- `party` isolation is **structural, not a naming convention**. The live room needs its lenses called `Lamp`-not-`Bulb` to stay out of `bulbs()`; the club contains no instance named `Bulb` at all. Measured: `party` recoloured **23/23** pub bulbs and **0/202** club Neon parts.
- There is no `CLUB_DIMS_ROOM` / `ROOM_LAMP_SHOW` pair to keep in sync.
- `setClub` **must not call `applyHouseLevel`** — that drives `Lighting.Brightness` and `Lighting.Ambient` globally and would black out the pub *and* the live room.

**The club's cans draw no light at all, unlike `LiveRoom.Rig` — no `Beam`, no `Pool`.** Both were tried and both were removed, for opposite reasons:

- the vertical `Beam` shafts read as almost nothing across a 100-wide room at the transparency Neon + Bloom demands (0.975), so they were pure clutter;
- the `Pool` discs had the opposite problem — at 12 studs across they read as **big glowing circles lying on the floor**, an obvious object rather than a light spill.

So a club can is `Housing` + `Lens` only, and **the 8 real SpotLights do all the spreading.** That is why they are wide — `Angle 150`, `Range 110`, brightness `1.8 → 6.5` — and why they are mounted on the **8 most spread-out cans** (Z −20/4/28/40 on each truss) rather than the 8 nearest the floor centre, which bunched them into the middle of the room. Measured coverage: **256/256 floor sample points within range of a light**, furthest point 38 studs from one. Do not re-add drawn light here to compensate for a dim room; widen the lights instead.

**`Rig.Lasers` is BUILT BUT PARKED — do not treat it as live, and do not delete it.** Two projectors on the trusses at (−124, 15.6, 10) and (−92, 15.6, 10), 7 rays each. It works and was verified, but is held back pending a stronger concept than "a fan that sweeps". It is switched off in two independent ways, so neither alone can resurrect it by accident:

- `PubClub.LASERS_ENABLED = false` — skips collection *and* per-frame painting;
- every one of the 16 parts sits at `Transparency = 1` in the place file, so nothing shows even if the script never runs.

`Rig.Lasers` also carries a `Disabled` attribute and a `Note` with the restore steps. **To bring it back: flip the flag and clear those transparencies.**

Worth keeping from that pass, because it is the general rule: a laser is the only drawn light in this project that should be **thin and near-opaque** — `0.16` studs wide at transparency `0.72 → 0.26`. That is the exact opposite of the beam-shaft tuning, and it is why lasers read where shafts did not. Neon + Bloom turns a *wide* shape into a solid slab, which forced the shafts above 0.9 and made them invisible; a hairline ray has no such problem. **Width, not transparency, is the variable that decides which way to tune.**

The sweep machinery is the fiddly part and is left intact: each projector stores its rays as offsets from its own `Head`, so a sweep is one rotation applied to the fan rather than 7 CFrames rebuilt per frame, and the two **counter-rotate** — direction read from the model *name*, not insertion order, because they register from spawned threads.

**When the club looked too dark, the cause was under-driven lights, not dropped ones.** Measured before changing anything: 8 SpotLights at brightness 8 visibly lit the floor where the same 8 at 1.5 did nothing — which rules out the light-dropping failure recorded below. `Lighting.Brightness` is 0.35 globally, tuned for the pub, and cannot be raised without blowing out the other two rooms. The fix was therefore harder-driven spotlights, a `SHOW_FLOOR` floor of 0.30 so no segment sits black during a show, and lifted surface colours — **never more lights**. Run the count-the-lights test first; it distinguishes the two cases in one screenshot.

That pass then overshot in the other direction, which is the third case to keep separate: the *room* was tuned to look right while every *avatar* in it rendered as a white blob. Those spotlights are now `1.8 → 6.5` — see the summed-brightness note above and the avatar-clipping gotcha. Three distinct failures, three different tests: count the lights, look at the room, look at a player standing in it.

**The hue is clamped to the palette band.** Everything in the room — rings, battens, cans, cove, skirt, screen glyphs — is drawn from **h ∈ [0.638, 0.732]** (#333D6D → #723EC3) at s 0.53→0.68, with **value carrying the energy** (0.42 → 1.0). The pub's disco drifts hue across the whole wheel; doing that here makes the club read as a second rainbow room instead of this palette. A sampled hue outside the band is the regression to catch.

`PubClub` collects the Neon parts it does *not* specifically drive — cove, skirt, screen bezel edges, DJ desk glow, high-table rings, service-bar under-glow — into one `perimeter` group on a shared level. Decorative glow added later joins the palette for free rather than sitting at whatever colour it was built with.

| # | Mode | How it works | Signature |
|---|---|---|---|
| — | idle | every line steady #333D6D | **1** distinct colour, nothing moving |
| 1 | `CHASE` | a comet with a trailing tail runs around each square's perimeter — **the ceiling runs the opposite way**, so the two cross rather than tracking each other | few segments lit, head position advances |
| 2 | `SWEEP` | a band crosses the room in normalised world X; floor, ceiling, battens and cans all light by their own X | lit set correlates with X |
| 3 | `PULSE` | everything one colour, jumping on each beat | exactly **1** distinct colour |

There is no `RIPPLE`. It existed only while the floor was nine nested rings for a wavefront to travel through, and died with them — `CHASE` replaces it.

**The LED wall is `Club.Screen`** — a 40 × 20 stud panel on the west wall with a `SurfaceGui` on **`Face = Right`** (the room is on the wall's +X side; the Front = −Z rule only settles end walls). It carries four attributes: `ScreenOn`, `ScreenText`, `ScreenFx` (1 MARQUEE · 2 PULSE · 3 WAVE) and `ScreenColor`.

Text is drawn as **one `TextLabel` per character** inside a `Row` frame. That is the entire reason the effects can exist — MARQUEE translates the row, PULSE scales it via a centre-anchored `UIScale`, WAVE gives every glyph its own Y offset and hue. A single wrapped `TextLabel` could do none of it.

**`ScreenOn` defaults to `true` on boot**, unlike `DiscoOn`/`StageOn`/`ClubOn` which are all forced false. Those are party states that should not survive a restart; this is signage, and a blank wall in a finished room reads as broken. `ScreenService` restores text, effect and colour from the DataStore but deliberately never restores `on`.

Text is **filtered server-side** with `FilterStringAsync` + `GetNonChatStringForBroadcastAsync`, exactly as `announce` and `title` are, and cut to `MAX_LEN` on a **UTF-8 character boundary**. Persistence is DataStore `PubScreen`, key `Screen`, value `{text, fx, r, g, b}`, with the usual `pcall` degradation and the same `touched` guard titles use: a message set while the boot `GetAsync` is still in flight **wins** over the loaded one.

It added **no new remote** — `club`, `club_mode` and `screen` all ride `RunAdminCommand`, and all state replicates as attributes.

The club's controls are **their own panel tab, not part of Venue**. Venue already builds ~442px of content into a 390px page for a God, and pages are plain `Frame`s with no scrolling; adding the club there pushes `announce` off the bottom.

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
| | `ROLLOFF_MIN` / `ROLLOFF_MAX` | `55` / `420` — 200 left the club silent; see the venue table |
| `AdminConfig` | `GodIds` | `8880830821` |
| | `AdminIds` / `FriendIds` / `VipIds` | all empty |
| | `AllowPlaceOwner` | `true` |
| | `StudioRole` | `"God"` |
| | `Music.custom` / `Music.reset` | `40` (VIP+) / `100` (God) |
| | `Permissions.party` / `disco` / `disco_mode` | `60` each (Friend+) |
| | `Permissions.stage` / `stage_mode` | `60` each (Friend+) — venue vibe, same tier as disco |
| | `Permissions.club` / `club_mode` | `60` each (Friend+) — venue vibe, same tier as disco/stage |
| | `Permissions.screen` | `80` (Admin+) — author-written text on a 40-stud wall; sits with `announce`, not with the vibe knobs |
| | `Permissions.emote` | `0` — everyone. Real, not cosmetic: playback is server-side |
| | `Permissions.title` | `100` — God only. Gates *setting* a title; the title itself grants nothing |
| `EmoteService` | `COOLDOWN` | `0.35s` |
| | `MAX_FAVS` | `60` per player |
| | `FAV_SAVE_DELAY` | `3s` trailing debounce — at most one write per player per window |
| `PubEmotes` | `MAX_ROWS` | `80` rendered matches; search narrows |
| `AdminService` | `DISCO_DIMS_HOUSE` | `true` — disco on drops house lights to `low`, off restores `normal` |
| | `STAGE_DIMS_ROOM` | `true` — stage on drops the live room's own 9 lamps, and nothing else |
| | `ROOM_LAMP_NORMAL` / `ROOM_LAMP_SHOW` | `1.0` / `0.45` — 0.18 rendered the crowd floor pure black; 1.35 clipped avatars |
| `PubDisco` | `UPDATE_HZ` / `BALL_DEG_PER_SEC` | `30` / `36` |
| | `LOUDNESS_FLOOR` / `PEAK_DECAY` | `12` / `0.3` — measured idle baseline, adaptive peak |
| | `DEFAULT_MODE` | `2` (Sparkle) — used when `DiscoMode` is missing or invalid |
| | `STRIKE_IDLE` / `STRIKE_PEAK` | `6` / `34` tiles per second — **Sparkle's density knob** |
| | `TILE_FADE` / `TILE_IDLE_V` | `0.45s` / `0.10` |
| | `HUE_DRIFT` / `TILE_HUE_SPREAD` | `0.05`/sec / `±0.12` |
| | `BEAT_TRIGGER` / `BEAT_RELEASE` | `0.35` / `0.15` — Pulse's beat hysteresis |
| | `PULSE_FADE` / `PULSE_BASE_V` | `0.35s` / `0.55` |
| | `HUE_JUMP_MIN` / `HUE_JUMP_MAX` | `0.18` / `0.55` — how far Pulse jumps per beat |
| `PubStage` | `DEFAULT_MODE` | `1` (Wash) — used when `StageMode` is missing or invalid |
| | `LIGHT_IDLE` / `LIGHT_PEAK` | `1.6` / `7.0` — the 8 front cans only; the back 4 have no real light |
| | `BEAM_T_DIM` / `BEAM_T_LIT` | `0.975` / `0.90` — **do not lower**, Neon + Bloom turns a beam into a slab |
| | `POOL_T_DIM` / `POOL_T_LIT` | `0.955` / `0.85` |
| | `CHASE_IDLE` / `CHASE_PEAK` | `0.28` / `1.15` sweeps per second — Chase's speed knob |
| | `CHASE_WIDTH` | `0.17` — half-width of the lit window, in normalised room X |
| | `BEAT_TRIGGER` / `BEAT_RELEASE` | `0.35` / `0.15` — Slam's beat hysteresis, same as Pulse's |
| `BeatReader` | `loudnessFloor` / `peakDecay` | `12` / `0.3` — same measured baseline PubDisco uses |
| | `beatTrigger` / `beatRelease` | `0.35` / `0.15` — hysteresis, so one beat fires one event |
| | `idleBeatEvery` | `2.5s` — with the jukebox stopped, fire on a timer so visuals still move |
| `PubClub` | `DEFAULT_MODE` | `1` (Chase) — used when `ClubMode` is missing or invalid |
| | palette band | h `0.638`–`0.732`, s `0.53`–`0.68`, v `0.42`–`1.0` — **the whole room, clamped** |
| | `HOUSE_LINE` / `HOUSE_LIGHT` | `#767E92` / `#E1E6F0` — the show-off palette, deliberately OUTSIDE the violet band |
| | `HOUSE_BRIGHTNESS` | `2.0` — 3.2 x 8 lights clipped avatars; 14 blew the whole room to white |
| | `LIGHT_IDLE` / `LIGHT_PEAK` | `1.8` / `6.5` — **measure the SUM of all 8, not one light**; show still outruns the house |
| | SpotLight `Angle` / `Range` | `150` / `110` — a near-hemisphere wash, not a spot; they must cover 100 × 100 |
| | `SHOW_FLOOR` | `0.30` — floor never drops to black during a show, so the room reads as lit |
| | `LASERS_ENABLED` | **`false`** — lasers are built but parked; see the club section before re-enabling |
| | `LASER_T_DIM` / `LASER_T_LIT` | `0.72` / `0.26` — **low on purpose**; a 0.16-wide ray is the one drawn light that must be near-opaque |
| | `LASER_SWEEP_IDLE` / `_PEAK` | `0.05` / `0.22` revolutions per second — slow, or 14 rays become strobing |
| | `LASER_TONE` | `0.88` — pinned near the violet end of the band rather than following the room |
| | `CHASE_IDLE` / `CHASE_PEAK` | `0.16` / `0.62` laps per second around the perimeter |
| | `CHASE_WIDTH` / `CHASE_TAIL` | `0.055` / `0.14` of the perimeter — comet head and trailing tail |
| | `SWEEP_IDLE` / `SWEEP_PEAK` | `0.20` / `0.85` sweeps per second across the room in world X |
| | `SWEEP_WIDTH` | `0.15` — half-width of the lit band, in normalised room X |
| | `PULSE_FADE` / `PULSE_BASE` | `0.35s` / `0.45` |
| `ScreenService` | `MAX_LEN` | `32` characters (not bytes — cut on a UTF-8 boundary) |
| | `SAVE_DELAY` | `3s` trailing debounce |
| | `DEFAULT_TEXT` | `NEYSHI WAS HERE` — used when the store is empty or the text is cleared |
| | `DEFAULT_COLOR` | `#723EC3` `(114, 62, 195)` |
| `PubScreen` | `MAX_GLYPH_W` | `150px` (6 studs) — short messages go big, long ones shrink to fit |
| | `MARQUEE_SPEED` | `260 px/sec`, scaling up to 1.5× with the beat |
| | `PULSE_SCALE` / `PULSE_FADE` | `0.14` / `0.30s` |
| | `WAVE_AMP` / `WAVE_SPEED` | `0.16` of canvas height / `2.4` |
| `TitleService` | `MAX_LEN` | `24` characters (not bytes — cut on a UTF-8 boundary) |
| | `SAVE_DELAY` | `3s` trailing debounce, flushed on `PlayerRemoving` |
| | `DEFAULT_COLOR` | house amber `(224, 166, 96)` — used when no colour is sent |
| `PubNameplates` | `SHOW_VISITOR_ROLE` | `false` — name still shows, title line does not |
| | `BUILD_TIMEOUT` | `10s` to wait for a respawned `Head`/`Humanoid` to replicate |
| | `RECONCILE_EVERY` | `3s` sweep rebuilding any live character left without a plate |
| | `CHIP_H` / `CHIP_GAP` | `20` / `3` — custom title pill height and the gap under it |
| `NoDamage` | `ENABLED` | `true` |
| | `RESPAWN_COOLDOWN` | `2s` — debounces the reset-driven `LoadCharacter` |
| `NoBump` | `PASS_THROUGH` | `true` — players do not collide with each other. False restores physical presence |
| | `GROUP` | `"PubPlayers"` — non-collidable with itself only; `Default` (the building) still blocks |
| `Lighting` | `Bloom.Threshold` | `2.8` — was 1.70, which bloomed lit avatar skin, not just Neon |
| | `ColorCorrection.Contrast` | `0.02` — was 0.16; contrast pushes highlights past white before Bloom sees them |
| | `ExposureCompensation` | `-0.05` — was 0.10 |

`StudioRole` is **authoritative in Studio, not a floor** — it replaces the config-derived rank rather than max-ing with it. That is deliberate: the owner is God via both `GodIds` and `AllowPlaceOwner`, so a max() would make the knob useless for the one person most likely to use it. Set it to `"VIP"` or `"Friend"` to genuinely test that tier, or `nil` to fall back to the lists. `IsStudio()` is false on a live server, so it cannot leak.

`DEFAULT_PLAYBACK_SPEED` is applied in `Start()` and is authoritative at boot — the script overwrites whatever the Sound instance holds in Edit mode, so keep the two in sync to avoid confusion (both now read `0.5`).

Playback speed is **live and session-scoped**. Admin and God can retune it from the panel's Music tab; `Music.SetPlaybackSpeed` clamps to `[0.25, 2.0]` server-side and broadcasts, so every client hears the same thing and a second staff panel updates without polling. It is deliberately **not persisted** — a server restart is always a way back to a known-good value. `Music.GetState()` carries `speed`, `speedMin` and `speedMax` so the client never duplicates the bounds.

## Design constraints already decided

- **The building is sealed.** No exit, no Baseplate, no outside world. Both gates are *internal* openings, so the seal proof covers the **combined** interior of all three rooms — re-verified after the club was added with **11,934 raycasts and 1,648 character-sized shapecasts, zero escapes**, sampling every room and both gate mouths. If you add geometry to the envelope, re-run that check. Sample points that land inside solid geometry (the deck, the PA stacks, the DJ riser, the banquettes) must be **skipped, not cast from** — a ray starting inside a part proves nothing either way. 27 points were skipped on the last run.
- **THREE rooms now, and they are TALL.** **Every ceiling is at y = 24** — pub raised from 16 (beams to y=22.8), the south room from 12, the club built at 24. One height throughout the venue.
  - **Pub**: X −50..50, Z −40..60 — 100 × 100.
  - **Live room**: X −30..30, Z −89..−41 — 60 × 48, through a **16 × 10** gate at X −8..8 in the Z −40.5 wall.
  - **Club**: X −151..−51, Z −40..60 — 100 × 100, through a **24 × 10** gate at Z −2..22 in the X −50.5 wall.

  The venue is now 201 studs east–west and 149 north–south, T-shaped with the pub as the hub. The pub was 60 × 40 until the dance floor went in, 60 × 60 until the club went in (north wall Z 20.5 → 60.5, east X 30.5 → 50.5, west X −30.5 → −50.5); the south room was 60 × 34 until the stage went in.
- **The pub could only grow north, and everything on that wall travelled with it.** The live room pins Z −40.5, so the 60 × 60 → 100 × 100 expansion went +40 in Z and ±20 in X. That moved `Counter` (133 parts), `Duckboard` (36), `Staff` and `Props.Jukebox` by **+40 Z**, and `Props.Fireplace` (13 parts) by **+20 X**. The emitter went with the jukebox to (23, 4, 56), which is what forced `ROLLOFF_MAX` to 420. `SpawnLocation`, `DanceFloor`, `Seating` and the south gate all stayed put. A rigged model like `Staff` must move via `PivotTo`, not part-by-part.
- **Raising a ceiling is not one edit, and neither is moving a wall.** Raising: the 5 walls, `DoorHeader` (which must still close the gap above the 10-high gate), the beams and `Fireplace.Chimney` all move; everything that *hangs* needs a longer drop instead — see the lighting note below. Moving a wall out: `Floor`, `Ceiling`, the two perpendicular walls and their wainscots all have to be re-sized *and* re-centred, not just the wall itself. Cutting a gate into one is a **seven-part edit** — wall into A/B, header, two frame posts, frame top, wainscot into two — and forgetting the header is how the seal proof fails. Re-run it afterwards either way. **While two rooms topped out at different heights the strip above the divider was the fragile piece;** now that all three are 24 each divider covers its own seam and the temporary `WallNorthUpper` filler is gone. Do not reintroduce it unless the heights diverge again.
- **Nobody can be hurt.** `NoGear` deletes weapons; `NoDamage` restores health and defuses `Explosion` instances (rocket-style gear kills by blast and joint destruction, not `TakeDamage`). A consequence: the admin panel's HEAL and GODMODE buttons are no-ops.
- **Because nothing can die, `NoDamage` owns respawning too.** `CharacterAutoLoads` only reloads a character when the old one *dies*, and here nothing ever does — the `Dead` state is disabled and health is restored the instant it drops. So `NoDamage` treats `HealthChanged` reaching **zero as a respawn request** and calls `player:LoadCharacter()` explicitly, debounced by `RESPAWN_COOLDOWN`. Zero is unambiguous: gear is stripped and explosions are defused, so nothing else in the bar moves health at all. **Do not "simplify" that branch back into a plain top-up** — that is precisely the bug it fixes (see the gotcha below).
- **Nobody gets knocked over either.** `NoBump` is the third layer of the same idea: `NoGear` takes the weapon, `NoDamage` takes the damage, and this takes the last way one player could still ruin another's evening — walking into them. Two independent halves, because they fail differently. Every character part goes into the **`PubPlayers`** collision group, which is set non-collidable **with itself only** — players pass through each other and still collide with the building, the bar, the stage and the seats. Independently, `FallingDown` and `Ragdoll` are disabled on every Humanoid, so even catching a stair edge or the stage lip cannot put someone face down. `GettingUp` stays **enabled** on purpose: `NoDamage` has already disabled `Dead`, so if anything ever does put a player down, standing up is the only way out.

  Set `PASS_THROUGH = false` to give players physical presence back; the topple states stay disabled either way. Parts are tagged from `DescendantAdded` as well as an initial sweep — a character replicates progressively and accessories keep arriving after `CharacterAdded`, so a one-shot `GetDescendants()` leaves the late parts in `Default`, still colliding. Same family as the nameplate respawn bug.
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
- **Roblox will not render a dozen lights crowded into one room — and it fails silently, by dropping them.** The stage rig was first built as 12 `SpotLight`s aimed at the deck and produced a *pitch-black* room; with only **three** enabled the same room was visibly brighter than with all twelve. Nothing errors, nothing warns, and every light still reports `Enabled = true` with a healthy `Brightness`. The fix is not more brightness — it is **fewer real lights plus Neon geometry**: a beam shaft and a light pool per fixture, which always render. Same family as the drawn HUD glyphs. If a lighting change makes a room *darker*, count the lights before you touch the numbers.
- **A room can be tuned to look right and still render every avatar in it as a glowing white blob — and the count that matters is the SUM of the lights, not any one of them.** Roblox default skin is a pale cream `(237, 213, 180)`; the building's own surfaces here are dark brick, dark grey deck and near-black club floor, so the *room* absorbs a light level that clips skin straight to white, and `Bloom` then wraps a halo around it. It looks like an emissive bug and is not: with every `Light` in `Workspace` forced off the avatar goes fully black, which is the test that proves it is illumination and not a stray Neon material or a `Highlight`. The club was the extreme case — all 8 of its spotlights reach every point of the floor (Angle 150, Range 110), so a player was standing in a **summed brightness of 128** in `PULSE`. Measured clean threshold on a character: **summed ≈ 16**. Fixed in two places, and both were needed:
  - **the tone curve**, globally: `Bloom.Threshold` 1.70 → **2.8** and `ColorCorrection.Contrast` 0.16 → **0.02**. Contrast is the sneaky one — it pushes bright values further up *before* Bloom tests them, so a high-contrast grade makes an ordinary lit surface bloom like a light source. Neon still blooms fine at 2.8; the club's line-squares and the disco ball are unaffected.
  - **the light levels** in the two rigs that stack: club `HOUSE_BRIGHTNESS` 3.2 → 2.0 and `LIGHT_IDLE`/`LIGHT_PEAK` 4/16 → **1.8/6.5**, live-room lamps 1.35/Range 46 → **1.0/Range 38**. `Range` is a real lever here and not just reach: a longer range means slower falloff, so the same brightness lands harder at 15 studs.

  Two things this does **not** justify. It is not the light-dropping failure below — count the lights first, that test still comes first. And it does not mean dimming the room: most of what makes the club read as lit is Neon, which is emissive and does not touch avatars at all, so the floor barely darkened while the avatars went back to normal.
- **Neon plus `BloomEffect` needs far more transparency than looks right on paper.** Neon ignores scene lighting, and `Lighting` here carries a Bloom, so a beam at `Transparency = 0.6` renders as a solid coloured slab. The stage beams live at `0.975 → 0.90`. Anything that draws "light" as geometry belongs above 0.9.
- **`Model:ScaleTo` takes an ABSOLUTE scale, not a multiplier.** `bench:ScaleTo(0.45)` on a model already sitting at some other scale gave a bench 2.07 studs wide, not 0.45 × its current 7.6. Read `GetScale()` first and set `GetScale() * wanted`, or measure the bounding box and solve for the factor you actually want.
- **When a seal proof "fails", check the sample points before the geometry.** Raising one ceiling and not the other produced 1,346 escapes — every one from a sample point above the *gallery's* 18-stud ceiling, i.e. legitimately outside the sealed volume. With per-room ceiling caps the same geometry proved sealed across 137,592 raycasts and 2,400 shapecasts. A proof that samples outside the volume it is proving tells you nothing.
- **Never capture a distant instance once at UI-build time.** `PubAdminClient` builds the moment `GetRoleInfo` answers, which races both the replication of far-away instances and `AdminService.Start()`. The gallery-music toggle originally did `local ambience = emitter and emitter:FindFirstChild("Ambience")` and connected its listener `if ambience` — so on a miss it silently never connected and the button sat reading OFF while the track played audibly. No error, no warning. **Resolve lazily on each read and retry in a spawned loop.** Same family as the nameplate respawn bug: a one-shot lookup against something that arrives late.
- **`MeshPart.Color` does not tint a mesh that has a baked `TextureID`.** The generated piano was asked for in black lacquer, came back ivory, and every attempt to tint it was silently ignored. To recolour a generated mesh you must clear `TextureID` — which also throws away the detail it was carrying (the piano's keys and gold interior). Decide which you want before generating.
- **`generate_mesh` does not honour the `size` you ask for.** A 15 × 6 × 6 request came back 4.8 × 6.0 × 5.6. Since it returns a *single* MeshPart, resize it by setting `Size` directly — non-uniformly if needed. `Model:ScaleTo` is uniform and would have made a piano nine studs tall. Stretching one axis hard distorts it into a blob, so keep near the generator's own proportions.
- **`script_grep` returns false negatives.** A search for `LoadCharacter` reported "No matches found" while `AdminService` plainly contained one; the identical query found it minutes later. Its line numbers also run offset from `script_read`. **Never conclude something is absent from one negative grep** — confirm with a second query or by reading the file.
- **ANY model replicates progressively, not just characters — `WaitForChild` on a container tells you nothing about its contents.** `Club.Floor.Square` holds 80 segments; `floorFolder:WaitForChild("Square", 15)` returns the instant the *Model* exists and a one-shot `GetChildren()` right after it captured only the segments that had arrived. The result was 13 floor and 10 ceiling segments — **a contiguous run at the end of build order** — sitting permanently at their build colour while the other 131 animated. No error, no warning, and invisible in Studio where replication is instant. **Keep such collections as living lists backed by `ChildAdded`/`DescendantAdded`**, which is what `PubClub` does now. The tell is a *contiguous* block of stragglers: a logic bug scatters, a replication race truncates. Also do not early-`return` on an empty collection at script start — that is the same race, just fatal.
- **When two listeners can both claim a new instance, decide by ancestry, not by a shared "claimed" set.** `ChildAdded` on a folder and `DescendantAdded` on its ancestor both fire for the same newly replicated part and their relative order is not guaranteed, so a set-based check races and can file one part into two groups. `PubClub.isSpecial()` tests `IsDescendantOf` instead, which cannot race.
- **A character model replicates progressively — never sleep a fixed time and then `FindFirstChild` for one of its parts.** `CharacterAdded` fires as soon as the model appears; `Head` and `Humanoid` arrive separately and, on a live server, routinely later than any constant you would pick. This shipped as a real bug: `PubNameplates` slept `0.2s`, missed `Head`, and returned — leaving **no plate and no retry**, because the only other rebuild trigger is a `PubRole` change and a respawn does not fire one. It was invisible in Studio, where replication is instant. Use `WaitForChild(name, timeout)`, then re-validate `p.Character == character` because you have yielded. The tell for this class of bug is **"broken only in the live game, never in Studio."**
- **A `BillboardGui` clips its children to its own `Size`, and says nothing when it does.** Trying to add the custom title chip *above* the nameplate by parking it at a negative Y produced no chip, no error and no warning — the instance was there, `Visible = true`, `AbsoluteSize` correct. Measured with three identical chips on identical plates: the one at `y = -4` (mostly inside the bounds) drew, the two at `y = -23` (entirely outside) drew nothing. **Grow the gui and lay the content out inside it** — but remember the gui's `Size` is what centres the plate on the head, so growing it shifts every line down relative to the head. Reserve the extra slot unconditionally rather than resizing per player, or plates will jump whenever the extra line appears.
- **`SurfaceGui.Face`**: Roblox's "Front" is −Z. A sign read from inside the room (+Z side) needs `Back`.
- **`SurfaceGui.PixelsPerStud` does nothing until you change `SizingMode`.** It defaults to `FixedSize`, which pins the canvas at Roblox's **800 × 600** regardless of the part. The club's LED wall is 40 × 20 studs, so `40 × 25 px/stud = 1000` looked obviously right — and laid the text out 200px wider than the canvas, whose clipping frame silently ate the first and last character. `NEYSHI WAS HERE` rendered as `EYSHI WAS HER`, with no error and no warning. It also stretches a 4:3 canvas onto a 2:1 panel, distorting every glyph. Set `SizingMode = PixelsPerStud`, and **read `AbsoluteSize` at layout time rather than computing it** — `PubScreen` does, and re-lays-out on `AbsoluteSize` changing, because it is 0 until the gui first renders.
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
