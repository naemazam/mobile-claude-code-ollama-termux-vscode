# 📱 Mobile AI Development Environment For Free (VS Code + Claude Code + Ollama)

<p align="center">
  <img width="100%" alt="Mobile claude AI Development Environment Banner" src="./pic.png" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Terminal-Termux-000000?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="Termux" />
  <img src="https://img.shields.io/badge/OS-Ubuntu_(proot)-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/LLM-Ollama-FFFFFF?style=for-the-badge&logo=ollama&logoColor=black" alt="Ollama" />
  <img src="https://img.shields.io/badge/IDE-VS_Code_(code--server)-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" alt="VS Code" />
</p>

A complete, self-contained setup to turn your Android device into a portable, AI-powered development workstation—**with zero paid API keys**.  
This guide walks you through running a local LLM server with **Ollama** in Termux, configuring **Claude Code** inside an **Ubuntu** userland, and launching **VS Code (`code-server`)** directly in your mobile browser.

---

## 📑 Table of Contents

- [🚀 Overview](#-overview)
- [⚙️ Requirements](#️-requirements)
- [🏗️ Architecture Overview](#️-architecture-overview)
- [🛠️ Installation Guide](#️-installation-guide)
  - [🧠 Part 1 — Install Ollama (Termux)](#-part-1--install-ollama-termux)
  - [🐧 Part 2 — Ubuntu Setup (`proot-distro`)](#-part-2--ubuntu-setup-proot-distro)
  - [🤖 Part 3 — Install Claude Code (Inside Ubuntu)](#-part-3--install-claude-code-inside-ubuntu)
  - [💻 Part 4 — Install VS Code (`code-server`)](#-part-4--install-vs-code-code-server)
- [🔗 System Workflow](#-system-workflow)
- [⚡ Daily Usage Workflow](#-daily-usage-workflow)
- [⚠️ Important Notes](#️-important-notes)
- [🩹 Troubleshooting](#-troubleshooting)
- [📦 Quick Command Cheat Sheet](#-quick-command-cheat-sheet)
- [🎯 Final Result](#-final-result)

---

## 🚀 Overview

By completing this guide, you will configure five core components working together on your Android phone:

| Component | Environment | Role |
| :--- | :--- | :--- |
| **Termux** | Android Host | Linux terminal environment & package manager |
| **Ollama** | Termux | Local LLM inference server (`:11434`) |
| **Ubuntu (`proot`)** | Termux Guest | Full Linux userland for development tools |
| **Claude Code** | Ubuntu | Agentic AI coding CLI connected to Ollama |
| **VS Code (`code-server`)** | Ubuntu | Full browser-based code editor (`:8080`) |

---

## ⚙️ Requirements

- **Device:** Android smartphone or tablet (**6GB–8GB+ RAM** recommended for local models; **4GB+ RAM** minimum)
- **Storage:** At least **8GB–10GB** of free space (Ubuntu rootfs + LLM weights)
- **Network:** Stable internet connection for initial package and model downloads
- **App:** **Termux** installed from [F-Droid](https://f-droid.org/en/packages/com.termux/) *(do not use the outdated Google Play Store version)*

---

## 🏗️ Architecture Overview

This architecture isolates heavy background services from your development userland for better stability and easier debugging:

```text
Android Device
├── Termux (Host Layer)
│   └── Ollama Server ──────────────────────▶ http://127.0.0.1:11434
│
└── Ubuntu (proot-distro Guest Layer)
    ├── Claude Code CLI ────────────────────▶ Connects to Ollama (:11434)
    └── VS Code (code-server) ──────────────▶ Accessible at http://127.0.0.1:8080
```

---

## 🛠️ Installation Guide

### 🧠 Part 1 — Install Ollama (Termux)

Ollama runs natively inside **Termux** to expose an Anthropic-compatible local API endpoint for Claude Code.

1. **Update packages and install required dependencies:**
   ```bash
   pkg update && pkg upgrade -y
   pkg install git nodejs-lts python ollama -y
   ```

2. **Start the Ollama server:**
   ```bash
   ollama serve
   ```
   > **Tip:** Open a **new Termux session** (swipe from the left edge → **New Session**) to run the next commands while `ollama serve` stays active in the background.

3. **Download a coding model:**
   ```bash
   ollama pull qwen2.5-coder:3b
   ```
   > **Model Selection Guide (Choose based on your phone's RAM & processor):**
   > - **4GB–6GB RAM:** `qwen2.5-coder:1.5b` or `llama3.2:1b`
   > - **8GB RAM:** `qwen2.5-coder:3b` or `llama3.2:3b`
   > - **12GB+ RAM:** `qwen2.5-coder:7b`
   > - **Cloud-offloaded / Hybrid tag (if supported):** `nemotron-3-super:cloud`
   >
   > ⚠️ *Initial model downloads can be several gigabytes. Ensure a stable Wi-Fi connection.*

---

### 🐧 Part 2 — Ubuntu Setup (`proot-distro`)

Running Claude Code and `code-server` inside an Ubuntu `proot` container prevents Node.js native module and path issues common on Android.

1. **Install `proot-distro`, set up Ubuntu, and log in:**
   ```bash
   pkg install proot-distro -y
   proot-distro install ubuntu
   proot-distro login ubuntu
   ```

2. **Update Ubuntu and install core build tools:**
   ```bash
   apt update && apt upgrade -y
   apt install -y curl wget git build-essential nodejs npm
   ```

---

### 🤖 Part 3 — Install Claude Code (Inside Ubuntu)

Configure Claude Code inside your Ubuntu session to route all requests to your local Ollama server instead of external paid APIs.

1. **Install Claude Code globally via `npm`:**
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. **Point Claude Code to Ollama in `~/.bashrc`:**
   ```bash
   cat << 'EOF' >> ~/.bashrc

   # Claude Code + Local Ollama Configuration
   export ANTHROPIC_BASE_URL="http://127.0.0.1:11434"
   export ANTHROPIC_AUTH_TOKEN="ollama"
   export ANTHROPIC_API_KEY="ollama"
   EOF
   source ~/.bashrc
   ```

3. **Launch Claude Code with your pulled model:**
   ```bash
   claude --model qwen2.5-coder:3b
   ```
   *(Replace `qwen2.5-coder:3b` with whichever model you pulled in Part 1, such as `nemotron-3-super:cloud`.)*

---

### 💻 Part 4 — Install VS Code (`code-server`)

Run a full browser-based VS Code instance inside Ubuntu so you can edit code, manage files, and use an integrated terminal side by side.

1. **Install `code-server`:**
   ```bash
   curl -fsSL https://code-server.dev/install.sh | sh
   ```

2. **Start `code-server`:**
   ```bash
   # Run in foreground without password prompt
   code-server --auth none

   # Or run in the background
   nohup code-server --auth none > ~/code-server.log 2>&1 &
   ```

3. **Open VS Code in your Android browser (Chrome / Brave / Firefox):**
   ```text
   http://127.0.0.1:8080
   ```

---

## 🔗 System Workflow

- **Termux** hosts the **Ollama** backend on port `11434`.
- **Ubuntu (`proot`)** provides a standard Linux filesystem and Node.js runtime.
- **Claude Code** reads your project directory and sends inference requests to `http://127.0.0.1:11434`.
- **VS Code (`code-server`)** serves a full desktop-class editor at `http://127.0.0.1:8080`.
- **100% local execution**—your source code stays directly on your device.

---

## ⚡ Daily Usage Workflow

Whenever you restart Termux and want to start coding:

1. **Session 1 (Termux) — Start Ollama:**
   ```bash
   ollama serve
   ```
2. **Session 2 (Termux) — Enter Ubuntu:**
   ```bash
   proot-distro login ubuntu
   ```
3. **Inside Ubuntu — Start VS Code in the background:**
   ```bash
   nohup code-server --auth none > ~/code-server.log 2>&1 &
   ```
4. **Inside Ubuntu — Navigate to your project and start Claude Code:**
   ```bash
   mkdir -p ~/projects/my-app && cd ~/projects/my-app
   claude --model qwen2.5-coder:3b
   ```
5. **Browser — Open VS Code:**
   Navigate to `http://127.0.0.1:8080` and open `~/projects/my-app`.

---

## ⚠️ Important Notes

- **Keep Termux alive:** Acquire a wake-lock in Termux (pull down the Android notification shade → tap **Acquire wakelock**) so Android does not kill Ollama or `code-server` in the background.
- **Start order matters:** Always make sure `ollama serve` is running before launching `claude`.
- **Storage management:** Check installed models anytime with `ollama list` and remove unused ones with `ollama rm <model-name>`.
- **Thermal & RAM limits:** Close heavy background apps before running 7B+ parameter models.

---

## 🩹 Troubleshooting

| Issue | Fix |
| :--- | :--- |
| **Claude Code cannot connect to Ollama** | Ensure `ollama serve` is active in another Termux session and verify it responds with `curl http://127.0.0.1:11434`. |
| **VS Code port `8080` is already in use** | Start `code-server` on an alternate port: `code-server --auth none --bind-addr 127.0.0.1:9090` and open `http://127.0.0.1:9090`. |
| **`claude: command not found`** | Reload your shell profile with `source ~/.bashrc` or check npm global bin path via `npm config get prefix`. |
| **Termux killed in background** | Disable battery optimization for Termux in Android Settings and enable **Acquire wakelock** in the Termux notification. |

---

## 📦 Quick Command Cheat Sheet

### 1. Termux (Host)
```bash
pkg update && pkg upgrade -y
pkg install git nodejs-lts python ollama proot-distro -y
ollama serve
# In a second Termux session:
ollama pull qwen2.5-coder:3b
proot-distro install ubuntu
proot-distro login ubuntu
```

### 2. Ubuntu (`proot`)
```bash
apt update && apt upgrade -y
apt install -y curl wget git build-essential nodejs npm

# Install & configure Claude Code
npm install -g @anthropic-ai/claude-code
echo -e '\nexport ANTHROPIC_BASE_URL="http://127.0.0.1:11434"\nexport ANTHROPIC_AUTH_TOKEN="ollama"\nexport ANTHROPIC_API_KEY="ollama"' >> ~/.bashrc
source ~/.bashrc

# Install VS Code (code-server)
curl -fsSL https://code-server.dev/install.sh | sh
```

### 3. Run Everything
```bash
nohup code-server --auth none > ~/code-server.log 2>&1 &
claude --model qwen2.5-coder:3b
```

---

## 🎯 Final Result

You now have a complete, pocket-sized AI engineering workstation:

- 🧠 **Local LLM Inference** powered by **Ollama**
- 🤖 **Agentic Terminal Coding** powered by **Claude Code**
- 💻 **Full Desktop IDE Experience** powered by **VS Code (`code-server`)**

Ready for **Python development**, **full-stack web apps**, **GenAI prototyping**, and **on-the-go coding**—all from your Android device.
