<div align="center">
<h1>Monster Hunter Wilds Frame Tuner</h1>
<p><strong>Local-first helper: wilds frame tuner</strong></p>
<p>Stutter check, graphics profiles, shader cache check and an FPS cap you can roll back.</p>

<a href="https://cableproductionblast.github.io/wilds-frame-tuner/#download"><img src="https://img.shields.io/badge/get-the%20build-8b6b9e?style=flat-square" alt="Get the build"></a>
<a href="https://cableproductionblast.github.io/wilds-frame-tuner/"><img src="https://img.shields.io/badge/landing-page-8b6b9e?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-8b6b9e?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-8b6b9e?style=flat-square" alt="MIT license">
</div>

## At a glance

For **wilds frame tuner**, Monster Hunter Wilds Frame Tuner keeps everything in one panel on Windows. Nothing runs behind the game, and there is no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

## Scope decisions

The niche is small and specific, so the tool stays small and specific too. One install, one set of local files, one documented behaviour.

- **Quiet by default.** No notifications, no autostart clutter.
- **Readable state.** Every toggle shows its current value without a second window.
- **Plain files.** Profiles are stored where you can back them up yourself.

## Inside the panel

| Feature | What it does |
|---|---|
| **Stutter check** | Log a hunt in the Windward Plains and the tool marks the frame-time spikes that land on weather shifts, Sandtide dust or. |
| **Graphics profiles** | Save a profile for each locale you farm: one for the Scarlet Forest canopy, one for the Oilwell Basin heat haze, and. |
| **Shader cache check** | Read the shader cache state before a session, flag rebuilds after a driver update, and warn when a partial compile is likely. |
| **FPS cap setup** | Set a frame cap that matches your monitor and holds steady during Inclemency weather, with a separate ceiling for the Gathering Hub. |
| **Config backup** | Keep a dated copy of the graphics settings you were running for each profile, so a bad experiment before an Arkveld hunt. |
| **Session notes** | Write down what changed between hunts — cap, upscaling, texture setting — and keep the note attached to the profile that produced. |

## Release channel

Get it from [https://cableproductionblast.github.io/wilds-frame-tuner/](https://cableproductionblast.github.io/wilds-frame-tuner/). The page links the current archive directly, no registration step in between, and it is refreshed whenever 1.0.0 changes.

Most setups never need elevation. Reach for run as administrator only if the app reports that it cannot write its own folder.

## What it will not do

- Keep the tool to your own machine and your own copy of the game; nothing here.
- Use the frame cap and profile changes for your own performance only; do not present tuned.
- Cap and profile changes are visual settings; they do not alter monster behaviour, quest rewards or.
- No tool can guarantee how a game's anti-helper will read a changed config, so review the.
- Restore a backed-up profile instead of editing values you do not understand, and keep notes so.

Play it offline and in single-player. There is no code path that reaches other players or game servers.

## Three steps from zero

1. **Pick your current profile.** Choose the profile that matches how you play now, then run a short hunt in the Windward Plains.
2. **Read the stutter check.** The stutter check lists each spike with the moment it happened, so you can tell a shader rebuild.
3. **Lock the cap and save.** Set the frame cap for that profile, store the config copy, and add a session note about the.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## Prerequisites

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app and its settings |
| Setup | Single archive |
| Windows 10 or 11 on a 64-bit PC. |
| Monster Hunter Wilds installed and launched once, so. |
| A graphics driver from your card vendor, updated. |
| Enough disk room for a few profiles, their. |

## Questions we expected

<details>
<summary>What does the wilds frame tuner actually change?</summary>

It changes graphics settings that are exposed to you anyway: frame cap, upscaling mode, texture and shadow levels, plus the profile and backup records you keep.
</details>
<details>
<summary>Will a frame cap fix the hitching in the Scarlet Forest?</summary>

A cap can flatten spikes but it will not remove a shader rebuild or a heavy weather transition.
</details>
<details>
<summary>How many profiles can I keep for different locales?</summary>

As many as you actually use. Most hunters keep three: a Windward Plains profile, one for the Iceshard Cliffs, and a lighter setup for the Gathering.
</details>
<details>
<summary>Does the shader cache check delete anything?</summary>

No. It reads the current state and reports whether the cache was rebuilt after a driver change.
</details>
<details>
<summary>Can I move a profile to another PC?</summary>

Yes, a profile and its config copy can be carried to a second machine, which helps when you compare a laptop against a desktop on the.
</details>
<details>
<summary>Do the session notes affect the game itself?</summary>

They are written records only, tied to a profile and a date. Their job is to tell you which combination of cap, upscaling and locale produced.
</details>

## Phrases in scope

wilds frame tuner, monster hunter wilds stutter fix, monster hunter wilds fps cap, wilds graphics settings pc, monster hunter wilds shader cache, wilds config backup, monster hunter wilds frame time, monster-hunter-wilds, wilds-frame-tuner, frame-time, stutter-check, graphics-profiles, shader-cache, fps-cap, config-backup, session-notes, windows-tool

## Affiliation

Independent work, no sponsorship, no endorsement. Trademarks mentioned belong to whoever owns them. Use it in the modes the game permits and keep a copy of your settings.

<sub>1.0.0 · 2026 · MIT</sub>
