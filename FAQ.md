# HashCortx FAQ

Questions about HashCortx, a free, open-source, local-first AI desktop app under the MIT license. Answers describe the current source on `main`; the latest release is [v5.0.0](https://github.com/Hash-7777/HashCortX/releases/tag/v5.0.0).

---

## About HashCortx

### What is HashCortx?
A desktop app that puts chat, a coding agent (HashGentic), agent teams (Agent Swarm), a 3D CAD forge, an ERP builder, a finance reader and a code sandbox in one window, working with 22 cloud providers on your own keys or with models on your own machine. It is built with Tauri v2, Rust and plain JavaScript.

### Who made HashCortx?
Seif Hashish, an independent developer and pharmacist. He is the author and maintainer.

### Is HashCortx affiliated with Anthropic, OpenAI, Google or any other provider?
No. It works with keys from many AI providers and is not affiliated with, sponsored by or endorsed by any of them.

### When was HashCortx released?
The first release, v2.0.0, came out in May 2026. The latest, v5.0.0, came out on 23 December 2026. Every release is on the [releases page](https://github.com/Hash-7777/HashCortX/releases).

---

## Pricing and licensing

### Is HashCortx free?
Yes. There is no paid tier, no subscription and no usage cap.

### Do I pay AI providers separately?
Yes, if you use cloud models: you bring your own keys and pay each provider directly. With a local model you pay nothing.

### What license is it under?
MIT. You may use, modify and redistribute it, including commercially and in forks, as long as the copyright notice is kept.

---

## Privacy and security

### Does HashCortx send my code or data to a server?
There is no HashCortx server. Your code and files leave your machine only inside a request to the model you chose: with Ollama or another local model app, that stays on your machine or your network.

### Does it have telemetry?
No analytics, no crash reports and no update checks. Every connection is for work you asked for, and [SECURITY.md](https://github.com/Hash-7777/HashCortX/blob/main/docs/SECURITY.md) lists each address.

### Where are my API keys stored?
In the app's own folder on your computer, protected by your user account. They are **not** encrypted and **not** in the macOS Keychain. [Why](https://github.com/Hash-7777/HashCortX/blob/main/docs/SECURITY.md#where-api-keys-live).

### Does it work offline?
Yes, with Ollama or another local model app: chat, HashGentic, the knowledge base, 3D Forge and spreadsheet import all work with the network off. Web search, cloud models and the Python sandbox's first start need the internet.

### What does HashGentic ask before doing?
That depends on the permission mode you pick. **Plan only** changes nothing and answers with a plan. **Manual**, where it starts, asks before every change. **Accept edits** writes files in your project freely. **Auto** also runs a fixed list of read, search and check commands without asking. Reading a web page, and anything outside your project, asks either way.

### Is there a record of what was approved?
Yes. Every decision is written to `~/.hashcortx/audit.log`, and Settings has a button to view it.

### What stops an agent touching my keys or system files?
A blocklist compiled into the Rust side refuses credential folders and system directories, whether a path is named directly or inside a command. The agent's commands also run in a sandbox, kept out of your keys, browser data, start-up files and the app's own data. The folder you opened is a boundary in Rust too: a path outside it needs your approval.

### Is there a sandbox on Windows?
Yes, since version 5.0. It is built into the app, with nothing to install, and keeps the agent's commands out of your keys, credentials, browser data and the app's own data. A command cannot add a program that starts by itself, and what it leaves running ends with it. It is weaker than the sandboxes on macOS and Linux: a program made to get out of it could, and its network stays open. So commands still ask as before, and the question says so.

### And on Linux and macOS?
On Linux the agent's commands run inside bubblewrap once that is installed; without it, the question for a command says so. On macOS they run in the system's own sandbox. On both, a command can also be allowed with its network closed.

### Is it safe on a work machine?
Read [SECURITY.md](https://github.com/Hash-7777/HashCortX/blob/main/docs/SECURITY.md) first. The build is not code-signed, which may conflict with company policy, and keys are stored unencrypted.

---

## Install and system requirements

### Which systems are supported?
macOS 13.3 and newer, on Apple chips and on Intel, and 64-bit Windows. Linux builds from source. It is built and used daily on a Mac with an Apple chip, and for every change automatic checks open the app and use every mode on macOS, Windows and Linux.

### Which download do I take?
Four are on the [latest release](https://github.com/Hash-7777/HashCortX/releases/latest): `Mac-Apple-chip.dmg` for M1 and newer, `Mac-Intel.dmg` for a Mac with an Intel processor, `Windows-setup.exe` for a PC from about 2013 on, and `Windows-older-PCs-setup.exe` for an older PC or when you are not sure.

### How do I install it on a Mac?
Open the DMG and drag HashCortx to Applications. Then run this once in Terminal, and again after each upgrade, because the build is not notarised by Apple:
```
xattr -cr /Applications/HashCortx.app
```

### How do I install it on Windows?
Run the setup file. At the blue SmartScreen box, choose **More info**, then **Run anyway**. The one for newer PCs looks at the processor first and names the other one if the PC is too old for it.

### Why does macOS warn about the app?
The build is not signed or notarised by Apple. That is stated in every release.

### How big is it?
45 MB for a Mac with an Apple chip and 40 MB for a newer Windows PC. Most of that is the search model for the knowledge base, which ships inside the app. Without it, 13 MB for an Intel Mac and 11 MB for an older PC.

### Does it run on an older PC?
Yes. `Windows-older-PCs-setup.exe` is made for any 64-bit PC: it leaves out the search model, so your documents are searched by words and not by meaning. It was tried on an emulated second-generation Intel Core. A build you make yourself includes the model by default, and that needs a processor with AVX2 (Intel Haswell, AMD Excavator or newer); on an older one, build without it, as the [README](https://github.com/Hash-7777/HashCortX#install) shows.

---

## Features

### What are the workspaces?
Seven: Chats, HashGentic, Agent Swarm, 3D Forge, ERP, Finance and Sandbox. Agents, Split and Connections sit in the chat toolbar.

### Which agents come built in?
Nine: HashCortx, HashCortx Lite, Researcher, Deep Research, Coder, URL Reader, Published Papers Researcher, Medical Lexi-Check and ATS CV Auditor. You can build your own in Agents.

### Can it edit files and run commands?
Yes, in HashGentic, on the project folder you open. Every edit is a diff you keep or undo, commands run in a sandbox, and both follow your permission mode. It also changes Word and Excel files, and Undo puts them back exactly.

### How does HashGentic check its work?
It runs your tests after a change, reads a website the way a browser does before calling it done, and sends itself back for what it missed. It is fitted to the model: light mode under 5B parameters, focused tools from 5B to 15B, and the full harness for larger and cloud models.

### What is the knowledge base?
Retrieval on your own computer. Files you attach in chat, with the knowledge base switched on in Agents, are split into passages and indexed by keyword and by meaning, using a search model built into the app. Chat's agents and HashGentic (on larger models) look things up in it, and `/inject` in chat adds the best passages to a message sent to a local model.

### What does Agent Swarm do?
Runs a team of agents on any mix of models. Build it on a canvas, start from a template, or describe the task and have one designed. Watch every agent in the live trace, open each agent's part and the files it made, and run again the agents that did not finish.

### What does 3D Forge do?
Turns a description into real parts with real dimensions, which you can edit, fuse into one solid and export as STL, OBJ, 3MF or STEP in millimetres.

### What does ERP do?
You describe your business; its agent builds a working app with records, stages and books, exported as one HTML file. You can ask it to change the app, record what happened, or answer from your records. A shop also gets a till with receipts, stock that follows each sale, expenses, a day close and profit reports.

### What does Finance do?
Reads statements, CSV, PDF and XLSX files into figures. Every total and chart is worked out by the app, not by the model.

### What does Sandbox do?
Agents inspect untrusted code for malware, prompt injection and suspicious logic.

### What are skills?
Pages that say how one kind of work is done, so a model does it your way. Eleven come with the app, you can write your own in **Settings → Skills**, and every mode uses them.

### Can it use my browser?
Yes, with the HashCortX extension in your own Chrome. HashGentic reads the sites you list, and asks before each time it types or presses. A sign-in stays yours to do.

### What happened to HashCoder?
It is now called HashGentic. Your conversations, settings and lessons are kept. HashGentic for the terminal is a separate program.

### Can it run Python?
Yes, in a sandbox in the app, with no Python installed. Its first start downloads the runtime.

---

## AI providers and local models

### Which cloud providers are supported?
Twenty-two: Anthropic, OpenAI, Google Gemini, xAI (Grok), DeepSeek, Mistral AI, Moonshot (Kimi), Alibaba Qwen, Z.ai (GLM), Groq, Cerebras, SambaNova, NVIDIA, OpenRouter, Together AI, Fireworks AI, Hugging Face, DeepInfra, Novita, Venice, Cloudflare and AI/ML API.

### Which local models work?
Any model Ollama runs, and models served by another local model app or server that answers in the common chat format, found on its usual port or one you name.

### Do I need an API key?
Only for cloud providers. Add one in **Settings → API keys** and press **Test**. A local model needs none.

### Can I use several providers at once?
Yes. Split answers one prompt with two models side by side, Agent Swarm teams can mix models, and when a model is busy or out of quota the app can move to another one on the same side, local or cloud.

### How do I make a local model faster?
Use a model that fits in your computer's memory: one that does not leaves part of itself in main memory, where every word is slower. HashCortx already sizes each request so the model stays on the graphics chip where it can, and keeps it loaded between the steps of a run. **Settings → Local model** gives the two Ollama settings, flash attention and a smaller form for the conversation's memory, that let more of a model fit, for a Mac and for Windows, ready to copy.

### Are local models as good as cloud models?
For hard coding work the large cloud models are usually stronger. HashGentic adjusts what it asks of a smaller local model, and a local model keeps everything on your machine.

---

## Troubleshooting

### The app will not open on my Mac
Run `xattr -cr /Applications/HashCortx.app` in Terminal, then open it. If macOS says it needs a newer version, the app needs macOS 13.3.

### My API key is not working
Press **Test** beside it in **Settings → API keys**. It says when the key is wrong, and when the key is right and the account has no credit.

### My Ollama models do not show up
Make sure Ollama is running (`ollama list` in a terminal), then refresh the model list. On Windows, run `setx OLLAMA_ORIGINS "http://tauri.localhost"` and reopen Ollama, so it accepts the app.

### An app I built myself closes as soon as it starts
The processor probably lacks AVX2, which the built-in search model needs. Build without it, as the [README](https://github.com/Hash-7777/HashCortX#install) shows, or use the installer from the releases page on Windows.

---

## Roadmap

### Will the macOS build be signed?
Code signing is planned. Until then, every release says how to open the app.

### Where can I follow what is coming?
The Unreleased section of the [changelog](https://github.com/Hash-7777/HashCortX/blob/main/CHANGELOG.md), [Discussions](https://github.com/Hash-7777/HashCortX/discussions) and [Releases](https://github.com/Hash-7777/HashCortX/releases).

---

## Contributing and contact

### Can I contribute?
Yes. [CONTRIBUTING.md](https://github.com/Hash-7777/HashCortX/blob/main/CONTRIBUTING.md) covers setup and the project's rules: no telemetry, no bundler, no framework switch, and pull requests that show they were reviewed and tested.

### Where do I report a bug or ask a question?
Bugs: [open an issue](https://github.com/Hash-7777/HashCortX/issues/new/choose). Questions and ideas: [Discussions](https://github.com/Hash-7777/HashCortX/discussions).

### Where do I report a security problem?
For anything that could put users at risk, open an issue saying only that you have a security finding and asking for a private channel, with no details. The rest is in [SECURITY.md](https://github.com/Hash-7777/HashCortX/blob/main/docs/SECURITY.md#reporting-a-vulnerability).

---

See also: [Home](Home) · [How HashCortx compares](Comparison) · [GitHub repository](https://github.com/Hash-7777/HashCortX)
