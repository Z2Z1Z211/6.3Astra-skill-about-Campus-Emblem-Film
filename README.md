# 6.3Astra-skill
Reusable Codex skill for school-specific emblem films

## Campus Emblem Film

This repository contains a reusable Codex skill for school-specific emblem films. It defaults to a continuous photo-edge tracing reveal when that style is requested, while also supporting thematic transformation when explicitly requested. Every new school needs its own verified identity, emblem, and suitable source imagery.

## Use in Codex

Install this folder under `$CODEX_HOME/skills/campus-emblem-film/` (or `~/.codex/skills/campus-emblem-film/`). In a new conversation, invoke `$campus-emblem-film` and provide the target school's official emblem plus any authorized photographs, project files, and delivery requirements. If the skill is not installed, open this repository and ask Codex to read `SKILL.md` and the linked references.

## Example

> Use `$campus-emblem-film` to create a continuous emblem-tracing film for the target school using its official emblem and authorized campus photographs in this workspace. First check that each photographed edge genuinely matches the next emblem contour, then render and verify the film.

The workflow can be repeated for another school, but do not reuse facts, footage, logos, campus names, or identity colors from a previous school. The skill contains creative and production guidance only; no school emblem, school photos, music, or footage are bundled.
