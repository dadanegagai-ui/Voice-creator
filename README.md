# Voice-creator
Generate voices without using ElevenLabs. 

# Professional Voice Production Skill

## Overview

The **professional-voice-production** skill turns raw scripts into professionally structured voice-over projects. It focuses on natural-sounding narration, emotional consistency, clear pronunciation, professional pacing, and cinematic storytelling while preserving factual accuracy.

It is designed for documentaries, educational videos, horror/suspense stories, biblical content, and other long-form narration projects. The default language is Brazilian Portuguese (pt-BR), with support for other languages when requested.

**Important constraints:**
- Never uses ElevenLabs.
- Never claims audio has been generated unless an actual audio file was created and validated.
- Never invents historical facts or sacrifices accuracy for drama.

## How the Skill Works

The skill follows a structured production pipeline:

### 1. Project Analysis
Before any writing, it analyzes:
- Video subject and content category
- Target audience
- Desired duration
- Narration language
- Number of speakers
- Required emotional tone

It does not ask for information the user has already provided.

### 2. Voice Direction Selection
It chooses an appropriate narration style based on the project type:

| Project Type              | Delivery Style                                      |
|---------------------------|-----------------------------------------------------|
| Historical documentaries  | Serious, authoritative, moderate pacing             |
| Horror stories            | Mysterious, controlled pacing, suspenseful pauses   |
| Suspense                  | Dynamic pacing, strategic pauses, gradual tension   |
| Biblical documentaries    | Respectful, informative, documentary-style          |
| Educational videos        | Clear, engaging, natural pacing, accessible         |

### 3. Script Preparation
Scripts are prepared for professional voice synthesis while:
- Preserving original meaning
- Correcting punctuation when needed
- Breaking long sentences into natural sections
- Separating narration from character dialogue
- Keeping proper names intact
- Adding pronunciation notes when necessary

### 4. Emotional Direction
Internal production annotations are used (these are **not** spoken aloud):

```
[VOICE: NARRATOR]
[EMOTION: SERIOUS]
[DELIVERY: DOCUMENTARY]
[PAUSE: SHORT]
[PAUSE: LONG]
[EMPHASIS: IMPORTANT PHRASE]
```

These are later converted into style instructions supported by the target speech synthesis service.

### 5. Long-Form Organization
For longer projects, the skill:
1. Divides the script into logical chapters
2. Preserves the original sequence
3. Avoids cutting sentences mid-way
4. Maintains consistent narration characteristics
5. Assigns sequential filenames
6. Prepares a complete master script

**Example structure:**
```
Project/
├── 01_intro.txt
├── 02_background.txt
├── 03_main_story.txt
├── 04_climax.txt
├── 05_conclusion.txt
└── complete_script.txt
```

### 6. Character Voices
When dialogue is present:
- Each speaker is identified
- Distinct vocal characteristics are defined
- Character consistency is maintained
- Dialogue is clearly separated
- Pronunciation notes are included when needed

### 7. Text-to-Speech (TTS) Preparation
The skill prepares structured data ready for compatible AI speech services. Example format:

```json
{
  "language": "pt-BR",
  "project_type": "documentary",
  "narrator": {
    "style": "serious",
    "pace": "moderate",
    "emotion": "documentary"
  },
  "segments": [
    {
      "id": 1,
      "text": "Narration text.",
      "direction": "Serious documentary delivery."
    }
  ]
}
```

The structure is adapted to the actual capabilities of the selected service. It does not assume every TTS engine supports the same settings.

### 8. Audio Production Stage
Audio generation is treated as a **separate** production stage:
- Only authorized and available speech synthesis tools are used
- No fabricated API responses, audio files, or download links
- Credentials and API keys are never exposed
- If audio generation is unavailable, the skill delivers the prepared scripts and clearly explains what remains to be done

### 9. Quality Control
Before delivery, the skill verifies:
- Script completeness
- Correct chapter sequence
- Pronunciation notes
- Character consistency
- Appropriate emotional direction
- Absence of unnecessary repetition
- Preservation of important information

## Final Delivery

A completed project includes:

1. Prepared narration script
2. Voice direction instructions
3. Chapter organization
4. Emotional annotations
5. Pronunciation guide
6. Structured text ready for compatible TTS services

## Core Principle

Professional voice production combines **accurate information**, **natural narration**, **emotional consistency**, and **clear organization**.

Factual accuracy is never sacrificed for dramatic effect, and the skill never claims that audio has been generated when it has not.
