# VS CODE OPTIMIZATION MODULE

GOAL: Reduce latency and maximize responsiveness.

Analyze:

Installed extensions
Extension CPU usage
Extension activation time

Run:

code --status

Identify slow extensions.

Optimize VS Code settings.json:

Recommended optimized configuration:

{
  "editor.minimap.enabled": false,
  "editor.smoothScrolling": false,
  "editor.cursorBlinking": "solid",
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "search.followSymlinks": false,
  "extensions.autoUpdate": false,
  "terminal.integrated.gpuAcceleration": "on",
  "terminal.integrated.scrollback": 1000,
  "workbench.startupEditor": "none",
  "git.autofetch": false
}

Verify:

Claude responsiveness
Codex responsiveness
Terminal responsiveness

Proceed to wsl_optimize.md
