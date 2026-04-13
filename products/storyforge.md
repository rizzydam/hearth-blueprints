> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: storyforge-dev
description: "StoryForge development — AI-powered story writing, storyboarding, narrative structure, and creative generation. MANDATORY TRIGGERS: Working on the story writer app, building narrative features, creating children's story generators, building plot engines, storyboarding tools, character builders, or any creative writing AI feature. Also trigger for 'story app', 'storyboard', 'narrative', 'children's story', 'plot', or integrating narrative generation into other apps."
---

# StoryForge Development Skill

StoryForge turns ideas and plot points into narrative. Its architecture crosses into every other app because narrative generation is a universal capability — presenting financial summaries as stories (SpendSense), writing project descriptions (BuildCalc), generating deal summaries (PriceHawk).

## Core Intelligence Engines

### 1. Plot Structure Engine
Analyzes narrative arc and generates story structure.

**Input:** Scene/beat list, genre, target audience
**Output:** Structured plot with pacing scores, act breaks, tension curve

```
Story Spine:
  Act 1 (Setup 25%):    Introduce world + character + problem
  Act 2a (Rising 25%):  Attempts to solve, complications
  Act 2b (Crisis 25%):  Biggest obstacle, darkest moment
  Act 3 (Resolution 25%): Climax + resolution + new normal
```

**Coaching opportunity:** Show the user their tension curve overlaid on a "classic" curve. "Your story sags in the middle — try adding a complication at scene 4."

### 2. Character Builder Engine
Creates consistent characters with traits, relationships, and voice.

**Intelligence:**
- Trait consistency checker (a "shy" character shouldn't have 5 scenes of public speaking without growth arc)
- Relationship mapper (who knows whom, alliances, conflicts)
- Voice differentiator (each character should sound different — sentence length, vocabulary, verbal tics)

**Coaching:** "Your two main characters speak very similarly. Try giving one shorter sentences and the other more questions."

### 3. Children's Story Generator
Jordan's killer feature: instant bedtime stories from random inputs.

**Input:** Child picks: animal + place + lesson (e.g., "penguin + volcano + sharing")
**Output:** Complete 5-minute story with:
- Age-appropriate vocabulary (selectable: 3-5, 5-8, 8-12)
- Repetitive structures for young kids ("and the penguin waddled on...")
- Clear moral without being preachy
- Optional illustration prompts per scene

**Implementation:**
```python
def generate_children_story(animal, place, lesson, age_range):
    prompt = f"""Write a children's story for ages {age_range}.
    Main character: a {animal}
    Setting: {place}
    Theme/lesson: {lesson}

    Requirements:
    - 500-800 words for ages 3-5, 800-1200 for 5-8, 1200-2000 for 8-12
    - Use the character's name (invent one that fits)
    - Include 3-5 scene breaks (for page turns)
    - End with the lesson learned naturally through the story, not stated directly
    - Include [ILLUSTRATION: description] tags for each scene
    """
    # Route through AI provider (Claude primary for creative)
    return ai_router.generate("creative", prompt)
```

### 4. Scene Card System
Visual storyboard with draggable scenes.

**Each scene card contains:**
- Scene number + title
- Setting (where)
- Characters present
- Action (what happens)
- Emotional beat (how does the reader feel)
- Word count target
- Status (outline → draft → revised → final)

**Intelligence:** Auto-detect when scenes are out of order or when there's a logic gap ("Character B is in Scene 7 but wasn't introduced until Scene 9").

### 5. Narrative Voice Engine
Maintains consistent tone, style, and voice across a story.

**Configurable parameters:**
- POV (first, third limited, third omniscient)
- Tense (past, present)
- Tone (whimsical, serious, dark, comedic, educational)
- Vocabulary level (simple → literary)
- Sentence rhythm (short and punchy → long and flowing)

### 6. Cross-App Narrative Integration
This is what makes StoryForge part of the master architecture:

| App | How StoryForge Helps |
|-----|---------------------|
| SpendSense | Monthly spending summaries written as narratives, not data dumps |
| PriceHawk | Deal descriptions with context and comparison stories |
| HealthGuard | Benefits explanations in plain language, appointment reminders as friendly narratives |
| BuildCalc | Project descriptions, client-facing estimate summaries |
| Personal Hub | Daily/weekly life summaries across all apps |

## AI Provider Routing

| Task | Primary Provider | Why |
|------|-----------------|-----|
| Story generation | Claude | Best at creative, nuanced writing |
| Plot analysis | Claude | Understands narrative structure |
| Grammar/style | OpenAI | Fast, good at mechanical editing |
| Illustration prompts | Claude | Descriptive, visual language |
| Quick children's stories | Claude → Ollama fallback | Creative quality matters most |

## Data Model (When Promoted to Full App)

```
Story
├── id, title, genre, target_audience, status
├── scenes[] → Scene (ordered, draggable)
│   ├── id, order, title, setting, action, emotional_beat
│   ├── content (the actual written text)
│   └── illustration_prompt
├── characters[] → Character
│   ├── id, name, traits[], relationships[]
│   └── voice_profile (POV, vocabulary, speech_patterns)
└── metadata
    ├── word_count, target_word_count
    ├── pacing_score, tension_curve[]
    └── created_at, updated_at
```

## Key User Flows

1. **Quick Story**: Pick 3 things → generate → read → save/share
2. **Storyboard**: Create scenes → arrange → write each → review arc
3. **Character Workshop**: Build characters → define relationships → test dialogue
4. **Edit Mode**: AI suggests improvements → user accepts/rejects → iterate
5. **Export**: PDF, EPUB, or shareable link
