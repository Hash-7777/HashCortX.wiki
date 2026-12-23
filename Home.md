# HashCortx

**HashCortx is a free, open-source, local-first AI desktop app. It puts chat, a coding agent, agent teams, a 3D CAD forge and an ERP builder in one window, on your own keys and your own machine, with no backend, no telemetry and no account.**

- **Repository:** [Hash-7777/HashCortX](https://github.com/Hash-7777/HashCortX)
- **License:** MIT
- **Latest release:** [v5.0.0, put to work](https://github.com/Hash-7777/HashCortX/releases/tag/v5.0.0) (23 December 2026)
- **Runs on:** macOS 13.3 and newer, on Apple chips (built and used daily) and on Intel, and 64-bit Windows, older PCs too. Linux builds from source. For every change, automatic checks open the app and use every mode on macOS, Windows and Linux.
- **Download size:** 45 MB for a Mac with an Apple chip and 40 MB for a newer Windows PC, most of it the search model for the local knowledge base; 13 MB for an Intel Mac and 11 MB for an older PC, without it.
- **Built with:** Tauri v2, Rust and plain JavaScript, with no bundler and no minified app code.
- **Author:** Seif Hashish

This wiki describes the current source on `main`. Anything newer than v5.0.0 is listed under Unreleased in the [changelog](https://github.com/Hash-7777/HashCortX/blob/main/CHANGELOG.md) and arrives with the next release.

---

## New in 5.0

- **A shop's till.** Say "sold two shirts to Mona, card" and it is in the books, with receipts, stock, expenses and profit.
- **HashCoder is now HashGentic**, and it changes Word and Excel files, works in your own Chrome, makes short films, follows skills, plans without changing anything and uses your TV.
- **A sandbox on Windows and Linux** around the agent's commands, as on macOS. [What it does](#privacy-and-security-stated-plainly)
- **Downloads for Intel Macs and for older PCs.**

Every change is on the [release page](https://github.com/Hash-7777/HashCortX/releases/tag/v5.0.0).

---

## Seven workspaces

| Workspace | What it does |
|---|---|
| **Chats** | Every provider in one conversation, with projects, attachments, memory, a local knowledge base, a queue for messages sent while a model works, and versions of every edited message and regenerated answer |
| **HashGentic** | A coding agent on your real project: file tree, diffs you keep or undo, a terminal, and a harness that checks its work |
| **Agent Swarm** | Teams of agents on any mix of models, built on a canvas, started from a template or designed from your task |
| **3D Forge** | Describe a part and get a dimensioned solid, in colour, exported as STL, OBJ, 3MF or STEP in millimetres |
| **ERP** | Describe your business and its agent builds a working app with records, stages and books, exported as one HTML file. A shop gets a till, receipts, stock and profit reports, and an agent you tell what was sold |
| **Finance** | Statements, CSV, PDF and XLSX read into figures, every total and chart worked out by the app |
| **Sandbox** | Agents that inspect untrusted code for malware, prompt injection and suspicious logic |

Beside them in the chat toolbar: **Agents**, nine built-in specialists and a builder for your own; **Split**, one prompt answered by two models side by side; and **Connections**, business systems connected over MCP (Odoo, GitHub, Stripe and Supabase are ready-made), whose keys never reach a page or a model and whose every change asks you first.

The nine built-in agents: HashCortx, HashCortx Lite, Researcher, Deep Research, Coder, URL Reader, Published Papers Researcher, Medical Lexi-Check and ATS CV Auditor.

---

## Every model, side by side

Twenty-two cloud providers, with your own keys: Anthropic, OpenAI, Google Gemini, xAI (Grok), DeepSeek, Mistral AI, Moonshot (Kimi), Alibaba Qwen, Z.ai (GLM), Groq, Cerebras, SambaNova, NVIDIA, OpenRouter, Together AI, Fireworks AI, Hugging Face, DeepInfra, Novita, Venice, Cloudflare and AI/ML API.

On your own machine: **Ollama**, and any other local model app or server that answers in the common chat format, found on its usual port or one you name. With a local model the whole app works with the network off, except the Python sandbox's first start.

A local model is kept on your graphics chip where it fits: the app sizes each request's window to what keeps it there, measured after every answer, and keeps the model loaded between the steps of a HashGentic run. Smaller models read one line per tool, and a model without tool calling of its own answers in one shape that Ollama holds it to. **Settings → Local model** gives the two Ollama settings that let more of a model fit, for a Mac and for Windows.

---

## HashGentic and its harness

HashGentic is the coding agent, called HashCoder up to version 4.5. It works on your real files. Every edit is a diff with **Keep** and **Undo**, tests run in the built-in terminal, and screenshots, PDFs and files attach by paste or drop. What the model is shown, what it may do without asking and what it has to prove before a run may end are decided by the app, not by the model.

- **It proves its work.** It runs your tests after a change, reads a website the way a browser does, and sends itself back for what it left unfinished.
- **It fits the model.** Under 5B parameters, light mode, where the model writes whole files and the app does the tool work; 5B to 15B, focused tools with the steps written out; 15B and up and cloud models, the full harness with a map of your code and a reviewer for larger changes.
- **It keeps what you did not ask to change**, and it does only what the request asks.
- **It asks as much as you choose.** Plan only reads your project and answers with a plan, changing nothing; Manual asks before every change; Accept edits writes project files freely; Auto adds a fixed list of read, search and check commands.
- **It runs its commands in a sandbox** on macOS, Linux and Windows.
- **It changes Word and Excel files** and leaves the charts, pictures, comments and styles in them as they are.
- **It follows skills.** A skill is a page that says how one kind of work is done. Eleven come with the app, you can write your own in **Settings → Skills**, and every mode uses them.
- **It works in your own Chrome**, through the HashCortX extension, on the sites you list, and asks before each time it types or presses.
- **It makes short films and uses your TV.** Both are new: they are tested with scripted models and stand-in TVs, not yet proven on real ones.

---

## Your documents: a local knowledge base (RAG)

HashCortx answers from your own files without sending them anywhere to be indexed.

- With the knowledge base switched on (in Agents), a PDF or text file attached in chat is split into overlapping passages and stored on your computer.
- Every passage is indexed by its keywords and as a meaning vector from `bge-small-en-v1.5`, a search model built into the app and run in its Rust core. Nothing is downloaded and nothing is uploaded to index or search.
- A question is ranked against both and the two rankings are fused, so a search finds passages that mean the same thing as well as exact names and codes.
- Chat's agents look things up with a `search_knowledge` tool, and so does HashGentic on larger local and cloud models. In chat, `/inject` adds the best passages to a message sent to a local model.
- The downloads for Intel Macs and for older PCs leave the search model out and search by keyword only.

---

## Privacy and security, stated plainly

- **Nothing phones home.** No analytics, no crash reports, no update checks, and no HashCortx server: requests go from your computer to the service you chose.
- **You approve what matters.** Commands, deletions, web pages and anything outside your project wait for your yes, and every decision is written to `~/.hashcortx/audit.log` (Settings has a button to view it).
- **A blocklist compiled into Rust** refuses keys, credentials and system folders, as files or inside commands.
- **The agent's commands run in a sandbox**, kept out of your keys, browser data, start-up files and the app's own data:
  - **Windows**, new in 5.0: built into the app, nothing to install. It stops ordinary commands and scripts. It is weaker than the other two, because a program made to get out of it could, so commands still ask as before.
  - **Linux**, new in 5.0: through bubblewrap, once that is installed. A command can also run with no network.
  - **macOS**: through the system's own sandbox. A command can also run with no network.
- **A task on a local model stays local**, and cloud requests are capped at 30 a minute and 6 at once.
- **What it is not:** your API keys are stored unencrypted in the app's own folder, protected by your user account, not by the macOS Keychain; and the build is not code-signed.

The full account, including every address the app connects to, is in [SECURITY.md](https://github.com/Hash-7777/HashCortX/blob/main/docs/SECURITY.md).

---

## Install

From the [latest release](https://github.com/Hash-7777/HashCortX/releases/latest):

| Your computer | Download |
|---|---|
| Mac with an Apple chip | `Mac-Apple-chip.dmg` |
| Mac with an Intel processor | `Mac-Intel.dmg` |
| Windows PC from about 2013 on | `Windows-setup.exe` |
| Older Windows PC, or not sure | `Windows-older-PCs-setup.exe` |

**On a Mac** (macOS 13.3 or newer), drag HashCortx to Applications. The build is not notarised by Apple, so run this once in Terminal, and again after each upgrade:

```bash
xattr -cr /Applications/HashCortx.app
```

**On Windows**, a blue box appears the first time because the setup file is not signed: choose **More info**, then **Run anyway**. To use Ollama, run `setx OLLAMA_ORIGINS "http://tauri.localhost"` and reopen Ollama.

**On Linux**, build from source, as the [README](https://github.com/Hash-7777/HashCortX#install) describes.

Then open **Settings → API keys**, add a key and press **Test**, or run a model on your own machine with **Settings → Local model**.

---

## More

- [FAQ](FAQ)
- [How HashCortx compares](Comparison)
- [README](https://github.com/Hash-7777/HashCortX#readme) · [Architecture](https://github.com/Hash-7777/HashCortX/blob/main/docs/ARCHITECTURE.md) · [Security](https://github.com/Hash-7777/HashCortX/blob/main/docs/SECURITY.md) · [Changelog](https://github.com/Hash-7777/HashCortX/blob/main/CHANGELOG.md) · [Contributing](https://github.com/Hash-7777/HashCortX/blob/main/CONTRIBUTING.md)
- [Releases](https://github.com/Hash-7777/HashCortX/releases) · [Discussions](https://github.com/Hash-7777/HashCortX/discussions) · [Issues](https://github.com/Hash-7777/HashCortX/issues)
