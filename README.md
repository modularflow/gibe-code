# gibe-code

Guide your vibe.

gibe-code reads a codebase and works out what it is *for*: who uses it, the goals they come to it with (use cases), and the story of each goal, step by step. It writes that as a SysML-style model you can open and browse in a desktop workbench.

It works intent-first: an LLM reads the evidence (entry points, docs, tests, call graph) and names the goals before any structure is decided, so a messy folder layout does not decide the answer.

This repository hosts the **releases** and this tester guide. It is an early prerelease: expect rough edges, and please send feedback.

## 1. Install

Download from the [releases page](https://github.com/modularflow/gibe-code/releases). Two programs ship together:

- `sysml-cli` reads a codebase and writes the model (terminal only).
- `sysml-app` is the workbench window that opens the model.

Linux or macOS:

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/modularflow/gibe-code/releases/download/v0.1.0-rc.2/sysml-cli-installer.sh | sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/modularflow/gibe-code/releases/download/v0.1.0-rc.2/sysml-app-installer.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/modularflow/gibe-code/releases/download/v0.1.0-rc.2/sysml-cli-installer.ps1 | iex"
powershell -ExecutionPolicy Bypass -c "irm https://github.com/modularflow/gibe-code/releases/download/v0.1.0-rc.2/sysml-app-installer.ps1 | iex"
```

For a newer release, replace `v0.1.0-rc.2` with the tag at the top of the releases page. The installers put both programs in `~/.cargo/bin` (Windows: `%USERPROFILE%\.cargo\bin`) and add it to your PATH. No Rust toolchain is needed. Open a new terminal and check:

```sh
sysml-cli info
```

You can also download the archive for your machine from the releases page and unpack it yourself.

**Supported:** Linux x86_64 (glibc 2.35+: Ubuntu 22.04+, Debian 12+, Fedora 36+), macOS on Apple Silicon and Intel, Windows x86_64.

### "Unidentified developer" warnings

The builds are not signed yet.

- **macOS**, for a browser-downloaded archive: System Settings, Privacy & Security, Open Anyway. Or run `xattr -d com.apple.quarantine <binary>`. The curl installer avoids this.
- **Windows SmartScreen**: More info, then Run anyway.
- Some antivirus tools flag unsigned binaries; that is usually a false positive. Only use files from this releases page.

### Linux: libraries for the workbench window

```sh
sudo apt install libsqlite3-0 libxkbcommon0 libxkbcommon-x11-0 libxcb1 libxcb-xkb1 \
  libwayland-client0 libfontconfig1 libfreetype6 libvulkan1 mesa-vulkan-drivers
```

With NVIDIA's proprietary driver, skip `mesa-vulkan-drivers`; the NVIDIA driver provides Vulkan.

## 2. Point it at an LLM

Use whatever you have: a local server or a cloud API.

```sh
sysml-cli llm init --preset <lmstudio|ollama|openai|openrouter|anthropic|gemini|xai> --model <model-id>
```

For a cloud preset, put your key in an environment variable. The key is read from that variable each time and is never saved to a file.

| Preset | Key variable |
| --- | --- |
| `openai` | `OPENAI_API_KEY` |
| `openrouter` | `OPENROUTER_API_KEY` |
| `anthropic` | `ANTHROPIC_API_KEY` |
| `gemini` | `GEMINI_API_KEY` |
| `xai` | `XAI_API_KEY` |

`lmstudio` (http://localhost:1234/v1) and `ollama` (http://localhost:11434/v1) need no key. For another OpenAI-compatible server, start from `--preset lmstudio` and change `base_url` in the config file that `sysml-cli llm show` names, or pass `--endpoint <url>` to `llm test` and `decompose run`.

Check it:

```sh
sysml-cli llm show
sysml-cli llm test
```

A strong model with a large context window works best. The prompts are long: tens of thousands of tokens for a mid-sized repository.

## 3. Run it on a project

Pick three folders:

- `<PROJECT>`: the code to read. **Nothing is written into it.**
- `<RUNDIR>`: a new folder for this run (evidence, LLM output, report).
- `<VIEWDIR>`: a new folder for the model you will open.

```sh
sysml-cli decompose run <PROJECT> --run <RUNDIR> --stages intent,stories
sysml-cli decompose report --run <RUNDIR>
sysml-cli decompose apply --run <RUNDIR> --into <VIEWDIR>
sysml-app <VIEWDIR>
```

- `decompose run` makes one LLM call to find the goals (use cases), then one call per use case to write its story. On a local model this takes 10 to 30+ minutes. Cloud APIs are faster but bill per token, so check pricing before a large repository.
- `decompose report` writes `<RUNDIR>/report.md`: the mission, actors, every use case with its story, and the requirements.
- `decompose apply` turns the run into a model in `<VIEWDIR>`.
- `sysml-app <VIEWDIR>` opens it. Click a use case to see its story. Double-click a story step to open its swimlanes and actions.

## 4. Send feedback

The most useful things to send:

1. `<RUNDIR>/report.md`.
2. For each use case: is it right, wrong, or should it merge with another? Which goals are **missing**?
3. Screenshots of anything in the workbench that looks wrong, misplaced or empty.
4. The preset and model you used, the size and kind of project, and roughly how long `decompose run` took.

Open an issue in this repository, or send it to whoever gave you the link.
