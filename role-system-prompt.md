# Prompt: five-tier role system for Neyshi BAR

Paste the block below into Claude Code with Roblox Studio open on **Neyshi BAR**
(`placeId 121896102770274`).

Decisions already made, folded into the prompt:

- Roles are assigned by **manual UserId lists only** — no friends-list lookup, no
  gamepass check.
- Runtime grants **persist** via a new `PubRoles` DataStore.
- Two policy shifts from today's behavior ship as **tunable knobs**: pasting a
  custom audio ID moves Visitor → VIP, and playlist reset moves Admin → God.

## Suggested role access

Ranks, not flags — `God 100 · Admin 80 · Friend 60 · VIP 40 · Visitor 0`, so
every check is `RankOf(player) >= Perms[cmd]` against one table.

| Capability | Visitor | VIP | Friend | Admin | God |
|---|:-:|:-:|:-:|:-:|:-:|
| **Jukebox** `play` `skip` `stop` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `custom` — paste an audio ID | ❌ | ✅ | ✅ | ✅ | ✅ |
| `add` — save to playlist | ❌ | ❌ | ✅ | ✅ | ✅ |
| `delete` a track | ❌ | ❌ | ❌ | ✅ | ✅ |
| `reset` playlist *(wipes DataStore)* | ❌ | ❌ | ❌ | ❌ | ✅ |
| `music_lock`, bypass the lock | ❌ | ❌ | ❌ | ✅ | ✅ |
| Skips the request cooldown | ❌ | ❌ | half | ✅ | ✅ |
| **Self** `speed` `jump` `heal` `god` on yourself | ❌ | ✅ | ✅ | ✅ | ✅ |
| `respawn` yourself | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Others** `teleport_to` (go to them) | ❌ | ❌ | ✅ | ✅ | ✅ |
| `bring` (move their body) | ❌ | ❌ | ❌ | ✅ | ✅ |
| `freeze` `speed` `jump` `heal` `god` `respawn` on others | ❌ | ❌ | ❌ | ✅ | ✅ |
| `kick` | ❌ | ❌ | ❌ | ✅ | ✅ |
| `ban` *(new, persistent)* | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Venue** `party` lights | ❌ | ❌ | ✅ | ✅ | ✅ |
| `houselights` `fog` `time` | ❌ | ❌ | ❌ | ✅ | ✅ |
| `announce` (broadcast as STAFF) | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Roles** see own role | ✅ | ✅ | ✅ | ✅ | ✅ |
| see the roster / grant VIP + Friend | ❌ | ❌ | ❌ | ✅ | ✅ |
| grant Admin | ❌ | ❌ | ❌ | ❌ | ✅ |
| grant God | ❌ | ❌ | ❌ | ❌ | ❌ *(code only)* |

Four rules doing the heavy lifting:

1. **Strictly-greater for anything targeting a player.** `actorRank > targetRank`,
   generalizing the existing "cannot kick another admin" check. Without this,
   Friend freezes the owner.
2. **Same command, two thresholds — self vs other.** `speed = {self = VIP, other = Admin}`
   rather than duplicate commands. Self-buffs are harmless in a sealed,
   unkillable room; that is the natural VIP perk tier.
3. **Reasoning behind the two shifts:** `custom` is the only remotely abusable
   public action, and `reset` is the one irreversible action in the system.
4. **`AllowInStudio` becomes a `StudioRole` knob** — set it to `"VIP"` to
   actually see the VIP panel instead of always testing as owner.

Panel by role: Visitor sees no panel (existing jukebox HUD only) · VIP → `Me` ·
Friend → `Me` `Music` `Venue` · Admin → `Me` `Music` `Players` `Buffs` `Venue`
`Roles` · God → all + `Danger`.

## Open questions worth settling before running

- `role_list` is the one place role data about *other* players reaches a client.
  It is gated at Admin, but if nothing about other players should ever
  replicate, drop the command and the Roles tab becomes grant-by-UserId only.
- The `Me` tab's heal/god buttons will be no-ops exactly like the current
  HEAL/GODMODE ones, since `NoDamage` already makes everyone unkillable. Worth
  deciding whether VIP's perk tier should be speed/jump only.

---

## The prompt

````
Replace the boolean admin gate in the Neyshi BAR place with a five-tier role
system. Read CLAUDE.md first — the Studio-only workflow, the Edit-vs-Play
datamodel trap, and the two architecture invariants all apply here.

## Rank model

Roles are numeric ranks so every check is one comparison, never a chain of
role-name equality tests:

    God 100  (owner)   Admin 80   Friend 60   VIP 40   Visitor 0

