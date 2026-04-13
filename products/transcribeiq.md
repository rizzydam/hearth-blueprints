> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: transcribeiq-dev
description: TranscribeIQ development — Transcription and text analysis platform for converting audio/video to actionable transcripts with action extraction, theme detection, knowledge base building, and ecosystem integration.
---

# TranscribeIQ Development Skill

## Overview

TranscribeIQ is more than speech-to-text — it's intelligent transcription that extracts meaning from audio. Meeting notes become action items. Therapy sessions become key themes and progress markers. Lectures become study guides. Voice memos become structured data. The platform transcribes, analyzes for patterns, and connects content across the entire ecosystem.

**Core Problem**: Audio is growing faster than people can process it. Meetings are recorded but notes aren't written. Lectures are captured but not reviewed. Therapy sessions aren't analyzed for patterns. TranscribeIQ closes the meaning gap.

---

## Six Intelligence Engines

### 1. Transcription Engine
**Purpose**: Convert audio/video to accurate text with speaker identification and timestamps.

**Capabilities**:
- Audio file processing: MP3, WAV, M4A, WebM, FLAC formats
- Video processing: Extract audio from MP4, MOV, WebM, MKV, etc
- Real-time transcription: Live transcription during meetings/calls (optional)
- Speaker identification: Identify who said what in multi-speaker recordings
- Timestamp alignment: Link transcript to exact audio moment (for review)
- Accuracy improvement: Manual correction interface, speaker identification hints
- Language support: Multi-language transcription (user specifies language)
- Profanity filtering: Optional, user-controlled
- Formatting: Preserve speaker labels, paragraphs, punctuation

**Data Model**:
```
TranscriptionJob:
  - job_id: UUID
  - user_id: UUID
  - file_name: str
  - file_type: enum(audio | video)
  - file_format: str (mp3, wav, mp4, etc)
  - file_size_bytes: integer
  - duration_seconds: float
  - upload_date: datetime
  - processing_status: enum(queued | processing | completed | failed)
  - processing_started_at: datetime
  - processing_completed_at: datetime
  - language: str (en-US, es-ES, etc)
  - error_message: str (if failed)
  - created_at: datetime

Transcript:
  - transcript_id: UUID
  - job_id: UUID
  - user_id: UUID
  - raw_transcript: text (full transcript with timestamps)
  - transcript_with_speakers: text (identified speakers: "JOHN: ...", "SARAH: ...")
  - word_count: integer
  - speaker_count: integer
  - detected_speakers: List[Speaker]
    - speaker_id: str (SPEAKER_1, SPEAKER_2, or name if identified)
    - estimated_name: str (if user hints at identity)
    - word_count_for_speaker: integer (how much did they speak?)
    - speaking_percentage: float (what % of total speaking time)
  - confidence_score: float (0-1, how confident is the transcription?)
  - accuracy_issues: List[Issue]
    - timestamp: float (seconds)
    - issue: str (audio quality, overlapping speakers, background noise)
    - severity: enum(minor | moderate | significant)
  - manual_corrections: List[Correction]
    - timestamp: float
    - original_text: str
    - corrected_text: str
    - correction_date: datetime
  - created_at: datetime

TranscriptSegment:
  - segment_id: UUID
  - transcript_id: UUID
  - speaker: str (SPEAKER_1 or identified name)
  - text: str (what the speaker said)
  - start_time_seconds: float
  - end_time_seconds: float
  - duration_seconds: float
  - confidence: float (0-1, how confident in this segment?)

SpeakerProfile:
  - speaker_id: UUID
  - user_id: UUID
  - speaker_name: str (user identified name, or placeholder SPEAKER_1)
  - alias_names: List[str] (if speaker called by multiple names)
  - total_speaking_time_seconds: float (aggregate across all transcripts)
  - transcript_appearances: integer (in how many transcripts?)
  - speaking_rate: float (words per minute)
  - common_phrases: List[str] (frequently used expressions)
  - tone_patterns: str (formal, casual, technical, etc)
```

**Integration Points**:
- Input: Users upload audio/video files or provide links to recordings
- Output: Transcripts feed into all analysis engines
- Real-time: Optional live transcription integration (using Deepgram, etc)

