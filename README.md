<h1 align="center">Jannik Herter</h1>

<p align="center">Software developer · open source fan · building <a href="https://openwebmap.org">OpenWebMap</a> with AI agents</p>

<p align="center">
  <a href="https://openwebmap.org"><img alt="openwebmap.org" src="https://img.shields.io/badge/openwebmap.org-live-16a34a?style=for-the-badge&logo=openstreetmap&logoColor=white"></a>
  <a href="https://github.com/JannikHerter/openwebmap"><img alt="OpenWebMap stars" src="https://img.shields.io/github/stars/JannikHerter/openwebmap?style=for-the-badge&logo=github&label=OpenWebMap&color=2563eb"></a>
  <a href="https://beamcam.org"><img alt="beamcam.org" src="https://img.shields.io/badge/beamcam.org-download-0f766e?style=for-the-badge&logo=android&logoColor=white"></a>
</p>

## About me

I'm a **Fachinformatiker für Anwendungsentwicklung** from Germany. Don't let the long name fool you: it is the German state-certified (IHK) apprenticeship for software developers. I work as a backend developer, mostly with Python.

I'm an **open source fan**. I believe the tools we use every day, like a map, should be open, private and owned by everyone.

I use **AI agents to push the limits of what is possible for open source**. The agents ([Claude Code](https://claude.com/claude-code) and [Codex](https://openai.com/codex/)) write most of the code. I decide what to build, shape the architecture, write down the decisions and run the servers.

I want to use AI to get better myself and to make the world a bit better. Not to turn a one-line email into twenty lines, so that the person on the other end asks their agent to make it one line again.

<br>

## 🗺️ OpenWebMap

<table>
<tr>
<td width="64" valign="top"><img src="assets/openwebmap-icon.svg" width="56" alt="OpenWebMap icon"></td>
<td>

**An open-source, web-first alternative to Google Maps, built on OpenStreetMap, with live traffic from public open data.**<br>
No account, no tracking, no ads. Germany, the Netherlands, Belgium, Luxembourg, Austria, Switzerland and Liechtenstein.

[**Open the map →**](https://openwebmap.org) · [Source code](https://github.com/JannikHerter/openwebmap) · [Android app](https://github.com/JannikHerter/openwebmap/releases)

</td>
</tr>
</table>

<a href="https://openwebmap.org/#map=11.2/52.36/4.9">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/openwebmap-traffic-dark.webp">
    <img alt="OpenWebMap showing live traffic speeds on the roads of Amsterdam" src="assets/openwebmap-traffic-light.webp" width="100%">
  </picture>
</a>
<p align="center"><sub>Live traffic in Amsterdam, measured by the Dutch road authority and drawn on OpenWebMap</sub></p>

<table>
<tr>
<td width="33%" valign="top">

### 🚦 Live traffic
Closures, roadworks, jams and measured speeds from the road authorities of Germany, the Netherlands, Belgium and Luxembourg. The router uses them.

</td>
<td width="33%" valign="top">

### 🧭 Directions
Car, truck, bike, walking and wheelchair routes. Public transport connections. Turn-by-turn navigation with voice, right in the browser.

</td>
<td width="33%" valign="top">

### 📱 Android app
A native app with Android Auto and offline regions. No Google Play Services needed.

</td>
</tr>
<tr>
<td valign="top">

### 🔒 Private by design
No account. Saved places stay on your device. Live location sharing is end-to-end encrypted.

</td>
<td valign="top">

### 🌦️ Rain radar
Rain radar and official weather warnings from the national weather services, also along your route.

</td>
<td valign="top">

### ⚡ EV charging
Live charger availability, plug filters and charging stops planned on long drives.

</td>
</tr>
</table>

<details>
<summary><b>How it is built</b></summary>
<br>

```mermaid
flowchart LR
    B[Browser and Android app] --> G[Caddy gateway]
    G --> T[Vector tiles<br/>PMTiles]
    G --> S[Search<br/>own geocoder]
    G --> R[Routing<br/>Valhalla]
    G --> P[Public transport<br/>MOTIS]
    G --> TR[Traffic service]
    F[Open traffic feeds<br/>from road authorities] --> TR
    TR -- live speeds and closures --> R
```

Every major decision is written down as an [architecture decision record](https://github.com/JannikHerter/openwebmap/tree/main/docs/decisions).

</details>

<br>

## 📷 Beamcam

<table>
<tr>
<td width="64" valign="top"><img src="assets/beamcam-icon.svg" width="56" alt="Beamcam icon"></td>
<td>

**Use your Android phone as a wireless webcam for Linux and Windows.**<br>
Private: the video goes straight from your phone to your computer over your Wi-Fi. Nothing is uploaded.

[**Download →**](https://beamcam.org) · [Source code](https://github.com/JannikHerter/beamcam)

</td>
</tr>
</table>

<br>

## 🤖 How I work with AI agents

```mermaid
flowchart LR
    I[💡 Idea or bug] --> D[📝 Plan and<br/>decision record]
    D --> A[🤖 Agent writes<br/>the code]
    A --> PR[🔀 Pull request]
    PR --> V[✅ CI tests]
    V -- fails --> A
    V -- passes --> L[🚀 Deploy and run]
```

- **I stay in charge.** I set the goal and the direction, the agents do the typing. Changes land as pull requests and have to pass the CI tests.
- **Decisions are written down.** Architecture decisions are ADRs. Project words are in a glossary. The rules for agents are in `AGENTS.md`.
- **Open by default.** The code, the plans and the decisions are public, so anyone can check how it was made.

<br>

## 🧰 Toolbox

**At work and in my projects**<br>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
<img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white">
<img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
<img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
<img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">

**AI agents**<br>
<img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white">
<img alt="Codex" src="https://img.shields.io/badge/Codex-000000?style=flat-square&logo=openai&logoColor=white">

**Maps and open data**<br>
<img alt="OpenStreetMap" src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white">
<img alt="MapLibre" src="https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=maplibre&logoColor=white">
<img alt="Valhalla" src="https://img.shields.io/badge/Valhalla_routing-555555?style=flat-square">
<img alt="MOTIS" src="https://img.shields.io/badge/MOTIS_transit-555555?style=flat-square">
<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white">

<br>

<p align="center"><b>You can hire me :)</b><br>
<a href="mailto:linuxisbetter@tutamail.com">linuxisbetter@tutamail.com</a></p>

<p align="center"><sub>🗺️ Built on open data · shared as open source · made in Baden-Württemberg</sub></p>
