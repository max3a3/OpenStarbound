# Pixelcore Session Summary

## What Pixelcore Is

Pixelcore is an Agent Skill for creating lit, layered, living pixel art, including games, films, seamless loops, still images, posters, UI screens, and animated characters. It ships:

- Guidance on compositions, planes, shapes, forms, materials, lighting, and motion
- A zero-dependency WebGL2 engine
- Starter pages for games and other deliverables
- Node.js scripts for project setup, planning, capture, checks, recording, and builds
- A gallery and worked examples

Pixelcore does not require sprite sheets or pre-drawn bitmaps. It builds surfaces from general primitives and computes lighting.

## Installing the Skill

Install Pixelcore in the current project:

```bash
npx skills add xikhar/pixelcore
```

Install it for all projects:

```bash
npx skills add xikhar/pixelcore -g
```

Install it for Claude Code:

```bash
npx skills add xikhar/pixelcore -a claude-code
```

Manual installation is also possible by copying `skills/pixelcore/` to the agent's skills folder, such as `.agents/skills/pixelcore/` or `~/.claude/skills/pixelcore/`.

## Creating a Simple Game

Create a starter project with a 480x270 internal resolution:

```bash
node skills/pixelcore/scripts/new-project.mjs ./my-game \
  --kind game \
  --size 480x270
```

The available deliverable kinds include `still`, `loop`, `film`, `game`, `character`, and `ui`.

The agent can then be given a prompt such as:

```text
Using pixelcore, build a simple 480×270 side-scrolling game with
one controllable pixel-art character, platforms, one enemy, coins,
and keyboard controls. Keep it as a single HTML project.
```

Use additional plain-language details to specify the subject, mood, palette, size, and scope. Pixelcore can also work from sketches, photographs, screenshots, or other references, though a text prompt is sufficient.

## Previewing or Serving the Project

For the exact preview command and options, run:

```bash
node skills/pixelcore/scripts/serve.mjs --help
```

Run help commands from the skill or project folder when needed.

## Requirements

- A WebGL2-compatible browser
- Node.js 22 or newer
- Chrome or Chromium
- Optional: FFmpeg for MP4 or GIF output

Pixelcore itself does not require npm packages, bundlers, or CDNs.

To test the local environment:

```bash
node skills/pixelcore/scripts/selftest.mjs
```
