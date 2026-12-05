## Talking to it

Type `@ai` followed by your request in game chat:

```
@ai build 30/min red science
@ai add solar power
@ai what is limiting my research?
```

The agent replies in chat with the prefix set in the mod settings. It also reacts to events such as power shortages
and attacks, unless it runs with `chat_only` (see [[Model Providers]]). To limit who may use it, list player names
in `allowed_players` under `[agent]` in `config.toml`.

## Chat commands

| Command | What it does |
|---|---|
| `/fai-status` | Mod version, build mode, safety margin, the AI character and its position, running and blocked jobs |
| `/fai-help` | Quick-start hints and the map tags |
| `/fai <JSON>` | The channel the commander uses over RCON; admins and RCON only, not meant for players |

The text of these commands and the welcome line is currently in Chinese. The mod settings are translated into
English.

## Map tags

Place map tags (the map's tag tool) to steer the AI:

| Tag text | Meaning |
|---|---|
| `[AI_ZONE]` | An area where the AI may build |
| `[NO_AI]` | An area the AI must never build in |
| `[TAP:iron-plate]` | One of your production lines the AI may take this item from; use any item name |

## Build modes

| Mode | What happens |
|---|---|
| `ghost` (default) | The AI places ghosts; you or your robots build them |
| `character` | The AI engineer mines, crafts and walks over to build, with no cheats |
| `character_free` | The AI engineer walks over and builds, without gathering materials |
| `instant` | Buildings appear immediately, with no materials and no research waits; for testing |

Set the mode with `fai setup --mode`, `build_mode` in `config.toml`, or in game. Once you change it in game, that save
follows the in-game setting and `config.toml` no longer applies. Construction already queued finishes in its
original mode.

## Mod settings

**Settings → Mod settings → Map**. Changes apply immediately.

| Setting | Default | Notes |
|---|---|---|
| Default build mode | `ghost` | See above |
| Safety margin from player buildings (tiles) | 2 | 0 to 16 |
| Allow cheat agent actions (give / teleport) | off | For sandbox testing only |
| AI character auto-resupply from chests | on | In character mode, fetch missing materials from nearby supply chests or a mall |
| AI character auto hand-craft missing items | on | Hand-craft small components when the chests are empty |
| AI character auto-defend & flee from heavy threats | on | Shoot small biters, flee from spawners, Demolishers and Stompers |
| AI character auto-respawn delay (seconds, 0=off) | 10 | Respawns at home and keeps its task queue; 0 to 300 |
| AI chat prefix | `[AI 工程师]` | Shown before the AI's chat messages |
| Show quick-start hint on join | on | One line pointing to `/fai-help` and `/fai-status` |

## What it will and will not do

- It builds only on empty ground or over trees and rocks, keeps the safety margin from player buildings, respects
  `[NO_AI]`, and never removes or changes your entities.
- Commands go through the mod's `/fai` channel, which keeps achievements enabled. The `silent-command` transport
  disables achievements for that save; see [[Configuration]].
- Virtual engineers are only added when a player asks for them, up to `max_engineers_per_planet` (default 8) per
  planet. The AI never spawns more on its own.
- The mod is deterministic, so friends can join and leave while the AI builds.
- Each save keeps a build ledger in the `server/` folder. Back it up together with the save.
