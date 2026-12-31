<p align="right"><b>English</b> | <a href="README.kr.md">한국어</a></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="Gilmong app icon" />
</p>

<h1 align="center">Gilmong</h1>

<p align="center">
  <b>Wander through a lucky dream and fall asleep to ASMR, with no sign-up</b>
</p>

<p align="center">
  <a href="https://hello-gilmong.pages.dev"><b>▶ Open Gilmong</b></a> ·
  <a href="https://yejiyeo.github.io/gilmong-showcase/assets/guide-ko.mp4"><b>User guide video (Korean)</b></a>
</p>

<p align="center">
  <a href="https://yejiyeo.github.io/gilmong-showcase/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="Watch the Gilmong user guide video" /></a>
</p>

---

## At a glance

| | |
|---|---|
| **Period** | Since Dec 30, 2026, still improving (solo) |
| **Type** | Personal portfolio project · planning, design, development and deployment |
| **Platforms** | Web app (PWA) for desktop and mobile browsers |
| **Stack** | TypeScript · Vite · Canvas 2D · WebSocket · Cloudflare Pages / Workers / Durable Objects · Service Worker |
| **Source code** | Private repository. Review access is available on request. |

## What it is

*Gilmong* (길몽) is Korean for a lucky dream. In Korea, dreaming of poop means money is coming, and dreaming of pigs means fortune.
Gilmong lets you **walk around inside those dreams, then turn on the sound and drift off**. There is no sign-up and no chat.

| <img src="assets/poop-field.png" width="150" alt="Rolling in the poop field"/> | <img src="assets/pig-pen.png" width="150" alt="Resting together in the pig pen"/> | <img src="assets/great-handshake.png" width="150" alt="Shaking hands with King Sejong"/> | <img src="assets/selfie.png" width="150" alt="A selfie together"/> | <img src="assets/river.png" width="150" alt="A fish in the golden river"/> | <img src="assets/asmr.png" width="150" alt="ASMR player"/> |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Poop field | Pig pen | Hidden heroes | Selfie | Golden river | ASMR |

<sub>Screens from the live service. The other visitors shown were connected for filming.</sub>

## Features

| Feature | Description |
|---|---|
| **A dream for each region** | Visitors in Korea get the poop field, the pig pen and the golden river, and everyone else gets the golden river. You can also choose the region in the settings. |
| **People around you** | See others in the same space in real time: up to 50 in a space and 10 in a pig pen. |
| **Transform and play** | Turn into a poop, a pig or a golden fish, and roll, pet and fish. |
| **Hidden heroes** | Find a hero from your region in the bushes, then shake hands, carry them or take a selfie. Korea has King Sejong, Shin Saimdang and Admiral Yi Sun-sin. Elsewhere there are seven figures from US, Japanese and UK banknotes. |
| **ASMR** | The sound turns itself off after 15 or 30 minutes. |

## Details I cared about

- **A server that stores nothing** — There is no database. The server only passes along the pajama color, position and movement of people connected right now, and drops them on disconnect.
- **Light 3D** — Jointed 3D models are rendered ahead of time on the development PC. The app downloads only the images and composes them on Canvas 2D, so phones never run a 3D engine.
- **Playable by keyboard alone** — Transparent buttons sit over the objects drawn on the canvas, so Tab and the arrow keys can reach them. It passes automated WCAG 2.2 A and AA checks (axe-core). It has not been tested with a real screen reader yet.
- **Load tested** — On the development PC, 300 people joined and moved at once with no lost messages. The live address has been tested with up to 30.
- **Opens even when the server is full** — The page is static files on a CDN, so you can still play alone if the real-time server hits its limit.

## Architecture

```mermaid
flowchart LR
  U[Browser<br/>Canvas 2D · Service Worker] -->|page, art, sound| C[Cloudflare Pages CDN]
  U -->|country| W[Worker]
  U <-->|WebSocket<br/>position, action, pajama color| D[Durable Object<br/>one per space]
```

## Try it

- **Web:** https://hello-gilmong.pages.dev — No sign-up. Available in Korean and English.
- **Source code:** Contact me for review access.

## Sound credits

The waves in the video are [Waves of the Tyrrhenian sea, Baratti](https://archive.org/details/aporee_45886_52115) by cristiano.bocci, and the pigs are [Croft Pigs](https://archive.org/details/aporee_67198_77736) by Simon Opit. Both are in the public domain.

## Contact

Yeji Yeo · yejiyeo@gmail.com
