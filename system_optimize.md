# WINDOWS SYSTEM OPTIMIZATION MODULE

GOAL: Maximize CPU scheduling, RAM efficiency, disk performance

Step 1 — Set Ultimate Performance mode:

powercfg /duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61

powercfg /setactive e9a42b02-d5df-448d-aa00-03f14749eb61

Step 2 — Disable CPU core parking

Verify cores are not parked.

Step 3 — Disable unnecessary startup apps

Identify startup programs impacting performance.

Step 4 — Optimize Windows visual settings

Set for performance mode.

Step 5 — Optimize paging configuration

Ensure paging is on SSD only.

Step 6 — Optimize disk performance

Verify NVMe driver usage if applicable.

Step 7 — Reduce background services safely

DO NOT disable critical services.

Report all changes.

Proceed to vscode_optimize.md