Visitor is the implicit default — no entry in any table means rank 0. There is
no "not a player" case that returns anything but 0.

## Files to change

**`ServerScriptService/Admin/AdminConfig`** — becomes pure data + policy, still
server-only, still never replicated.

- `Config.Roles = { God = 100, Admin = 80, Friend = 60, VIP = 40, Visitor = 0 }`
- One UserId table per role: `Config.GodIds`, `Config.AdminIds`, `Config.FriendIds`,
  `Config.VipIds`, each `[userId] = true`. Migrate the existing `8880830821`
  into `GodIds`. Assignment is manual only — no friends-list lookup, no
  gamepass check, no web calls, nothing that yields.
- Keep `AllowPlaceOwner = true`, resolving the place owner to **God**.
- Replace `AllowInStudio` with `Config.StudioRole = "God"` — the role granted to
  anyone testing in Studio, or `nil` to disable. Setting it to `"VIP"` must
  actually produce the VIP experience, which is the entire point of the knob.
  Keep the existing comment that `RunService:IsStudio()` is false on a live
  server so this cannot leak.
- `Config.Permissions` — the single table that drives everything. Entries are
  either a number (one threshold) or `{ self = n, other = n }` for commands that
  can target someone else:

      music_skip = 0,  music_stop = 0,  music_resume = 0,
      music_lock = 80,
      respawn = { self = 0,  other = 80 },
      speed   = { self = 40, other = 80 },
      jump    = { self = 40, other = 80 },
      heal    = { self = 40, other = 80 },
      god     = { self = 40, other = 80 },
      teleport_to = 60,   bring = 80,   freeze = 80,   kick = 80,
      ban = 100,  unban = 100,
      party = 60,  houselights = 80,  fog = 80,  time = 80,  announce = 80,
      role_list = 80,  role_grant = 80,  role_revoke = 80,

  Plus the RequestMusic actions, as their own knobs so the two policy shifts
  below are one-line edits and not buried in logic:

      MUSIC_PLAY_RANK   = 0    -- play / skip / stop, unchanged from today
      MUSIC_CUSTOM_RANK = 40   -- was open to everyone; VIP+ now
      MUSIC_ADD_RANK    = 60
      MUSIC_DELETE_RANK = 80
      MUSIC_RESET_RANK  = 100  -- was Admin; God only, it wipes the DataStore
      MUSIC_LOCK_BYPASS_RANK = 80

**`ServerScriptService/Admin/RoleService`** — new ModuleScript. Owns rank
resolution, runtime grants, and persistence. AdminConfig stays declarative.

- `RoleService.RankOf(player) -> number` — highest rank from any source: the
  config tables, place-owner, StudioRole, and any runtime grant. Reads only
  in-memory state, never yields, safe to call inside every handler.
- `RoleService.NameOf(player) -> string` — the role name for that rank.
- `RoleService.Can(player, command, isSelf) -> boolean` — resolves
  `Config.Permissions[command]`, picking `self`/`other` when it is a table.
  An unknown command name returns **false**, never true.
- `RoleService.OutranksTarget(actor, target) -> boolean` — strict `>`.
- `RoleService.Grant(actorPlayer, targetUserId, roleName)` / `.Revoke(...)` with
  the guard rails below. Returns `ok, message`.
- Persistence: DataStore `PubRoles`, key `Grants`, holding `[userId] = roleName`
  for runtime grants only — config-derived roles are never written. Load once in
  `Start()`, write on change, debounced. Every call `pcall`-wrapped and degrading
  to session-only exactly like MusicService does, so a Studio run without API
  access degrades quietly instead of erroring.
- Ban list: DataStore-backed set of UserIds, checked on `Players.PlayerAdded`
  and kicked. God-only to add or remove.

**Guard rails — these are the security surface, get them exactly right:**

1. Nobody may grant a role at or above their own rank. Admin grants VIP and
   Friend only.
2. Nobody may revoke from, or otherwise target, someone of equal or higher rank.
   Strictly greater, both directions.
3. **God is never grantable at runtime.** No command path assigns it; it comes
   only from `GodIds`, place-owner, or StudioRole.
4. Any command with a `target` payload runs `OutranksTarget` before doing
   anything. This generalizes the existing `"Cannot kick another admin"` check
   in `Commands.kick` — remove that special case once the general rule exists.
5. A config-derived role cannot be revoked by a runtime command; say so in the
   feedback message rather than silently failing.

**`ServerScriptService/Admin/AdminService`** — dispatch changes.

- In `Start()`, replace the blanket `if not AdminConfig.IsAdmin(player)` gate
  with a per-command `RoleService.Can(player, name, isSelf)` check, where
  `isSelf` is `payload.userId == player.UserId` or the payload has no target.
  Keep it inside the dispatch loop — per-call, never per-session (invariant 2).
