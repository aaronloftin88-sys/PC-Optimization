# SYSTEM AUDIT MODULE

Collect full system profile.

Run:

CPU:
wmic cpu get Name,NumberOfCores,NumberOfLogicalProcessors,MaxClockSpeed

RAM:
wmic MEMORYCHIP get Capacity,Speed,ConfiguredClockSpeed,PartNumber

Disk:
wmic diskdrive get model,mediatype,size

GPU:
wmic path win32_VideoController get name

Motherboard:
wmic baseboard get product,Manufacturer

Windows version:
systeminfo

Power plan:
powercfg /list

WSL status:
wsl --status

Running processes:
tasklist

VS Code processes:
tasklist | findstr Code

Claude processes:
tasklist | findstr claude

Obsidian processes:
tasklist | findstr obsidian

Analyze findings.

Identify bottlenecks.

Then proceed to system_optimize.md
