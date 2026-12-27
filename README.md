# 🌐 WebAgent

**Autonomous coding agent running sandboxed in the browser.**

[![Live Demo](https://img.shields.io/badge/Launch-WebAgent%20App-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://isangtao.github.io/WebAgent/WebAgent.html)
[![Tools](https://img.shields.io/badge/Utilities-AgentCraft%20%26%20Tools-8A2BE2?style=for-the-badge&logo=w3c&logoColor=white)](#-utilities--tools)

---

## 📌 Overview

Built by Pi Coding Agent with Qwen4-35B-A3B, **WebAgent** is a single-file, zero-install autonomous coding agent with a browser-based interface that runs sandboxed—even on air-gapped PCs. Point it to any local AI server for a completely private, cloud-independent, sovereign agentic workflow.

### Features
* **Workspace:**
  * chat, file, editor, and HTML preview panes
  * responsive to horizontal, vertical and mobile screens.
* **Agent Tools:**
  * read, write, edit, move, delete, and list files
  * web search
  * image intake
* **Session Control:** Save/restore full sessions.

### Sandbox & Limitations
* **Isolated Virtual File System (VFS):** No direct access to your host machine; text files are imported via copy-paste, and images can be passed in using the image intake tool.
* **Only External Touchpoints:** User-triggered session save/restore, web search queries, and external HTML links (libraries, APIs, public-domain assets).
* **Locked Extensibility:** You will need to modify the single HTML file directly to add or change tools.

---

## 🚀 Quick Navigation

| Component | Description | Direct Access |
| :--- | :--- | :--- |
| **WebAgent Interface** | Core web application | [**Launch WebAgent**](https://isangtao.github.io/WebAgent/WebAgent.html) |
| **LocalVault** | WebAgent + Qwen3.5-9B bundle (Win/Mac/Linux) | [**8GB**](https://drive.google.com/file/d/18xFlBPZmZJUkbD3aCvq4rEl5aKTbS6CK/view?usp=sharing) |

---

## 🖥️ LocalVault

### Requirements & Performance
* **VRAM:** 12GB for LocalVault9B (RTX GPUs recommended).

### Setup
Run the executable from your terminal/command prompt, then open `http://localhost:1234` in Chrome:

```sh
# Linux / Mac (skip chmod on Windows)
chmod +x LocalVault4B.exe
./LocalVault4B.exe
```

---

## 📄 License

Distributed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) for more information.

Copyright 2026 IsangTao. AI-Assisted Development (Human designs architecture, edits code, debugs, combines components)

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.
