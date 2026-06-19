# Antigravity Skills & Graphify/Obsidian Memory Engine

This repository contains custom Agentic Skills for **Antigravity** (and other compatible AI assistants) alongside the **Graphify/Obsidian Memory Engine** to turn folders of files and codebases into structured knowledge graphs.

## 📂 Repository Structure

- `skills/`: Custom modular skills loaded by the agent:
  - **Apple Design System** (`apple-design-system.md`): Core design tokens for Apple-inspired user interfaces.
  - **Apple HIG Designer** (`apple-hig-designer/`): Strictly follow Apple's Human Interface Guidelines.
  - **Liquid Glass Design** (`liquid-glass-design/`): Translucency and spatial blur mechanics.
  - **Design Markdown** (`design-md/`): Masterclass guidelines for atmospheric web design.
  - **Stitch Loop** (`stitch-loop/`): Component and state architecture instructions.
  - **Strategic Narrative** (`strategic-narrative/`): Value framing through conflict, choice, and consequence.
  - **Graphify** (`graphify/`): Command definitions for constructing knowledge graphs from codebases, documents, media, etc.
- `memory-engine/`: Automated daemon sync files to export workspace graphs into your Obsidian vault:
  - `graphify_force_build.py`: Headless AST extraction pipeline (no LLM required) covering 20 tree-sitter languages.
  - `graphify_obsidian_sync.py`: Sync script linking project graph outputs into the master Obsidian vault.
  - `com.whinz.graphify-obsidian-sync.plist`: Launchd agent configuration file for macOS to run synchronization automatically.

## 🚀 Setup & Sync Installation

### 1. Enable Global Agent Skills

Symlink these skills to your global agent directory (for Gemini CLI or Antigravity):

```bash
mkdir -p ~/.gemini/skills
ln -s "$(pwd)/skills/"* ~/.gemini/skills/
```

### 2. Set Up the Obsidian Sync Daemon

1. Copy the plist configuration to the user Library LaunchAgents folder:
   ```bash
   cp memory-engine/com.whinz.graphify-obsidian-sync.plist ~/Library/LaunchAgents/
   ```
2. Load the daemon:
   ```bash
   launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.whinz.graphify-obsidian-sync.plist
   ```
3. Check sync log status:
   ```bash
   tail -f ~/graphify_obsidian_sync.log
   ```

---
*Created automatically by Antigravity*
