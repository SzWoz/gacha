<div align="center">

# 🎰 Signal Search

**A fan-made gacha simulator with a playable 3D arena.**

Pull for agents, W-Engines and Bangboo on limited and standard banners, watch the 3D reveal,
build your collection, then take your agents into a hack-and-slash arena to earn more pulls.
Runs fully in the browser, no backend.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![Motion](https://img.shields.io/badge/Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

<a href="docs/media/signal-search-trailer.mp4"><img src="docs/media/signal-search.webp" alt="Signal Search gameplay" width="720" /></a>

**[▶ Watch the trailer](docs/media/signal-search-trailer.mp4)**

</div>

## ✨ Features

- 🎟️ **Banners** – limited and standard banners with 1× and 10× pulls
- 🌀 **3D pull sequence** – warp scene and hero reveal in Three.js, animated result cards
- 📚 **Collection & history** – every item you own and every pull you made
- ⚔️ **Arena** – a 3D action mode with combos, dodges, ranged weapons, enemy waves and bosses,
  playable with keyboard and on mobile (touch controls, landscape mode); rewards top up your currency
- 💾 **Local save** – currency, pity, collection and history are kept in `localStorage`

## 🎲 Pull rates

| | Rate | Pity |
| --- | --- | --- |
| **S-rank** | 0.6% base | soft pity from pull 74 (+6% per pull), hard pity at 90 |
| **A-rank** | 9.4% | guaranteed every 10 pulls |

- Limited banners: 50/50 on the featured S (losing it guarantees the next one), 50/50 on the featured A
- Pity is shared between limited banners and kept separately for the standard banner

## 🚀 Getting started

```bash
npm install
npm run dev
```

## 🧩 Custom roster

The roster is generated from the files in `public/`:

```
public/agents/<rank>-rank/<Name>.png      → agents
public/w-engines/<rank>-rank/<Name>.png   → W-Engines (gear)
public/bangboo/<rank>-rank/<Name>.png     → Bangboo
```

The file name (without the extension) is the item's name: add or remove a file and the roster
updates itself. Extra data (element, role, quote…) goes in `src/data/agentMeta.ts`, banners in
`src/data/roster.ts`. An item without an image gets a procedurally generated portrait.

## 🗂️ Project structure

```
src/
  components/   banner view, pull sequence, result cards, collection, history
  three/        background, warp and hero-reveal scenes
  game/         the arena: engine, world and city generation, avatars, enemies, weapons
  lib/          gacha logic (rates, pity), save store, sound effects
  data/         roster and banners
```

---

<sub>A non-commercial fan project inspired by Zenless Zone Zero. Not affiliated with or
endorsed by HoYoverse; all game names and artwork belong to their respective owners.</sub>
