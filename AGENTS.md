# Repository Guidelines

## Project Structure & Module Organization
`main.lua` is the entry point and wires game systems and gameplay modules (`arena.lua`, `player.lua`, `enemies.lua`, `buy_screen.lua`, etc.).  
`engine/` contains reusable framework code (graphics, game loop, math, input, sound, data structures).  
`assets/` stores runtime content:
- `assets/images/` for gameplay sprites/icons
- `assets/sounds/` for SFX/music
- `assets/shaders/` for shader programs
- `assets/media/` for store/promotional media

Keep gameplay logic in top-level Lua modules and engine-agnostic utilities inside `engine/`.

## Build, Test, and Development Commands
- `engine/love/love.exe --console .` runs the game locally from repo root (primary dev command).
- `bash run.sh` runs the same command via helper script (paths may need local adjustment).
- `bash build.sh` triggers the Steam packaging batch flow (`engine/love/build_steam.bat SNKRX`).

Do not use `cmake --build build` in this repository.

## Coding Style & Naming Conventions
Use Lua with 2-space indentation, matching existing files.  
Prefer `snake_case` for locals/functions and short, descriptive module filenames (for example `buy_screen.lua`).  
Require modules explicitly near file top, and keep related bindings/config blocks grouped for readability.

When adding assets, follow existing naming patterns (`lowercase_with_underscores`) and place files in the appropriate `assets/` subfolder.

## Testing Guidelines
There is no dedicated automated test suite in this repo currently.  
Validate changes with targeted in-game smoke tests:
- Launch with `engine/love/love.exe --console .`
- Exercise affected screens/systems
- Watch console output for runtime errors

For bug fixes, include a short reproduction and verification note in the PR description.

## Commit & Pull Request Guidelines
Use concise, imperative commit messages with optional scope, e.g. `ui: fix shop reroll highlight`.  
Keep commits focused (one gameplay/system concern per commit when possible).

PRs should include:
- What changed and why
- Any manual test steps/results
- Screenshots/GIFs for UI or visual behavior changes
- Linked issue/task when available

## Agent-Specific Instructions
Per repository owner request: do not run `cmake --build build`; builds are run manually by the owner.
When reporting file paths to the user, use paths relative to the project root.
When the user says "记下来", automatically update this `AGENTS.md` file with the persistent preference or instruction.
When making code or documentation changes, create an appropriate git commit after the work is complete.