---

### 2. Action Extraction Engine
**Purpose**: Identify and extract commitments, decisions, and action items from transcripts.

**Capabilities**:
- Action item detection: Recognize language like "I'll...", "we need to...", "action item..."
- Decision capture: "We decided to...", "We're moving forward with..."
- Question identification: Unanswered questions in the discussion
- Commitment extraction: Who committed to what, by when?
- Priority assessment: Flag urgent vs routine action items
- Owner assignment: Who is responsible for this action?
- Due date extraction: When is this due? (explicit or inferred from context)
- Status tracking: Not yet started, in progress, completed

**Data Model**:
```
ActionItem:
  - action_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - action_text: str (e.g., "Send proposal to Client X")
  - action_type: enum(task | decision | follow_up | question | commitment)
  - owner: str (who is responsible?)
  - owner_user_id: UUID (if owner is identified as app user)
  - due_date: date (explicit or inferred)
  - priority: enum(low | medium | high | critical)
  - context: str (surrounding conversation for clarity)
  - timestamp_in_transcript: float (seconds, where was this mentioned?)
  - status: enum(not_started | in_progress | completed | blocked | cancelled)
  - status_updated_date: date
  - completion_date: date (if completed)
  - linked_to_app: str (if relevant to another app, which one?)
    - app_name: str (BizPulse, MindBridge, HealthGuard, etc)
    - entity_type: str (project, client, health condition, etc)
    - entity_id: UUID
  - created_at: datetime

Decision:
  - decision_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - decision_text: str (e.g., "Move launch date to Q3")
  - decision_context: str (why was this decided?)
  - decision_maker: str (who made the decision?)
  - timestamp: float (when in transcript?)
  - impact: str (what does this decision affect?)
  - reversible: bool (can this decision be reversed easily?)
  - follow_up_action_needed: bool (does this decision require action items?)
  - created_at: datetime

Question:
  - question_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - question_text: str (e.g., "What's our budget for marketing?")
  - asker: str (who asked?)
  - answer_found_in_transcript: bool (was it answered in the same conversation?)
  - answer_text: str (if found)
  - timestamp: float (when in transcript?)
  - answer_timestamp: float (if answered in same conversation)
  - still_unanswered: bool (does this need follow-up?)
  - created_at: datetime
```

**Integration Points**:
- BizPulse: Project action items become project tasks
- MindBridge: Therapy homework assignments extracted
- FamilyHub: Family decisions and commitments tracked
- User coaching: Help users understand what was committed

---

### 3. Theme Analysis Engine
**Purpose**: Identify recurring themes, patterns, and sentiment shifts across transcripts.

**Capabilities**:
- Theme extraction: What topics are being discussed?
- Theme frequency: Which themes recur across multiple transcripts?
- Sentiment analysis: Is discussion positive, negative, neutral?
- Sentiment shift detection: When does tone change during conversation?
- Topic segmentation: Different topics covered, time spent on each
- Recurring problems: Issues that keep coming up across meetings
- Stakeholder sentiment: How does each speaker feel about topics?
- Trend analysis: Over time, are themes becoming more/less frequent?

