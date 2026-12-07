# seedance30-multishot-storyboard-prompts

Structured JSON/YAML multi-shot storyboard prompt library for cinematic AI video with native synced audio and persistent characters on [Seedance 3.0](https://seedance30.com/).

## Overview

This repo provides reusable prompt templates for generating multi-shot video sequences with Seedance 3.0. Each template enforces consistent character appearance, audio sync, and scene transitions—reducing iteration time from hours to minutes.

## Features

- **Multi-shot storyboards**: Pre-built JSON/YAML for 2-8 shot narratives
- **Persistent characters**: Reference IDs and visual descriptors for frame-to-frame consistency
- **Native audio sync**: Timestamp-aligned dialogue and sound effect markers
- **Cinematic directives**: Camera motion, lighting, and pacing controls

## Usage

1. Clone the repo.
2. Pick a template from `templates/`.
3. Replace placeholder character names and scene descriptions.
4. Feed the JSON/YAML to Seedance 3.0's API or UI.

Example:
```bash
python apply_template.py templates/action_chase.json --output my_storyboard.json
```

## Templates

- `action_chase.json` – 5 shots, fast cuts, persistent antagonist
- `dialogue_two_shot.yaml` – 3 shots, audio sync markers, character A/B
- `cinematic_opening.json` – 8 shots, slow zooms, mood lighting

## Resources

- [Seedance 3.0](https://seedance30.com/) – platform and API docs
- `examples/` – sample outputs from each template
- `CONTRIBUTING.md` – how to add new templates

---

Live Reference: [seedance30.com](https://seedance30.com/)
