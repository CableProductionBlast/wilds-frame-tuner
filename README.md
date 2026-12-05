<div align="center">
<h1>Wilds Frame Tuner</h1>
<p><strong>Single-player utility for wilds frame tuner</strong></p>
<p>Stutter check, graphics profiles, shader cache check and an FPS cap you can roll back.</p>

<a href="https://cableproductionblast.github.io/wilds-frame-tuner/#download"><img src="https://img.shields.io/badge/get-the%20build-8b6b9e?style=flat-square" alt="Get the build"></a>
<a href="https://cableproductionblast.github.io/wilds-frame-tuner/"><img src="https://img.shields.io/badge/landing-page-8b6b9e?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-8b6b9e?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-8b6b9e?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://cableproductionblast.github.io/wilds-frame-tuner/"><img src="assets/hero.svg" alt="Wilds Frame Tuner panel preview" width="920"></a>
</div>

## At a glance

The scope of Wilds Frame Tuner is deliberately narrow: **wilds frame tuner**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## Toolset

| Feature | What it does |
|---|---|
| **Stutter check** | Log a hunt in the Windward Plains and the tool marks the frame-time spikes that land on weather shifts, Sandtide dust or a Rey Dau rail cannon charge. |
| **Graphics profiles** | Save a profile for each locale you farm: one for the Scarlet Forest canopy, one for the Oilwell Basin heat haze, and switch between them before a hunt starts. |
| **Shader cache check** | Read the shader cache state before a session, flag rebuilds after a driver update, and warn when a partial compile is likely behind the hitching on first hunt. |
| **FPS cap setup** | Set a frame cap that matches your monitor and holds steady during Inclemency weather, with a separate ceiling for the Gathering Hub where the load drops. |
| **Config backup** | Keep a dated copy of the graphics settings you were running for each profile, so a bad experiment before an Arkveld hunt can be rolled back in one click. |
| **Session notes** | Write down what changed between hunts — cap, upscaling, texture setting — and keep the note attached to the profile that produced the smoother run. |

## Setup

1. **Pick your current profile.** Choose the profile that matches how you play now, then run a short hunt in the Windward Plains so the tool has frame-time data to read.
2. **Read the stutter check.** The stutter check lists each spike with the moment it happened, so you can tell a shader rebuild apart from a heavy Chatacabra pack fight.
3. **Lock the cap and save.** Set the frame cap for that profile, store the config copy, and add a session note about the locale and weather you tested under.

No service is left behind after that. The folder keeps the profile, the app stays idle until you call it.

## Answers

<details>
<summary>What does the wilds frame tuner actually change?</summary>

It changes graphics settings that are exposed to you anyway: frame cap, upscaling mode, texture and shadow levels, plus the profile and backup records you keep for each locale. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Will a frame cap fix the hitching in the Scarlet Forest?</summary>

A cap can flatten spikes but it will not remove a shader rebuild or a heavy weather transition. Run the stutter check first so you can see which of the two you are dealing with.
</details>
<details>
<summary>How many profiles can I keep for different locales?</summary>

As many as you actually use. Most hunters keep three: a Windward Plains profile, one for the Iceshard Cliffs, and a lighter setup for the Gathering Hub where the frame load drops.
</details>
<details>
<summary>Does the shader cache check delete anything?</summary>

No. It reads the current state and reports whether the cache was rebuilt after a driver change. Clearing it is your decision and is done through the game or your graphics driver, not here.
</details>
<details>
<summary>Can I move a profile to another PC?</summary>

Yes, a profile and its config copy can be carried to a second machine, which helps when you compare a laptop against a desktop on the same Arkveld hunt. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Do the session notes affect the game itself?</summary>

They are written records only, tied to a profile and a date. Their job is to tell you which combination of cap, upscaling and locale produced the smoother hunt last week.
</details>

## Why it exists

Nothing here aims to replace a full modding suite. The point is the opposite: a narrow panel that does a handful of jobs and stays documented.

- **Local data.** Entries never leave the machine.
- **Small surface.** One window, one build, no bundled extras.
- **Plain files.** Profiles are stored where you can back them up yourself.

## Runtime needs

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app and its settings |
| Setup | Single archive |

## Scope and limits

- Keep the tool to your own machine and your own copy of the game; nothing here is meant for sharing settings with other players.
- Use the frame cap and profile changes for your own performance only; do not present tuned settings as required for group hunts.
- Cap and profile changes are visual settings; they do not alter monster behaviour, quest rewards or drop tables in any way.
- No tool can guarantee how a game's anti-helper will read a changed config, so review the current rules before you launch online.
- Restore a backed-up profile instead of editing values you do not understand, and keep notes so a change can be undone later.

The scope stops at your own machine: no peer traffic, no server files, no ownership checks touched. Offline and single-player is where it works.

## Obtaining the app

Everything ships from one address: [https://cableproductionblast.github.io/wilds-frame-tuner/](https://cableproductionblast.github.io/wilds-frame-tuner/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

Windows may ask for elevation once, when the app writes its settings folder for the first time. Decline and it still runs, it just cannot save.

## Rights and names

An independent build, maintained outside of any publisher. Product names are used to describe compatibility and are the property of their owners. Backup before edits, offline modes only.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