**Data Model**:
```
ThemeAnalysis:
  - analysis_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - detected_themes: List[Theme]
    - theme: str (e.g., "Client Satisfaction", "Budget Concerns", "Timeline Risk")
    - theme_category: str (business | technical | interpersonal | administrative)
    - frequency_in_transcript: integer (how many times mentioned?)
    - first_mention_timestamp: float
    - last_mention_timestamp: float
    - time_spent_minutes: float (aggregate discussion time on this theme)
    - sentiment_for_theme: float (-1 to +1, overall tone about this theme)
    - keywords: List[str] (words associated with this theme in transcript)
  - topic_segmentation: List[TopicSegment]
    - topic: str
    - start_timestamp: float
    - end_timestamp: float
    - duration_minutes: float
    - speakers_involved: List[str]
  - sentiment_curve: List[SentimentPoint]
    - timestamp: float
    - segment_text: str (50-word excerpt)
    - sentiment_score: float (-1 to +1)
    - sentiment_shift: str (positive | neutral | negative | shifting)
  - overall_transcript_sentiment: float (-1 to +1)
  - emotional_tone: str (professional | casual | tense | collaborative | etc)
  - created_at: datetime

RecurringTheme:
  - recurring_id: UUID
  - user_id: UUID
  - theme: str (e.g., "Client wants faster turnaround")
  - first_occurrence_transcript_id: UUID
  - first_occurrence_date: date
  - total_occurrences: integer (across how many transcripts?)
  - occurrence_dates: List[date] (when did this theme appear?)
  - frequency_trend: str (increasing | stable | decreasing)
  - impact_assessment: str (is this a problem that needs addressing?)
  - action_recommended: bool

SpeakerSentiment:
  - sentiment_id: UUID
  - transcript_id: UUID
  - speaker: str
  - overall_sentiment: float (-1 to +1)
  - sentiment_by_theme: List[Object]
    - theme: str
    - sentiment: float
  - tone_descriptors: List[str] (enthusiastic, skeptical, concerned, etc)
  - speaking_patterns: Object
    - dominant_topics: List[str] (what does this speaker focus on?)
    - interruption_count: integer (how often interrupted?)
    - question_frequency: integer (how many questions asked?)
```

**Integration Points**:
- MindBridge: Session themes inform treatment plan adjustments
- BizPulse: Meeting themes reveal client concerns, project risks
- FamilyHub: Family discussion themes identify relationship issues

---

### 4. Summary Generation Engine
**Purpose**: Create configurable summaries at different detail levels.

**Capabilities**:
- Executive brief: 2-3 sentences capturing key decisions and action items
- Detailed notes: Full context with key points highlighted
- Action items only: Just the commitments (who, what, when)
- Key decisions only: Only what was decided
- Custom summaries: User specifies what to focus on
- Reading level adaptation: Adjust complexity (technical vs business English)
- Format options: Bullet points, paragraph, or structured outline
- Theme-focused summaries: Summarize only discussions about specific theme

**Data Model**:
```
Summary:
  - summary_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - summary_type: enum(executive_brief | detailed | action_items_only | decisions_only | custom)
  - summary_text: text
  - summary_format: enum(bullets | paragraphs | outline)
  - reading_level: enum(technical | business | general)
  - key_points: List[str] (the main takeaways)
  - executive_summary: text (2-3 sentence version)
  - length_percentage: float (20% of original, 50% of original, etc)
  - focus_themes: List[str] (if custom, which themes were focused on?)
  - user_customized: bool (did user adjust generated summary?)
  - customization_notes: str (what did user change?)
  - created_at: datetime

CustomSummaryTemplate:
  - template_id: UUID
  - user_id: UUID
  - template_name: str (e.g., "Client Meeting Notes")
  - summary_structure: str (what sections should be included?)
  - focus_areas: List[str] (what matters most for this template?)
  - exclude_topics: List[str] (what should be skipped?)
  - reading_level: str
  - format: str
```

**Integration Points**:
- User coaching: Summaries teach what matters in different contexts
- Other apps: Share summaries with relevant apps (MindBridge, BizPulse, etc)
- Diction-intelligence: Adapt reading level and tone

---

### 5. Knowledge Extraction Engine
**Purpose**: Build searchable knowledge base from accumulated transcriptions.

**Capabilities**:
- Entity recognition: Names, companies, products, locations mentioned
- Fact extraction: Concrete information stated in transcripts
- Decision history: Track what was decided when (for future reference)
- Question bank: Unanswered questions that keep coming up
- Process documentation: If transcribing training, extract process steps
- Expert identification: Who is knowledgeable about what topics?
- Cross-transcript search: Find what was said about topic X across all transcripts
- Knowledge graph: Relationships between entities and ideas

