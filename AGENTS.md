# Robo-Hexa Agent Instructions

## Project Scope and Safety

- This is the Freenove Big Hexapod Robot Kit for Raspberry Pi. Start with [README.md](README.md), [the communication protocol](code/robot_control_communication_protocol.md), and [the dependency audit](SECURITY-AUDIT.md).
- The desktop client is in [code/Client](code/Client/), and the Pi runtime is in [code/Server](code/Server/). Preserve their exact casing: Linux paths are case-sensitive. Keep client and server command definitions compatible.
- [code/Libs](code/Libs/) contains vendored hardware libraries; do not edit them as if they were application code. Bundled binaries, PDFs, and generated artifacts are opaque; do not modify them as text.
- Keep hands clear, support the robot on a stable raised surface, and keep a physical power disconnect accessible before testing movement. Read-only checks and syntax validation are preferred. Never infer electrical or mechanical safety from SSH, network access, or a successful import.
- Verify the target Pi, board revision, power, pinout, and calibration before hardware commands. Do not assume quadruped mappings or gait constants apply to this hexapod. Treat servo, gait, head, buzzer, and LED controls as hardware-affecting unless proven otherwise.
- Use Python syntax checks for touched runtime files; report physical behavior as unverified unless tested on the target robot. Do not commit Pi-generated files, credentials, private keys, or temporary diagnostic evidence.
- Keep `origin` pointed to `https://github.com/brkpplr/robo-hexa.git`; Freenove is `upstream`, not a push target. Consult the [robot debugging](.github/skills/raspberry-pi-robot-debugging/SKILL.md), [repository maintenance](.github/skills/robotics-repo-maintenance/SKILL.md), and [Windows case recovery](.github/skills/windows-case-rename-merge-recovery/SKILL.md) skills when relevant.

## Branch and Commit Constitution

Follow the [Branch and Commit Constitution](https://github.com/brkpplr/code/blob/main/BRANCH_AND_COMMIT_CONSTITUTION.md):

1. Use `local-setup-<machine-name>-machine` as the one work branch per machine and repository; keep new work off `main`.
2. Before starting and submitting, fetch `origin/main` and fast-forward local `main` to it; never rewrite `main` history. Stop if it has diverged.
3. Merge the updated `main` into the machine branch before starting and submitting; stop on conflicts rather than overwriting work.
4. Make focused, traceable commits: include `owner/repo#number` when an issue exists; otherwise name the concrete fix or initiative. Keep unrelated changes separate.
5. Promptly push committed checkpoints to `origin` on the machine branch. Open or reuse a PR targeting `main`, verify it is open with the correct head and base, and leave it open unless explicitly asked to merge. Never push directly to `main`.
6. Preserve uncommitted work; do not overwrite or automatically stash it. If the tree is dirty, local `main` cannot fast-forward, or a merge fails, stop and report it.
7. Use the canonical clone at `<vault-root>/<repo-name>`; do not create extra clones or worktrees. Before switching away, confirm the machine branch is clean, push all local commits, and verify its remote tip matches. Analyze an existing branch only; if authorized changes are made there, publish and verify them on that existing branch, then return to and verify the machine branch. If publishing is blocked or unauthorized, report it; never redirect work silently or push directly to `main`.

Use the repo-scoped Oltra commands from the vault root:

```powershell
oltra --local-setup --machine <machine-name> --repo robo-hexa
oltra --merge-local-setup --machine <machine-name> --repo robo-hexa
oltra --submit-local-setup --machine <machine-name> --repo robo-hexa
# From the repository root:
git push origin HEAD:refs/heads/local-setup-<machine-name>-machine
```
