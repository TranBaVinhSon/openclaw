# OpenClaw Project Overview

## What is OpenClaw?

OpenClaw is an open-source, self-hosted personal AI assistant that runs on your own devices. It is a **multi-channel AI gateway** — a local-first control plane that connects to the messaging platforms you already use and turns them into a unified interface to an AI assistant.

Rather than requiring users to switch to a new app, OpenClaw meets you where you already communicate: WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, Microsoft Teams, Matrix, Zalo, and WebChat.

## Architecture

```
Messaging Channels (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, etc.)
               │
               ▼
        ┌─────────────┐
        │   Gateway    │  ← WebSocket control plane (local-first)
        │  ws://127.0.0.1:18789
        └──────┬──────┘
               │
               ├─ Pi agent (RPC) — the AI runtime
               ├─ CLI (openclaw …)
               ├─ WebChat UI
               ├─ macOS menu bar app
               └─ iOS / Android companion nodes
```

The **Gateway** is the central control plane. It manages sessions, channels, tools, events, cron jobs, webhooks, and WebSocket connections. The Pi agent runtime handles AI model interactions via RPC with tool and block streaming. Companion apps on macOS, iOS, and Android connect as "nodes" that expose device-local capabilities (camera, screen recording, notifications, location).

## Key Features

### Multi-Channel Messaging

OpenClaw supports 15+ messaging channels:

- **WhatsApp** (via Baileys)
- **Telegram** (via grammY)
- **Slack** (via Bolt)
- **Discord** (via discord.js)
- **Google Chat** (via Chat API)
- **Signal** (via signal-cli)
- **iMessage** (via BlueBubbles, recommended; legacy imsg also supported)
- **Microsoft Teams** (extension)
- **Matrix** (extension)
- **Zalo** and **Zalo Personal** (extensions)
- **WebChat** (served from the Gateway)

Each channel supports group routing, mention gating, reply tags, and per-channel chunking.

### Voice

- **Voice Wake** — always-on wake word detection on macOS/iOS/Android
- **Talk Mode** — continuous speech conversation overlay
- **TTS** — text-to-speech output via ElevenLabs
- **Discord Voice Channels** — transcription and TTS in Discord voice

### Live Canvas & A2UI

An agent-driven visual workspace where the AI can push interactive UI components to a canvas rendered on macOS, iOS, or Android. A2UI (Agent-to-UI) allows the agent to create, update, and snapshot visual content.

### Browser Control

A dedicated managed Chrome/Chromium instance controlled via CDP (Chrome DevTools Protocol). The AI can navigate, take snapshots, perform actions, handle uploads, and manage browser profiles.

### Companion Apps

- **macOS** — menu bar app with Voice Wake/PTT, Talk Mode overlay, WebChat, debug tools, and remote gateway control
- **iOS** — Canvas, Voice Wake, Talk Mode, camera, screen recording, Bonjour pairing
- **Android** — Canvas, Talk Mode, camera, screen recording, optional SMS

### Automation

- **Cron jobs** — scheduled tasks with wakeup support
- **Webhooks** — inbound event triggers
- **Gmail Pub/Sub** — email-driven automation

### Multi-Model Support

OpenClaw works with multiple AI providers:

- **Anthropic** (Claude) — recommended for long-context strength and prompt-injection resistance
- **OpenAI** (ChatGPT/Codex)

Supports OAuth subscription auth (Claude Pro/Max, ChatGPT), API key auth, profile rotation, and automatic model failover.

### Plugins & Skills

- **Plugin API** — npm-distributed plugins for extensibility
- **Skills platform** — bundled, managed, and workspace skills with install gating
- **MCP support** — Model Context Protocol via `mcporter` bridge
- **ClawHub** — community skill marketplace (`clawhub.ai`)

### Security

- **DM pairing by default** — unknown senders receive a pairing code; must be approved before the bot processes messages
- **Explicit opt-in for public access** — requires setting `dmPolicy="open"` with allowlist
- **`openclaw doctor`** — audits security posture and surfaces risky configurations
- **Sandboxed tool execution** — hardened media paths, restricted file reads
- **Inbound DMs treated as untrusted input** — defense against prompt injection

## Tech Stack

- **TypeScript** (Node.js >=22) — chosen for hackability, fast iteration, and broad developer familiarity
- **pnpm** monorepo
- **Swift** for macOS and iOS companion apps
- **Kotlin** for Android companion app
- **Vitest** for testing (unit, e2e, gateway, extension, and live test configurations)
- **Docker** support for containerized deployments
- **Tailscale** integration for remote access without port forwarding

## Why OpenClaw Is Popular

1. **Meets users where they are** — instead of requiring a new app, OpenClaw works across 15+ messaging platforms people already use daily.

2. **Local-first and privacy-respecting** — the Gateway runs on your own hardware. Conversations and data stay local with no cloud relay required.

3. **Remarkable breadth** — voice, browser control, canvas, native companion apps, cron jobs, webhooks, and Gmail integration in a single cohesive project.

4. **It actually does things** — beyond chat, OpenClaw can run commands, control browsers, take camera snapshots, record screens, manage scheduled tasks, and send messages across platforms.

5. **Active development** — daily releases, frequent commits addressing real user needs (Discord voice, security hardening, iOS capabilities, performance improvements).

6. **Low barrier to entry** — `npm install -g openclaw@latest && openclaw onboard` with an interactive wizard. TypeScript means most web developers can read and contribute.

7. **Open and extensible** — MIT licensed, plugin ecosystem, MCP support, and clear contribution guidelines. Community-driven with a Discord server for support.

## Project History

OpenClaw started as a personal playground to learn AI and build a genuinely useful assistant that can run real tasks on a real computer. It evolved through several iterations:

**Warelay → Clawdbot → Moltbot → OpenClaw**

This organic evolution from a personal project into a comprehensive platform gives it an authentic, practitioner-built character focused on solving real problems rather than theoretical use cases.

## Getting Started

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

The onboarding wizard guides you through setting up the gateway, workspace, channels, and skills.

For more details:
- [Documentation](https://docs.openclaw.ai)
- [Getting Started Guide](https://docs.openclaw.ai/start/getting-started)
- [Discord Community](https://discord.gg/clawd)