**Data Model**:
```
KnowledgeBase:
  - kb_id: UUID
  - user_id: UUID
  - knowledge_item_id: UUID
  - item_type: enum(fact | decision | process_step | question | definition | expert_knowledge)
  - content: str (the actual knowledge)
  - source_transcript_ids: List[UUID] (which transcripts contain this?)
  - source_timestamps: List[float] (where in transcripts?)
  - associated_entities: List[Entity]
    - entity: str (person, company, product, etc)
    - entity_type: str (person | organization | product | location | concept)
  - tags: List[str] (for searchability)
  - created_at: datetime
  - last_referenced: datetime
  - reference_count: integer (how many times is this knowledge referenced?)

Fact:
  - fact_id: UUID
  - kb_id: UUID
  - fact: str (e.g., "Budget is $50,000")
  - context: str (when/why is this true?)
  - source_transcript: UUID
  - confidence: float (0-1, how confident is this accurate?)
  - fact_checked_by_user: bool (has user verified this?)
  - expiration_date: date (if fact might change, when?)

DecisionHistory:
  - decision_id: UUID
  - kb_id: UUID
  - decision: str (what was decided?)
  - decided_at_transcript: UUID
  - decided_date: date
  - decision_maker: str
  - rationale: str (why was this decided?)
  - changed_since: bool (was this decision changed later?)
  - new_decision: str (if changed, what's the new decision?)
  - change_date: date

ExpertProfile:
  - expert_id: UUID
  - user_id: UUID
  - expert_name: str
  - expertise_areas: List[str] (topics they know about)
  - knowledge_count: integer (how many facts/expertise they provided?)
  - appearance_frequency: integer (in how many transcripts?)
  - reliability_score: float (are they usually accurate?)

KnowledgeSearch:
  - search_id: UUID
  - user_id: UUID
  - query: str (what the user searched for)
  - results: List[KnowledgeItem]
    - item: str
    - relevance_score: float
    - source_transcripts: List[UUID]
  - created_at: datetime
```

**Integration Points**:
- DocuSense: Transcripts become part of searchable document library
- SkillForge: Training transcripts become learning materials
- BizPulse: Client knowledge extracted and organized
- MindBridge: Therapy knowledge base (anonymized, privacy-protected)

---

### 6. Cross-Reference Engine
**Purpose**: Link transcript content to other apps in the ecosystem.

**Capabilities**:
- Automatic detection: Identify when transcript mentions content relevant to other apps
- Linking suggestions: "This mentions a health concern, should I link to HealthGuard?"
- Manual linking: User explicitly link transcript to app/entity
- Bidirectional links: From transcript → app entity and from app entity → transcript
- Context-aware linking: Link specific segments (not whole transcript)
- Privacy-respecting: Only link with explicit user consent
- Multi-app impact assessment: Show what this transcript means across apps

**Data Model**:
```
CrossReference:
  - ref_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - target_app: str (SpendSense | HealthGuard | FamilyHub | BizPulse | MindBridge | etc)
  - target_entity_type: str (expense | health_condition | family_event | project | client | etc)
  - target_entity_id: UUID
  - reference_type: enum(mentions | discusses | impacts | relates_to)
  - referenced_segment_start: float (where in transcript?)
  - referenced_segment_end: float
  - context_snippet: str (excerpt from transcript)
  - auto_detected: bool (found by AI or manually created?)
  - user_confirmed: bool (user approved this link?)
  - created_at: datetime

AppMention:
  - mention_id: UUID
  - transcript_id: UUID
  - mentioned_app: str
  - mention_type: enum(explicit | inferred | potential)
  - mention_examples: List[str] (phrases from transcript that suggest relevance)
  - suggested_action: str (what should user do with this?)
  - user_accepted_suggestion: bool

TranscriptImpact:
  - impact_id: UUID
  - transcript_id: UUID
  - user_id: UUID
  - impacted_apps: List[App]
    - app: str
    - impact_type: str (what does this transcript mean for this app?)
    - impact_summary: str
  - example: "This meeting discusses moving project deadline. BizPulse should update project timeline. Client should be notified if delivery date changes."
```

**Integration Points**:
- SpendSense: Mentions of expenses, budgets, pricing
- HealthGuard: Health conditions, medical decisions, medication
- FamilyHub: Family events, relationships, decisions affecting family
- BizPulse: Project updates, client discussions, revenue implications
- MindBridge: Mental health discussions, therapy notes
- SkillForge: Learning topics discussed, skill gaps identified
- PolicyPilot: Policy discussions, coverage decisions

---

## Data Privacy & Ethical Considerations

### Audio Privacy
- All audio files encrypted at rest and in transit
- User can request file deletion after transcription (keeps transcript but deletes audio)
- Transcription data not used for model training (unless explicitly authorized)
- Clear consent before any sharing

