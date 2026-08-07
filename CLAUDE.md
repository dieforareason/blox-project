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
  Admin/
    AdminConfig      Module  — UserId allowlist. SERVER ONLY, never replicated
    AdminService     Module  — validates and dispatches every admin command

ReplicatedStorage/
  PubRemotes/                — see contract below
  PubModules/DefaultPlaylist — SEED ONLY, not the live playlist

StarterPlayer/StarterPlayerScripts/
  PubClient          Local   — now-playing HUD, volume, jukebox picker
  PubAdminClient     Local   — admin panel (only builds if the server says you're staff)

Workspace/Bar/
  Structure  walls, floor, ceiling, beams    Counter  bar, shelves, 88 bottles, stools
  Seating    booths, pub tables              Props    Fireplace, Jukebox
  Lights     11 pendants                     Door     sealed double doors

ServerStorage/BottleTemplates/  5 AI-generated MeshParts, cloned onto the shelves
```

### Two invariants worth preserving

**1. Event wiring lives inside `Start()`, behind a `started` guard.** Registering connections at module require-time means a second `require` from any other context duplicates handlers and clobbers `OnServerInvoke`. This has already bitten once.

**2. Admin checks run per-call, not per-session.** `AdminConfig.IsAdmin(player)` is re-evaluated inside every command handler. Hiding a GUI grants nothing — any client can fire any remote it can see. The allowlist never leaves the server; clients only ever learn a boolean about themselves via `GetAdminStatus`.

### Remote contract

| Remote | Direction | Notes |
|---|---|---|
| `GetMusicState` (RF) | C→S | now-playing state |
| `GetPlaylist` (RF) | C→S | live track list |
| `GetAdminStatus` (RF) | C→S | boolean, about the caller only |
| `MusicState` (RE) | S→all | broadcast on any playback change |
| `PlaylistChanged` (RE) | S→all | broadcast when tracks are added/deleted |
| `OpenJukebox` (RE) | S→one | ProximityPrompt fired; open the picker |
| `RequestMusic` (RE) | C→S | multiplexed: `play` `skip` `stop` `custom` `add` `delete` `reset` |
| `RunAdminCommand` (RE) | C→S | admin panel commands |
| `AdminFeedback` / `AudioResult` (RE) | S→one | toast text / ID-validation result |

`RequestMusic` carries both public and staff-only actions. Staff actions (`add`, `delete`, `reset`) check `IsAdmin` first and **skip the general cooldown**, so an admin can prune several tracks without fighting the rate limit.

### The playlist is data, not code

The live track list is loaded from a DataStore (`PubJukebox` / key `Playlist`) and seeded from `DefaultPlaylist` **only on a server that has never saved**. Editing `DefaultPlaylist` does not change a jukebox that already has saved state — use the in-game Reset button for that.

Tracks are tracked by **asset Id, not list position**. Deleting a track shifts every index after it, so the server re-locates the currently playing song by Id after a splice. Do not reintroduce index-based identity here.

DataStore writes fail in Studio unless **Game Settings ▸ Security ▸ Enable Studio Access to API Services** is on. All calls are `pcall`-wrapped and degrade to session-only, so this looks like "edits reset every playtest" rather than an error.

### Audio validation

Any pasted audio ID is validated server-side before the live Sound is touched: `GetProductInfo` (exists, `AssetTypeId == 3`) then `PreloadAsync` on a throwaway probe Sound (actually loads *in this experience*). The second check is the one that matters — most Roblox audio is private to its uploader since 2022, so an ID that exists will still refuse to play.

### UI is built in code

None of the GUI exists in `StarterGui`. `PubClient` and `PubAdminClient` construct it at runtime, so **it is invisible in the Explorer until you press Play**, and editing it there is discarded. To change the UI, edit the LocalScript.

## Config knobs

| Where | Setting | Current |
|---|---|---|
| `MusicService` | `PLAYBACK_SPEED` | `0.5` |
| | `CUSTOM_AUDIO_ADMIN_ONLY` | `false` — anyone can play a pasted ID |
| | `REQUEST_COOLDOWN` / `CUSTOM_COOLDOWN` | `1.0s` / `5.0s` |
| | `MAX_TRACKS` | `40` |
| `AdminConfig` | `UserIds` | `8880830821` |
| | `AllowPlaceOwner` / `AllowInStudio` | `true` / `true` |
| `NoDamage` | `ENABLED` | `true` |

`AllowInStudio = true` means Studio testing always shows the admin view; `IsStudio()` is false on a live server so it cannot leak. Flip it to test the player experience.

`PLAYBACK_SPEED` is applied in `Start()` and is authoritative. The Sound instance currently reads `0.434` in Edit mode — the script overwrites it on every server start, so runtime is `0.5`. Keep them in sync to avoid confusion.

## Design constraints already decided

- **The building is sealed.** No exit, no Baseplate, no outside world. Verified with 3,458 raycasts and 672 character-sized shapecasts. If you add geometry to the envelope, re-run that check.
- **Nobody can be hurt.** `NoGear` deletes weapons; `NoDamage` restores health and defuses `Explosion` instances (rocket-style gear kills by blast and joint destruction, not `TakeDamage`). A consequence: the admin panel's HEAL and GODMODE buttons are no-ops.
- Tools tagged **`AllowedTool`** (CollectionService) survive `NoGear` — use this for any intentional item.
- Since the room has no windows, `Lighting.ClockTime` has no visible effect. The Venue tab drives interior brightness (`houselights`) instead; the `time` command still exists but is unwired.

## Gotchas learned the hard way

- **Cylinder parts extend along local X.** A vertical cylinder needs `Size = (height, diameter, diameter)` plus `Orientation = (0, 0, 90)`. Getting this wrong produces parts that look plausible from one angle.
- **Rotated cylinders make bad Seats.** A `Seat`'s sit direction follows its local +Y; roll it 90° and players sit sideways. Use an unrotated invisible block `Seat` with a decorative cylinder under it.
- **Parts do not subtract.** A dark box behind a solid block is not a recess. The fireplace opening is built from separate columns and a header.
- **Never name an instance `Remove`, `Destroy`, `Clone`, `Parent`, or `Name`.** Indexing resolves the method first, so the child becomes unreachable by name.
- **`UIListLayout.SortOrder` defaults to `Name`**, not `LayoutOrder`. Naming previously-anonymous buttons silently re-sorted the admin tabs alphabetically.
- **`SurfaceGui.Face`**: Roblox's "Front" is −Z. A sign read from inside the room (+Z side) needs `Back`.
- **Coplanar surfaces z-fight.** The pub floor sat exactly on the Baseplate top at y=0.
- **The mesh generator's moderation rejects alcohol words.** "vodka" and "whiskey" are hard blocks; "gin" and "rum" pass. Describe glassware, never contents — and use `segmentation: "none"` for single props or it splits them into sub-parts.
- **`Humanoid:Move` and `AssemblyLinearVelocity` fight the default control scripts.** For physical collision tests set `PlatformStand = true` first, or prefer shapecasts.

## Content policy that shapes this project

- Real-world liquor brands are out (trademark and trade dress). All labels are invented — NORTHFROST, KEEPERS RESERVE, HEAVENFEELS, STUDWOOD, OLD BASEPLATE.
- Roblox `Sound` only accepts `rbxassetid://`. YouTube or any external stream is technically impossible, not merely disallowed.
- Playlist audio comes from Roblox's licensed Creator Store library (DistrokidOfficial / APMOfficial), which is cleared for use in published experiences.
