# Zombie Stats

Zombie Stats is a tracking and analytics system for Call of Duty Zombies servers running on IW4MAdmin. It captures in-game telemetry (kills, downs, revives, points, power-ups, economy actions, and more) and surfaces the data through the web interface and REST API.

## Supported Games

| Game | Platform | Gametypes |
|------|----------|-----------|
| World at War (T4) | Plutonium | `zom`, `cmp` |
| Black Ops (T5) | Plutonium | `zclassic`, `zstandard` |
| Black Ops II (T6) | Plutonium | `zclassic`, `zstandard`, `zcleansed`, `zgrief` |

IW4MAdmin automatically detects zombie servers based on game and gametype. No manual configuration is required.

## What's Tracked

The GSC scripts installed on your game server emit telemetry for the following events:

| Event | T4 | T5 | T6 |
|-------|:--:|:--:|:--:|
| Zombie Kills | Yes | Yes | Yes |
| Zombie Damage | Yes | Yes | Yes |
| Player Deaths | Yes | Yes | Yes |
| Downs | Yes | Yes | Yes |
| Revives | Yes | Yes | Yes |
| Perk Purchases | Yes | Yes | Yes |
| Power-up Grabs | Yes | Yes | Yes |
| Weapon Purchases | Yes | Yes | Yes |
| Pack-a-Punch | Yes | Yes | Yes |
| Mystery Box (Take/Pass/Teddy) | Yes | No | Yes |
| Door Purchases | Yes | Yes | Yes |
| Trap Activations | Yes | Yes | Yes |
| Auto Turrets | No | Yes | No |
| Buildables | No | No | Yes |
| Round Progress | Yes | Yes | Yes |
| Points Earned/Spent | Yes | Yes | Yes |

> **Note:** Mystery Box tracking is disabled on T5 due to timing issues with the game's internal state management. All other events are fully supported.

## Free vs Premium

### Free (Zombie Stats Plugin)

The free Zombie Stats plugin is included with IW4MAdmin and provides:

- **Basic stat bridging** — zombie kills, damage, and deaths are converted to standard Stats plugin events, giving you K/D ratios and hit location tracking on zombie servers
- **Live round tracking** — current round number is displayed on the server in the web interface and API (`zombieRoundNumber` field)
- **Zombie server identification** — servers running zombie gametypes are flagged in the API (`isZombieServer` field)

The free plugin requires the GSC scripts to be installed on your game server. Without the scripts, IW4MAdmin cannot receive zombie telemetry.

### Premium ([Zombie Stats Premium](https://store.raidmax.org/plugins))

Zombie Stats Premium unlocks the full analytics suite:

- **Leaderboards** — ranked by highest round, filterable by game, map, and player count
- **Map Records** — track records across all maps (highest round, most kills, best economy, etc.)
- **Match History** — per-player match history with round-by-round stat breakdowns
- **Event Timeline** — visual timeline of every match event (downs, power-ups, box hits, perks) with filtering and zoom
- **Match Detail** — full multi-player match view with per-player stats, round breakdowns, and event timelines
- **In-Game Announcements** — configurable broadcasts for broken records, personal bests, round milestones, and match summaries
- **REST API** — programmatic access to all leaderboard, match history, and record data (see [API Endpoints](#api-endpoints) below)
- **Advanced Player Stats** — zombie-specific metrics on player stat pages (replacing the "Available with Zombie Stats Premium" notice)

## Installation

### 1. Install the GSC Scripts

Copy the appropriate script for your game to your Plutonium server's scripts directory:

| Game | Script | Destination |
|------|--------|-------------|
| T4 (WaW) | `_zm_stats_t4.gsc` | `%LOCALAPPDATA%\Plutonium\storage\t4\raw\scripts\sp\` |
| T5 (BO1) | `_zm_stats_t5.gsc` | `%LOCALAPPDATA%\Plutonium\storage\t5\scripts\sp\zom\` |
| T6 (BO2) | `_zm_stats_t6.gsc` | `%LOCALAPPDATA%\Plutonium\storage\t6\scripts\zm\` |

Or run `deploy.bat` from the `GameFiles` directory to deploy all scripts at once.

> The Zombie Stats GSC scripts are independent of the Game Interface scripts. You do not need the Game Interface installed for Zombie Stats to work.

### 2. Install the Premium Plugin (Optional)

Purchase [Zombie Stats Premium](https://store.raidmax.org/plugins) and place the plugin DLL in your IW4MAdmin `Plugins` directory. The premium features activate automatically on next restart — no additional configuration is needed.

### 3. Restart

Restart your game server (to load the GSC script) and IW4MAdmin (to detect the plugin). Zombie data will start flowing as soon as players connect to a zombie match.

## Web Interface

### Leaderboard

The Zombie Leaderboard page (`/stats/zombies`) shows ranked matches filtered by game, map, and player count. Each entry can be expanded to view full match detail with per-player stats and event timelines.

A records marquee at the top displays notable map records (highest round, most kills, etc.).

> The leaderboard page is only available when Zombie Stats Premium is installed. Without it, the page returns a 404.

### Match History

Each player's stat page includes their zombie match history with:

- Round-by-round breakdowns (kills, deaths, downs, revives, points, duration per round)
- Interactive event timeline with category filtering (Critical, Power-ups, Economy, All)
- Timeline zoom (1x to 5x) for detailed inspection

### Player Stats

With Premium installed, player stat pages on zombie servers show zombie-specific metrics instead of the standard multiplayer stats. Without Premium, a notice is shown directing users to the store.

## API Endpoints

### Free Endpoints

Zombie information is included in existing API responses:

**`GET /api/server`** — server list includes:
- `isZombieServer` (bool) — whether the server is running a zombie gametype
- `zombieRoundNumber` (int, nullable) — current round number if a match is in progress

### Premium Endpoints

All premium endpoints are under `/api/zombie`. They return `404 Not Found` when the Premium plugin is not installed.

#### Leaderboard Metadata

```
GET /api/zombie/leaderboard/metadata
```

Returns available games, maps, and player counts for populating leaderboard filters.

#### Leaderboard Entries

```
GET /api/zombie/leaderboard?game={game}&mapId={mapId}&playerCount={playerCount}&offset={offset}&count={count}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `game` | enum | required | Game code (e.g. `T4`, `T5`, `T6`) |
| `mapId` | int | required | Map identifier from metadata |
| `playerCount` | int | required | Player count filter |
| `offset` | int | `0` | Pagination offset |
| `count` | int | `25` | Page size (max 100) |

Returns ranked leaderboard entries with player stats per match.

#### Map Records

```
GET /api/zombie/leaderboard/records?game={game}&mapId={mapId}
```

Returns stat records for a specific map across all player counts (e.g. "Highest Round", "Most Kills").

#### Match Detail

```
GET /api/zombie/match/{matchId}
```

Returns full match detail with all players' stats, round breakdowns, and event timelines.

#### Player Match History

```
GET /api/zombie/client/{clientId}/history?serverEndpoint={serverEndpoint}&offset={offset}&count={count}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `clientId` | int | required | Player's client ID |
| `serverEndpoint` | string | `null` | Filter by server (optional) |
| `offset` | int | `0` | Pagination offset |
| `count` | int | `10` | Page size (max 50) |

Returns the player's recent zombie matches with round breakdowns and event timelines.

## FAQ

### Do I need the Game Interface scripts for Zombie Stats?

No. The Zombie Stats GSC scripts are completely independent. They communicate directly with IW4MAdmin through the game log.

### Why is Mystery Box tracking missing on T5?

T5's internal mystery box state management has timing issues that cause inaccurate tracking (rapid re-pulls appear as a single use, and teddy detection conflicts with fast interactions). Box tracking is disabled on T5 to avoid reporting incorrect data.

### Can I use the API without Premium?

The free server API (`/api/server`) includes `isZombieServer` and `zombieRoundNumber` for all zombie servers. The dedicated zombie endpoints (`/api/zombie/*`) require Premium — they return 404 without it.

### What happens if I uninstall Premium?

IW4MAdmin continues to work normally. The free plugin still bridges basic stats. Existing data in the database is preserved, but leaderboards, match history, and the zombie API endpoints become unavailable until Premium is reinstalled.

### Do I need to configure anything?

No. Both the free and premium plugins auto-detect zombie servers by gametype and start processing events automatically. Premium includes optional configuration for in-game announcements (record broadcasts, round milestones, match summaries) which can be adjusted in the plugin settings.

### How do I access the leaderboard?

Navigate to `/stats/zombies` in the web interface, or use the "Zombie Leaderboard" link in the navigation menu. This page is only present when Premium is installed.