### Sensitive Content Handling
- Medical/mental health transcripts: Marked as PHI-equivalent, extra protections
- Financial discussions: Encrypted, audit logged
- Personal information: Redaction options for names, addresses, account numbers
- Speaker identification: Only identify speakers with user authorization

### Ecosystem Linking
- Cross-app linking requires explicit user consent
- "Link this meeting to my MindBridge therapy notes?" (not automatic)
- Users can unlink anytime
- Privacy settings: What's visible across apps

---

## Data Model Summary

**Primary Tables**:
- `transcription_jobs` — Upload and transcription status
- `transcripts` — Full text and speaker identification
- `transcript_segments` — Timestamped text chunks
- `action_items` — Extracted commitments and tasks
- `themes` — Detected topics and sentiment
- `summaries` — Various summary formats
- `knowledge_base` — Facts and expertise extracted
- `cross_references` — Links to other apps

**Integration Tables**:
- `app_mentions` — What apps are mentioned in transcripts
- `knowledge_graph` — Entity relationships

---

## User Coaching Examples

### For Meeting Processing
**Scenario**: Transcript of client meeting processed.
```
"MEETING SUMMARY: Client Meeting (45 min)

ATTENDEES: John (you), Sarah (client), Mike (client)

KEY DECISIONS:
  ✓ Approved new feature scope (add user authentication)
  ✓ Moved launch date to Q3 (from June → September)

ACTION ITEMS:
  → John: Send updated proposal by Friday
  → Sarah: Get sign-off from finance department by next week
  → Mike: Prepare architecture document

CONCERNS RAISED:
  • Budget concern: Client worried about staying under $50k
    (Multiple mentions, appeared to cause tension)
  • Timeline risk: Only 6 months to deliver
    (Acceptable to Sarah, but Mike skeptical)

SENTIMENT: Overall positive, but budget concern unresolved

→ ACTION: Update BizPulse project timeline to Q3. Send proposal Friday."
```

### For Therapy Session Processing
**Scenario**: Therapist's voice-recorded session notes.
```
"SESSION ANALYSIS: 50-minute session

THEMES DETECTED:
  • Anxiety about work deadlines (continues from previous sessions)
  • Family relationship tension (new, significant)
  • Sleep disruption (3 weeks, getting worse)

PROGRESS MARKERS:
  ✓ Client successfully used grounding technique from last session
  ✓ Identified new coping strategy: exercise

HOMEWORK ASSIGNED:
  • Continue daily mood tracking
  • Practice 10-min grounding exercise 2x/day
  • Keep sleep log for next week

RISK INDICATORS: Sleep deterioration should be monitored

→ ACTION: MindBridge will remind client of exercises. Monitor sleep trends."
```

### For Lecture Processing
**Scenario**: Recording of educational lecture transcribed and analyzed.
```
"LECTURE SUMMARY: Advanced React Patterns (2 hours)

KEY CONCEPTS:
  1. Render as You Fetch pattern
  2. Suspense boundaries for async data
  3. Context API optimization
  4. Error boundaries best practices

STUDY GUIDE CREATED:
  → 3-minute recap of key points
  → 5 practice problems (solutions in SkillForge)
  → Recommended next topics to study

QUESTIONS THAT CAME UP:
  • Q: How does Suspense work with SSR?
    A: Covered at timestamp 1:23:45
  • Q: When to use Context vs Redux?
    A: Partially answered; recommend reading Redux docs for complete answer

→ ACTION: Add this as learning material in SkillForge. Quiz available."
```

---

## MVP Feature Set (Phase 1)

**Core**:
1. Audio file upload and transcription (speech-to-text)
2. Manual transcript correction interface
3. Basic summary (bullet points of key points)
4. Action item extraction (simple)
5. Speaker identification (placeholder names)
6. Timestamp linking (click segment to hear audio)
7. Plain text export of transcript

**Essential Integrations**:
- Input: File upload from user
- Output: Export transcript to other apps

**Not MVP** (Phase 2):
- Live real-time transcription
- OCR for video on-screen text
- Advanced theme analysis with sentiment curves
- Knowledge base and cross-transcript search
- Cross-app linking and ecosystem integration
- Multi-speaker identification (AI learns speakers)
- Custom summary templates

