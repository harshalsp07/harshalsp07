<div align="center">

<img src="assets/hero.svg" alt="Animated terminal: whoami → harshal — breaks things, then fixes them in public" width="100%"/>

<br/>

**`B.Tech CSE @ IIT Bhilai '28`** · **`8.89 CGPA`** · **`Chhattisgarh, India`** · **`Arch + Hyprland`**

[**harshal.pro**](https://harshal.pro) · [**LinkedIn**](https://linkedin.com/in/harshalsp) · [**X**](https://x.com/HarshalSanjayP7) · [**Medium**](https://medium.com/@harshalsanjaypatel1) · [**Mail**](mailto:harshalsanjaypatel1@gmail.com)

</div>

<br/>

> *"Observe the system → Isolate the constraint → Prototype the riskiest part → Make the result legible."*
> — my whole method, stolen from [my own site](https://harshal.pro)

---

## 🕹️ Pick a door

This README is a choose-your-own-adventure. **Click things.** They open.

<details>
<summary><b>🚪 Door 1 — "I'm hiring"</b></summary>

<br/>

Short version: I turn nasty technical constraints into things people can actually touch.

| I built… | …because | Under the hood |
|---|---|---|
| [**XDrive**](https://xdrive.harshal.pro) | Could a public image platform become *private file storage* without the host seeing a byte? | AES-GCM-256 in the browser → payload hidden **inside image pixels** → WebGL UI |
| [**Draw & Huddly**](https://draw.harshal.pro) | Remote presence dies the second you need a meeting link | Proximity multiplayer canvas — audio/video fade in as avatars get close. Phaser · LiveKit · WebRTC |
| [**VoiceForce**](https://voiceforce.harshal.pro) | Machine dubbing flattens emotion into one robot voice | Diarization + prosody transfer + music-aware processing, 9+ languages |
| [**RupeeWise**](https://rupeewise.harshal.pro) | Indian finance data is scattered across statement formats | Statement parsing → tax comparator → Gemini advisor |
| [**WalletGraph**](https://walletgraph.harshal.pro) | Block explorers show tables; money moves as graphs | D3 + Ethers.js transaction-trail graph with threat scoring |
| **FlowSense** | Detect landslides on a ₹-cheap Raspberry Pi in the field | Lucas-Kanade vs Farneback vs RAFT optical flow, Socket.IO telemetry, IP68 enclosure |
| [**Harshal CLI**](https://harshalcli.harshal.pro) | Devs would rather type than click | A Hyprland-flavoured terminal in your browser (Rust → WASM) |
| **Oscanft** · **Brainclip** · [**AgentMesh**](https://github.com/harshalsp07/AgentMesh) | Multi-agent OSINT swarm · frictionless idea capture · agent coordination | Python / LLM agents · Next.js · JS |

📬 [harshalsanjaypatel1@gmail.com](mailto:harshalsanjaypatel1@gmail.com) — bring me the hard problem.

</details>

<details>
<summary><b>🚪 Door 2 — "I maintain an open-source project"</b></summary>

<br/>

Hi 👋 I read the contributing guide first, I write the test, and I keep the diff small.
Here's where I've been poking around — [**scroll to the solar system**](#-the-open-source-solar-system) for the picture, or the ledger below for the numbers.

```
 REPO              MERGED vs SENT                 
 ─────────────────────────────────────────────────
 headlamp          ███████░░░░░░  7 / 13   (k8s web UI)
 ccextractor       ████░░░░░░░░   4 / 12   (captions, C + Rust)
 pipecd            █░░░░░░░░░     1 / 10   (GitOps CD, Go)
 ardupilot         █░░░░░         1 / 6    (drone firmware, C++)
 zulip             ░░░░           0 / 4    (team chat, Python)
 musicblocks-v4    █              1 / 1    (kids learn music by code)
 kyverno · BRL-CAD · HAMi · is-a-dev       (drive-bys, 1–2 each)
 ─────────────────────────────────────────────────
 TOTAL             67 PRs sent · 22 merged · 33 still open
```

Things I've actually fixed, in plain English:

- 🐛 a **concurrent-WebSocket-write panic** in Headlamp's backend multiplexer
- 📝 **SCC / SAMI / CEA-708 caption** edge cases in CCExtractor (frame rates, malformed hex, CDP bounds)
- ✈️ **arming guard** when ArduPilot's scripting engine errors
- ☸️ **drift detection** in PipeCD when annotations get deleted
- 🎼 an **octave-boundary** pitch bug in Music Blocks v4

[→ Every PR, live](https://github.com/pulls?q=is%3Apr+author%3Aharshalsp07)

</details>

<details>
<summary><b>🚪 Door 3 — "I'm just here to mess around"</b></summary>

<br/>

### 🎲 Two truths and a lie

Guess which one is fake, then open the spoiler.

1. I built a way to hide encrypted files **inside the pixels of a photo**.
2. My AI dubbing pipeline keeps each speaker's **emotion** while switching language.
3. The terminal on my website is written in **Perl**.

<details>
<summary>🔍 Reveal the lie</summary>

**#3.** It's **Rust → WebAssembly** with TypeScript and Xterm.js. Perl never touched it. 😌
Go try the real thing: [harshalcli.harshal.pro](https://harshalcli.harshal.pro)

</details>

### 🧪 Copy-paste into your terminal

```bash
# read my whole site, as plain text, like a gentleman
curl -sL https://harshal.pro | sed 's/<[^>]*>//g' | grep -i "constraint" | head

# count my pull requests (this is where the 67 comes from)
curl -s "https://api.github.com/search/issues?q=author:harshalsp07+type:pr" | grep total_count
```

### 🗺️ Teleport

Everything lives under one roof — pick a portal:

| | | | |
|:-:|:-:|:-:|:-:|
| [✍️ **blogs**](https://blogs.harshal.pro) | [🎨 **draw**](https://draw.harshal.pro) | [⌨️ **harshalcli**](https://harshalcli.harshal.pro) | [📜 **logs**](https://logs.harshal.pro) |
| [💸 **rupeewise**](https://rupeewise.harshal.pro) | [🎙️ **voiceforce**](https://voiceforce.harshal.pro) | [🕸️ **walletgraph**](https://walletgraph.harshal.pro) | [🔐 **xdrive**](https://xdrive.harshal.pro) |

</details>

---

## 🪐 The open-source solar system

<div align="center">

<img src="assets/orbit.svg" alt="Animated solar system: repos orbiting harshalsp07, sized by pull requests sent" width="100%"/>

<sub>Each planet is a project I've sent patches to. Bigger planet = more PRs. It keeps moving, like my backlog.</sub>

</div>

---

## 🧰 Loadout

```text
 LANGUAGES    Python · TypeScript · JavaScript · C / C++ · Go · Rust · Verilog
 AI / ML      PyTorch · OpenCV · LangChain · LangGraph · vLLM · llama.cpp · Gemini API
 REAL-TIME    WebRTC · LiveKit · WebSockets · Socket.IO · Kafka
 WEB / 3D     Next.js · React · Three.js · WebGL · Phaser · Tailwind · Framer Motion
 EDGE         Raspberry Pi · Radxa Rock 5B+ · optical flow in the rain
 DAILY        Arch Linux · Hyprland · Docker · Git · FFmpeg
```

## 🏫 Side quests (a.k.a. coursework)

Semester labs live in [`sem5-labs`](https://github.com/harshalsp07/sem5-labs) — AI, Compiler Design, DBMS, NLP, OS.
Also: [`compiler`](https://github.com/harshalsp07/compiler) — *"some new useless meh compiler"* written in Assembly. Useless, yes. Educational, very.

---

<div align="center">

<sub>Hand-built with SVG and stubbornness. No visitor counters were harmed.</sub>

<!-- You found the easter egg. Say hi: harshalsanjaypatel1@gmail.com — mention "orbit" and I'll know you read the source. -->

</div>