- Rejections should send `AdminFeedback` saying the rank is insufficient, not
  return silently. A silent no-op is indistinguishable from a bug.
- Cooldown scales with rank: Visitor/VIP `0.35s` as now, Friend `0.2s`,
  Admin and God exempt.
- `Remotes.GetAdminStatus.OnServerInvoke` **stays and keeps returning a boolean**
  (`RankOf(player) >= 80`) — PubClient line ~449 and PubAdminClient line ~13
  both depend on it. Do not break the existing contract.
- New RemoteFunction `GetRoleInfo` in `ReplicatedStorage/PubRemotes`, returning
  **only the caller's own** `{ role = "VIP", rank = 40, can = { <command> = true, ... } }`.
  Build `can` by evaluating the permission table for that caller. The role tables
  and other players' roles never cross the wire — the client learns facts about
  itself and nothing else.
- New commands: `role_list` (roster of connected players + their role names,
  Admin+), `role_grant`, `role_revoke`, `ban`, `unban`.

**`ServerScriptService/MusicService`** — five `isAdmin` decisions around
lines 428–470 become rank comparisons against the `MUSIC_*_RANK` knobs:
`delete`, `reset`, `add`, the locked-jukebox bypass, and the
`CUSTOM_AUDIO_ADMIN_ONLY` branch. Delete the now-redundant
`CUSTOM_AUDIO_ADMIN_ONLY` constant, since `MUSIC_CUSTOM_RANK` supersedes it —
and update the config table in CLAUDE.md to match. Keep the existing behavior
that curation actions skip the general cooldown.

**`StarterPlayer/StarterPlayerScripts/PubAdminClient`** — build from `GetRoleInfo`
instead of `GetAdminStatus`. Bail out entirely at Visitor. Tabs by role:

    VIP     Me
    Friend  Me · Music · Venue
    Admin   Me · Music · Players · Buffs · Venue · Roles
    God     all of the above · Danger   (playlist reset, ban/unban)

Build a control only when `roleInfo.can[command]` is true — hiding a button is
cosmetic, the server check is the real gate, but a panel full of buttons that
silently fail is worse than a smaller panel. Show the caller's role name in the
panel header. `Me` is the self-targeting version of the existing Buffs controls,
always aimed at `LocalPlayer`.

Two UI traps from CLAUDE.md apply: `addTab` sets `LayoutOrder`, and
`UIListLayout.SortOrder` is already `LayoutOrder` in the tab bar — keep it that
way when adding tabs, or they re-sort alphabetically. And never name a new
instance `Remove`, `Destroy`, `Clone`, `Parent`, or `Name`.

**`StarterPlayer/StarterPlayerScripts/PubClient`** — the delete button at
line ~355 currently keys off `isAdmin`; switch it to `roleInfo.can.music_delete`.

## Working method

Stop any playtest before editing — `start_stop_play(false)`, then
`datamodel_type: "Edit"`. Edits made in Play mode are discarded.

Prefer exact-string splices (`string.find(src, needle, 1, true)` then slice) over
Lua patterns, and **report which splices hit** so a silent miss is not mistaken
for success.

## Verify before reporting done

1. `start_stop_play(true)` then `get_console_output` — empty means clean.
2. From the `Client` datamodel, invoke `GetRoleInfo` and confirm the payload
   contains only the caller's own role and no UserId tables.
3. Fire `RunAdminCommand` directly from `Client` with a command the current role
   should *not* have, and confirm the server refuses it — this is the check that
   proves the gate is server-side and not the hidden GUI.
4. Set `Config.StudioRole = "VIP"`, replay, and confirm the panel drops to the
   `Me` tab only. Restore it to `"God"` afterward.
5. Confirm a rank cannot act on an equal rank: two Admin-ranked UserIds, one
   tries to kick the other.

Report what you verified and what you did not. Do not add a Rojo or filesystem
workflow — the owner chose Studio-only deliberately.
````

## Current state this was written against

Read from the live place, so the command names are real rather than guessed.

- `RunAdminCommand` → `music_skip` `music_stop` `music_resume` `music_lock`
  `kick` `teleport_to` `bring` `freeze` `speed` `jump` `heal` `god` `respawn`
  `party` `houselights` `time` `fog` `announce`
- `RequestMusic` → `play` `skip` `stop` `custom` `add` `delete` `reset`
- Panel tabs: Music / Players / Buffs / Venue
- Gate is one boolean, `AdminConfig.IsAdmin`, re-checked per call
- `AdminConfig.UserIds` holds a single entry, `8880830821`
