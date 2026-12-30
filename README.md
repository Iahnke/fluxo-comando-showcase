# Maestro

**Voice assistant for Windows: press a button, speak, and it plans and runs the actions — always asking before it acts.**

_Assistente de voz para o Windows: aperta um botão, fala, e ele planeja e executa as ações, sempre perguntando antes._

![Maestro](prints/fluxo-comando-desktop.png)

> Formerly "Fluxo Comando". Screenshot is an illustrative scene of a multi-step request.

## What it does

- One button (mouse/keyboard) opens a "dynamic island" with the plan
- Opens apps, sites and multi-app routines ("work mode", "game mode")
- Reads the calendar and joins the next Google Meet ("open the daily")
- Music, volume, WhatsApp messages, reminders, weather — with confirmation
- Local LLM decides (Ollama/Qwen), cloud only transcribes; frees the GPU when a game starts
- Every action shown before it runs: spoken + clickable card

**Stack:** Tauri 2 · Rust · vanilla JS · Ollama (Qwen) · Gemini (speech-to-text)

## Try it

- Interactive demo (static, saves nothing): open `demo.html`

## About the code

The source code is private. This repository is a showcase: screenshots and a summary of what the product does.
Happy to do a live walkthrough or build something similar for your business.

**Ricardo Iahnke** · AI automation, voice agents, APIs · https://github.com/Iahnke
