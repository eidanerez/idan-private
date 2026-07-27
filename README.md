# Setup (do this once) — Windows

This folder is your own private space (`the-light-life` + anything else you add). It is not shared with Yaeli. Your repo: `https://github.com/eidanerez/idan-private.git`

1. Put this folder and the shared repo side by side on disk, e.g. in `Documents\GitHub\`:
   ```
   Documents\GitHub\
     the-system-shared\   <- clone from GitHub (accept Yaeli's collaborator invite first)
     idan-private\         <- this folder, pushed to your own repo above
   ```
2. Link the shared agents/tools in. Open **Command Prompt** (search "cmd" in the Start menu), then:
   ```
   cd Documents\GitHub\idan-private
   mklink /J A-agents ..\the-system-shared\A-agents
   mklink /J T-tools ..\the-system-shared\T-tools
   ```
   (`/J` makes a junction — no admin rights needed, unlike a real symlink on Windows.)
3. Add these two lines to this folder's `.gitignore` so GitHub Desktop doesn't try to upload copies of them into your repo (they already live in the shared repo, no need to duplicate):
   ```
   A-agents/
   T-tools/
   ```
4. That's it. Claude Code (or whatever you use) reads `CLAUDE.md` in this folder and finds the shared agents/tools through the junctions.