---

## Integration Architecture

### With MindBridge
- **Data Flow**: Therapy session audio → TranscribeIQ transcription → MindBridge analysis
- **Intelligence**: Transcripts feed session analysis engine, extract themes, track homework compliance
- **Example**: Therapist records session, TranscribeIQ transcribes and identifies homework assigned, MindBridge monitors if client completes homework

### With BizPulse
- **Data Flow**: Meeting recordings transcribed, action items extracted → BizPulse projects
- **Intelligence**: Identify project updates, client decisions, revenue implications
- **Example**: Client meeting transcribed, BizPulse automatically updates project scope and timeline based on decisions

### With FamilyHub
- **Data Flow**: Family meeting recordings, family discussions transcribed
- **Intelligence**: Identify decisions, conflicts, commitments
- **Example**: Family meeting about finances → extract decisions about budget → link to SpendSense planning

### With SkillForge
- **Data Flow**: Training/lecture recordings transcribed, study materials generated
- **Intelligence**: Extract key concepts, create practice problems
- **Example**: Lecture recording → transcript → study guide → quiz in SkillForge

### With DocuSense
- **Data Flow**: All transcripts classified and stored in DocuSense library
- **Intelligence**: Searchable transcript repository with cross-linking
- **Example**: Search "What did we decide about the API?" across all meeting transcripts

---

## Implementation Patterns

### Confidence Scoring
Every transcribed segment has a confidence score (0-1). Lower confidence segments are flagged for user review.

### Progressive Enhancement
1. Raw transcript provided immediately after transcription
2. Speaker identification added
3. Timestamps aligned
4. Action items extracted
5. Themes identified (if analysis enabled)
6. Cross-references suggested

### User Control
Users choose:
- Summary type (executive brief vs detailed)
- Sharing with other apps (explicitly approve each link)
- Privacy level (what data is searchable)

### Correction Loop
Users can correct transcripts. Corrections are logged and used to improve future transcription (with permission).

---

## Success Metrics

**For Users**:
- Time saved on note-taking: Meeting note generation vs manual creation
- Information recovery: "What was decided about X in that meeting?" searchability
- Action item completion: Do extracted action items increase follow-through?
- Therapy compliance: Does extracting homework improve compliance?

**For Business**:
- Transcription accuracy: % of words correctly transcribed
- Action item relevance: Are extracted action items what users actually cared about?
- Cross-app integration: % of transcripts linked to other apps
- User retention: Frequency of transcription usage

---

## Technology Stack

**Backend**: FastAPI + PostgreSQL + Redis
- Transcription: Deepgram, AssemblyAI, or Whisper API for speech-to-text
- Speaker diarization: Pyannote (open source) or commercial API
- Theme detection: LLM-powered semantic analysis (Claude)
- Action extraction: LLM + regex pattern matching
- Knowledge extraction: Named entity recognition + semantic parsing

**Frontend**: Next.js 15 + React
- Transcript viewer: Timeline-linked transcript with audio player
- Correction interface: Inline editing with highlight/underline
- Summary display: Collapsible sections (decisions, action items, themes)
- Search: Full-text search across transcript library

**Integrations**: APIs to MindBridge, BizPulse, FamilyHub, SkillForge, DocuSense

---

## Phase 2: Advanced Features

**Real-Time Transcription**:
- Live transcription during meetings/calls
- Real-time speaker identification
- Instant action item extraction

**Multi-Language Support**:
- Support transcription in 50+ languages
- Auto-detect language
- Translation (transcript to other languages)

**Video Processing**:
- Extract text visible on screen (OCR)
- Slide content recognition
- Visual context for transcription improvement

**Advanced Analytics**:
- Sentiment curve over meeting duration
- Interruption patterns (who interrupts whom?)
- Topic importance scoring (based on time spent + repetition)
- Meeting health metrics (productiveness, decisiveness)

**Integration Enhancements**:
- Auto-linking without user review (machine learning confidence-based)
- Bidirectional updates (if BizPulse project changes, update TranscribeIQ reference)
- Predictive cross-referencing (suggest likely links based on content)

