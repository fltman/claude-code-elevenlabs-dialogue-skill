# Claude Code ElevenLabs Dialogue Skill

[![Support me on Patreon](https://img.shields.io/badge/Patreon-Support%20my%20work-FF424D?style=flat&logo=patreon&logoColor=white)](https://www.patreon.com/AndersBjarby)

A Claude Code skill and subagent for producing voice content with ElevenLabs: write precise 300-character voice-style descriptions and generate multi-voice dialogue audio (podcasts, audiobook scenes, character conversations) via the Text-to-Dialogue API.

## What's included

- **`skills/elevenlabs-skill/SKILL.md`** – a voice-style creator that outputs exactly 300-character voice profiles (tone, pitch, pace, texture, emotion, accent).
- **`skills/elevenlabs-skill/scripts/generate_dialogue.py`** – a script that turns a JSON list of lines (text + `voice_id`) into a single MP3, automatically splitting dialogues over 2000 characters into chunks and concatenating them.
- **`agents/elevenlabs-voice.md`** – a voice-production subagent that ties the skills together.

## Usage

Install the dependencies and set your API key:

```bash
pip install elevenlabs pydub   # pydub or ffmpeg needed for long dialogues
export ELEVENLABS_API_KEY='your-key-here'
```

Generate dialogue audio:

```bash
# From a JSON file:
python skills/elevenlabs-skill/scripts/generate_dialogue.py --input dialogue.json --output conversation.mp3

# From inline JSON:
python skills/elevenlabs-skill/scripts/generate_dialogue.py \
  --json '[{"text": "Hello!", "voice_id": "21m00Tcm4TlvDq8ikWAM"}]' --output hello.mp3
```

JSON format: an array of `{"text": "...", "voice_id": "..."}` objects. To use the skill and agent inside Claude Code, copy them into your `.claude/` (or `~/.claude/`) `skills/` and `agents/` directories.

## Tech

Claude Code skill + subagent (Markdown), Python 3, and the ElevenLabs SDK.
