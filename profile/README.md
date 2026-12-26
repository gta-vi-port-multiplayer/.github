# 👥 GTA VI Port Multiplayer — Session Sync for Two to Eight

### 🌴 Port Mod | Host, Invite & Vehicle Sync | Windows PC (port build)

<p align="center">
  <strong>👥 GTA VI PORT MULTIPLAYER 👥</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="GTA VI Port Multiplayer Download" width="520">
  </a>
</p>

<p align="center">
  <sub>Download count: 1 184+</sub>
</p>

<p align="center">
  <strong>Hosted Sessions • Invite Joins • Player Sync • Vehicle Sync</strong>
</p>

## 🔥 Overview

GTA VI shipped without an online mode, and the port inherited that. There is no GTA Online to open, no character to migrate, and no server picker — which is why every multiplayer attempt around the game so far has been a third-party layer bolted onto story mode. This one is that layer: a host runs a session on their own instance, friends join by invite, and players, vehicles and the wanted level are synced between them.

The sync model is peer-to-peer with a host authority, so the host's world is the truth — weather, clock and traffic follow them, and a joining player spawns at the host's location rather than a lobby. Everything on foot and behind a wheel is synced; peds and AI traffic are local, which is the compromise that keeps the traffic volume workable. Voice sits outside it, on whatever the group already uses.

Expect the honest weaknesses: desync in a high-speed chase, a host's disconnect ending the session, and a hard version lock where every player has to be on the same port build and same mod build. It is a co-op sandbox, not a competitive one — a race is a race only because everyone agrees not to cut the corner.

## 🔗 Sessions

- 🔗 **Session Hosting** — A host opens a session from the menu and shares an invite code, with the world state as it stands on their side. Port forwarding is handled by the code rather than manual router work.
- 📋 **Session Browser** — Public sessions are listed with map position, player count and build version, so a join rarely lands on a mismatch.
- 🚪 **Invite Joins** — Direct joins accept a code pasted into the menu, with a build check before the handshake completes.

## 🚗 Sync

- 🚗 **Vehicle Sync** — Spawned and driven vehicles are replicated with position, velocity and damage state, which is the part a chase depends on.
- 🏃 **Player Sync** — Player transforms, weapons and health replicate at a fixed rate, with interpolation on the receiving side instead of raw snapping.
- ⭐ **World State** — Weather, clock and wanted level follow the host, so a session does not argue about the time of day.

## 🧩 Limits & Setup

- 🧩 **Version Lock** — Every player needs the same port build and the same mod build; the menu refuses a join on a mismatch rather than desyncing later.
- 📡 **Desync Notice** — A connection-quality indicator runs in the corner, and a client above the threshold is flagged before a chase rather than during it.
- 🧯 **Host Drop** — A host disconnect migrates the session if a second player has the full state, otherwise it closes and says so. Nothing is silently lost.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — no online mode exists in the game itself
- **Platform:** Windows 10 / 11, x64 against port build 1.0.2.1
- **Category:** Port mod — peer-to-peer sessions
- **Release status:** Multiplayer build, port-build specific
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the port authors

GTA VI Port Multiplayer | GTA VI port multiplayer | GTA 6 multiplayer mod | GTA VI co-op port | GTA VI port online | GTA VI multiplayer download | GTA 6 PC port co-op | GTA VI session mod
