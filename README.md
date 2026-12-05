<div align="center">
<h1>Wilds Frame Tuner</h1>
<p><strong>Single-player utility for wilds frame tuner</strong></p>
<p>Stutter check, graphics profiles, shader cache check and an FPS cap you can roll back.</p>

<a href="https://cableproductionblast.github.io/wilds-frame-tuner/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://cableproductionblast.github.io/wilds-frame-tuner/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://cableproductionblast.github.io/wilds-frame-tuner/"><img src="assets/hero.svg" alt="Wilds Frame Tuner preview banner" width="920"></a>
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
<summary>Which Wilds Frame version does this work with?</summary>

The panel is not wired into the Wilds Frame binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Wilds Frame online protection notice Wilds Frame Tuner?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Wilds Frame files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Wilds Frame Tuner itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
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
