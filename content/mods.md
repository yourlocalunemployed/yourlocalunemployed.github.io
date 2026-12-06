---
title: "Mods"
layout: mods
description: "How I mod games with AI agents: what I build, which agents do the work and what they may touch, and the pipeline from a plan to the game folder, the same shape as the lab's."
ShowToc: false
hideMeta: true
comments: false
---

The [AI plane](/ai/) is where agents have real access to infrastructure, and the controls around them are the whole point. Modding is where I try the same agents, and newer frontier models, on something I can afford to break. A mod that fails loses a save; a lab change that fails loses a weekend. So this is the lower-stakes bench: a place to experiment with agentic workflows, split work across subagents, put an independent reviewer over an unattended run, and find out what each model actually does with a game engine's toolchain.

**What I mod.** Mostly The Witcher 3 Next-Gen, built with CDPR's REDkit: armour sets, weapons, gameplay mechanics like a rage meter or a dodge, and visual tweaks. Phantom Blade Zero is the newer project, with Unreal Engine 5.7 built from source for custom assets. It started with Single Player Tarkov, porting abandoned mods to the SPT 4.0 server rewrite.

**How I mod.** Claude is the main agent, with Codex on standby and a shared handoff log so the two never work at once. Big jobs are split across subagents for geometry, textures and cloth physics. On The Witcher 3, the heavy work runs in a cloud sandbox from the agent's own procedural code, using CDPR-based assets only and never another author's mod. Files are hash-checked on the way to the PC, cooked with REDkit, then checked by an automated gate and a security scan. I approve the plan and the install, test in game and report back, and upload to Nexus myself. A separate agent reviews anything that runs unattended overnight.

This page is the method, not a list of mods. The published ones are on [Nexus](https://www.nexusmods.com/profile/yourlocalunemployed).
