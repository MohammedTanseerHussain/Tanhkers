# Access & On-Demand Usage Guide

## 1. Requesting Access to Locked Content
The file names in this public repository match the exact layout of the private **`Tanhkers-vault`** repository, where the operational content is locked.

To gain access to the full agent definitions, skill runbooks, historical incident logs, and scripts:
1. Open an issue or contact the repository owner (**Mohammed Tanseer Hussain**).
2. State which Tanhker(s) or project domain you need access for.
3. Once granted collaborator access on `MohammedTanseerHussain/Tanhkers-vault`, pull or summon directly using authenticated `git` / GitHub CLI.

---

## 2. Launching Anywhere With `arise tanhkers` (Zero Local Clutter)
Once you have collaborator access to `Tanhkers-vault`:

- **Portable `arise tanhkers` UI Launcher (`scripts/arise.py`, `scripts/install_arise.ps1`, `scripts/install_arise.sh`):** Install once or export onto any Windows/macOS/Linux machine (`arise export <folder>`), then run **`arise tanhkers`** inside any project directory. It shallow-pulls the latest squad from GitHub into your OS temp cache, launches an Antigravity-style Web UI with Hero Tanhker + all specialists, preflights missing requirements for any inquiry, searches & previews clips/videos inline, prompts interactively for folder/edit/command permissions, and generates downloadable Markdown Employee Reports.
- **Zero-permanent-disk summon:** Clone `--depth 1` into a temporary `%TEMP%` folder, let **Hero Tanhker** route and execute the job with the assigned specialist, read the **Employee Report**, and remove the temporary folder afterwards.
- **Minimal persistent plugin mount:** Clone shallowly into `~/.gemini/config/plugins/tanhkers` (`< 250 KB`) for automatic Antigravity discovery across workspaces.
