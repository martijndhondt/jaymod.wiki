# Jaymod

Jaymod is a server-side mod for **Enemy Territory (ET Legacy)**. It extends the base game with a rich administration system, quality-of-life gameplay features, advanced hitboxes, XP persistence, bot support, and server management tools — all without requiring any client-side installation.

## Navigation

| Page | Description |
|---|---|
| [[Installation]] | Download, install and start your server |
| [[Server Operation]] | Start, stop, reload and monitor the server |
| [[Admin System]] | Admin levels, privileges, commands and user management |
| [[Features]] | Gameplay features: playdead, poison, knives, sprees and more |
| [[Hitmode]] | Hitbox modes, antilag and hit registration |
| [[XP Save]] | Persist player XP across map changes and sessions |
| [[OmniBot]] | AI bot integration |
| [[Configuration & Cvars]] | Full cvar reference for server administrators |

## Releases

| Version | Tag | Highlights |
|---|---|---|
| [2.2.5](https://github.com/martijndhondt/jaymod/releases/tag/v2.2.5) | `v2.2.5` | Versioned pk3, one package for Windows + Linux, memory-safety fixes, quieter server log |
| [2.2.4](https://github.com/martijndhondt/jaymod/releases/tag/v2.2.4) | `v2.2.4` | Widescreen and ultrawide support |
| [2.2.3](https://github.com/martijndhondt/jaymod/releases/tag/v2.2.3) | `v2.2.3` | Configurable announce-HP position |
| [2.2.2](https://github.com/martijndhondt/jaymod/releases/tag/v2.2.2-etlegacy) | `v2.2.2-etlegacy` | Built-in dynamite countdown timer |
| [2.2.1](https://github.com/martijndhondt/jaymod/releases/tag/v2.2.1-etlegacy) | `v2.2.1-etlegacy` | Built-in announce-HP on kill |
| [2.2.0](https://github.com/martijndhondt/jaymod/releases/tag/v2.2.0-etlegacy) | `v2.2.0-etlegacy` | OmniBot ABI fix, GCC/MinGW support, GitHub Actions CI |

## Feature Highlights

- **Admin system** — fine-grained privilege levels with per-command ACLs, banning, muting, greeting and user database
- **Hitmode** — six hitbox modes (entity → oriented) with antilag for all bullet weapons
- **XP Save** — persist XP between maps with configurable timeouts and caps
- **Playdead** — fool enemies by faking death
- **Poison syringes** — medic slot #4 poisons targets; compounding effects, antidote via health packs
- **Corpse drag** — pull teammate bodies to safety
- **Throwing knives & poison knives** — throwable with hold-time power control
- **S-mines / Gas mines** — level-5 engineer bonus weapons
- **Goomba kills** — land on enemies for fall-damage kills
- **Panzer War / Sniper War** — fun server modes
- **Killing sprees** — Unreal-style streak announcements and sounds
- **Private messaging** — player-to-player `/pm` command
- **Watermarks** — server logo on player screens
- **Shoutcasting** — enhanced spectator mode with passwords
- **Announce HP** — center-print showing killer's remaining HP to the victim
- **Dynamite timer** — per-second countdown for planted dynamite
- **Widescreen & ultrawide** — HUD follows the real screen edges; menus stay undistorted in 4:3

## Credits

Jaymod was created by **Jaybird**. Thanks to Clan FU, Zinx Verituse (hitmode architecture), Mr.Mxyzptlk (C++ conversion), Meyerinchains (M97 model), the Omni-bot team, ETPub, Bani / Shrubbot, Splash Damage (Enemy Territory) and id Software.
