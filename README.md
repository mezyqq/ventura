# Ventura 2.1

**Cracked by deobfed** · Discord: `deobfed`

[Overview](#overview) · [Troubleshooting](#if-ventura-wont-start) · [Report template](#report-template) · [AI repair guide](#fixing-a-bug-with-an-ai-coding-agent) · [Credits](#credits)

---

## Overview

This README accompanies **Ventura 2.1** for Minecraft. If the client fails to start on your PC, use the last screen you saw to narrow down where it stopped. That detail makes “it doesn't work on my PC” much easier to investigate.

## If Ventura won't start

| What you see | What to check |
| --- | --- |
| The launcher closes before Minecraft appears | Note whether a message flashed on screen. Copy its exact wording or take a screenshot if it happens again. |
| Minecraft starts, but the client menu never appears | Check which game instance you launched. Record the instance name and Minecraft version shown in the launcher. |
| Minecraft closes while loading | Open the game instance's folder and look for the newest file in `crash-reports/`. Match its timestamp to the failed launch. |
| The game freezes without a crash report | Check `logs/latest.log` in the same instance. Look at the entries around the time the window stopped responding. |

### Finding the right log

For Prism-based launchers, open the folder for the instance you actually played, then enter its Minecraft folder. Copy the relevant lines from `logs/latest.log` **before launching again** so you keep the record of the failed run. If the launcher closed before Minecraft started, the game log may still belong to an earlier session.

## Report template

Copy this block and fill in what you observed. If there was no error message, describe the last thing visible on screen.

```text
Ventura version: 2.1
Minecraft version:
Launcher and instance:
Windows version:

I expected:
What happened instead:
Last screen I saw:
Exact error message:
Relevant log excerpt:
```

## Fixing a bug with an AI coding agent

You can use any AI coding agent with access to the project folder. OpenCode is one option. Open a working copy of the source project, give the agent the exact error, and tell it what you expected to happen. If all you have is the executable, the agent can help interpret a crash log, but editing and rebuilding the project requires source files and a working build setup.

1. **Capture the failure.** Write down the shortest set of steps that triggers it. Include the Minecraft version and the relevant log excerpt.
2. **Open the source folder.** Choose the directory that contains the build files. In OpenCode, start a session there and paste the prompt below.
3. **Check the result.** Review the changed files, then repeat the same steps using the rebuilt copy. A successful build alone doesn't show that a runtime crash is fixed.

### Prompt to paste

```text
Help me fix a bug in this working copy of Ventura 2.1.

Expected behavior: [what should happen]
Actual behavior: [what happens instead]
Steps to reproduce: [shortest sequence]
Error or log excerpt: [paste the relevant lines]

Inspect the project and trace the error to the code that causes it.
Make the smallest change that fixes the cause. Run the project's
existing build and relevant checks. Tell me which files changed,
where the rebuilt artifact is, and how to verify the fix in-game.
If you can't reproduce the issue, tell me what evidence is missing.
```

> **About model flags:** An AI agent may flag a request involving a cracked build. This can depend on the prompt, the model, and the provider. Reports about Claude Opus 5.5 or later flagging this project are unverified.

## Credits

**deobfed** — credited for the crack.  
**Discord** — `deobfed`
