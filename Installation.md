# Installation

Jaymod runs on the server. Players connect with a standard ET Legacy client — **no mod installation is required on the client side**: the client downloads the Jaymod pk3 from the server automatically (keep `sv_allowDownload 1` and `sv_pure 1`).

---

## Requirements

| Platform | Minimum |
|---|---|
| Linux | x86 32-bit, GLIBC 2.3.2+, Pentium III 600 MHz |
| Windows | 98/ME/2000/XP, Pentium III 600 MHz, DirectX 8.1+ |
| ET version | 2.60b (ET Legacy recommended) |

---

## Step 1 — Download

Download the latest release from the [Releases page](https://github.com/martijndhondt/jaymod/releases).

The release archive (`jaymod-<version>.tar.gz`, e.g. `jaymod-2.2.5.tar.gz`) works for both Windows and Linux servers:

```
jaymod-2.2.5/
  jaymod-2.2.5.pk3      ← mod assets + client libraries for Windows and Linux players
  qagame_mp_x86.dll     ← Windows server game module
  qagame.mp.i386.so     ← Linux server game module
  jaymod.cfg            ← example server config
  server.cfg
  mapscripts/           ← extended mapscripts
  linux/                ← serverctl and convert_shrub helper scripts
```

The pk3 and both server modules are also attached to each release as separate files.

> Since **2.2.5** the pk3 carries the real version in its name. Releases up to 2.2.4 were all named `jaymod-2.2.0.pk3`, and their archive contained only one platform's client libraries — use 2.2.5 or later.

---

## Step 2 — Create the server directory layout

Create a dedicated user account for the server (recommended on Linux):

```bash
useradd -m etserver
```

Set up the directory structure:

```
etlegacy/
  etmain/
  jaymod/
    jaymod/mapscripts/   ← optional extended mapscripts
    jaymod/mapconfigs/   ← optional per-map configs
  log/
```

---

## Step 3 — Install the mod files

Copy the contents of the release archive into the `jaymod/` folder:

```
etlegacy/jaymod/
  jaymod-2.2.5.pk3
  qagame_mp_x86.dll   (Windows server)
  qagame.mp.i386.so   (Linux server)
  jaymod.cfg
  server.cfg
  mapscripts/
```

Keep **only one** `jaymod-*.pk3` in this folder; every pk3 present is offered to clients.

Remove any stale `etconfig.cfg` files that may override your settings:

```bash
rm -f etmain/etconfig.cfg jaymod/etconfig.cfg
rm -f ~/.etwolf/etmain/etconfig.cfg ~/.etwolf/jaymod/etconfig.cfg
```

---

## Step 4 — Configure the server

Edit `jaymod.cfg`. See [[Configuration & Cvars]] for the full reference. A minimal starting config:

```
// jaymod.cfg
set sv_hostname     "My Jaymod Server"
set g_motd          "Welcome to my server!"
set g_friendlyFire  1
set g_announceHP    1
set g_dynamiteTimer 1

// Admin system
set g_admin         1

// XP Save
set g_xpSave        1
set g_xpSaveTimeout "1h"

// Map rotation
set d1 "map supplydepot"
set d2 "map goldrush"
set d3 "map battery"
vstr d1
```

---

## Step 5 — Start the server

### Linux

```bash
./etlded +set fs_game jaymod +exec jaymod.cfg
```

### Windows

```bat
etlded.exe +set fs_game jaymod +exec jaymod.cfg
```

Use a startup script (e.g. `serverctl`) to manage start/stop/restart — see [[Server Operation]].

---

## Step 6 — Grant yourself admin access

Connect to the server, then from the **server console**:

```
!useredit <yourname> level 100
```

This gives your account the highest admin level. See [[Admin System]] for the full privilege model.

---

## Step 7 — OmniBot (optional)

To enable AI bots add to your config:

```
set g_OmniBotEnable 1
set g_OmniBotPath   "jaymod/omni-bot"
```

Bots join automatically when the map loads. See [[OmniBot]] for details.

---

## Upgrading from a previous version

1. Shut down the server
2. Back up `user.db`, `level.db`, `map.db` and your configs
3. Replace `qagame.mp.i386.so` / `qagame_mp_x86.dll` with the new versions
4. **Delete the old `jaymod-*.pk3`** and copy in the new one (the file name changes with every version since 2.2.5)
5. Remove `etconfig.cfg` files
6. Start the server

Players download the new pk3 automatically on their next connect.

### Players: loading Jaymod from the Mods menu

When connecting to a server nothing needs to be done. Only when starting Jaymod from the client's **Mods** menu (without connecting) can an outdated local copy be picked. If that happens, remove older `jaymod-*.pk3` files and the extracted `cgame_mp_x86.dll` / `ui_mp_x86.dll` from the `jaymod` folder in the ET Legacy profile (e.g. `Documents\ETLegacy\jaymod` on Windows).

> **Note:** If upgrading from pre-2.1.0, `g_xpSave` changed from a filename to a `0`/`1` toggle, and `g_censor` changed from a word-list to a `0`/`1` toggle (words now in `censor.db`). Use the `convert_shrub` Perl script to migrate `shrubbot.cfg` to the new database format.
