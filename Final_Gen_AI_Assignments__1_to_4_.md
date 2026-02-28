# GenAI Assignment:

**Evaluation Criteria**

We will score your submission on:

* Clarity and practicality of architecture
* Robust JSON schema design
* Prompt quality (zero-shot, reliable, minimal hallucination risk)
* Handling of ambiguity + user review flow
* Bulk generation thinking (errors, naming, report)

## Problem 1: **Proposal for “Video-to-Notes”**

We have a local folder of long videos (3–4 hours each, 200MB+). Watching them fully is slow. We need an automated way to generate a “summary package” per video: **Summary.md** + highlight clips + screenshots, all organized per video. [READ MORE ABOUT THE PROJECT](./Video-summary-platform.md)

### **Task**

Prepare a **pre-processed solution proposal** comparing  **three approaches** **:**

1. **Online/Cloud-Based (Already Available Solutions)**
2. **Build Our Own Using LLM APIs (Hybrid: local media processing + cloud LLM)**
3. **Build Fully Offline Using Open-Source Models (Local transcription + local LLM + pipeline)**

No code required. We want a **clear, practical proposal** with architecture and tradeoffs.

### Your Solution for problem 1:

## Video-to-Notes Platform Proposal
##### **Candidate:** Somya Khandelwal
---
### Introduction
The challenge involves processing a local folder of long videos (3-4 hours each, ~200MB) to generate concise summary packages readable in 5-10 minutes, without full viewing. For each video, output a folder like `output/videoname/` containing `Summary.md` (metadata, high-level summary, timestamped highlights, takeaways, asset links) and `clips/` + `screenshots/` folders with aligned assets. The system must handle batch processing for multiple videos reliably.

### Approach 1: Online/Cloud-Based Solutions
Leverage fully managed services like AssemblyAI, Google Cloud Video Intelligence, or AWS Media Insights.
- **Workflow**: Upload videos to cloud → API extracts transcripts, insights, timestamps → LLM (e.g., GPT-4 via API) generates structured summary → Download assets/clips.
- **Architecture**:
```
Local Folder 
  ↓ Upload
Cloud API (transcribe + detect scenes)
  ↓
LLM API (prompt for JSON)
  ↓ Download
Local Output Folder (Summary.md + Assets)
```
Designed for scalability; handles large files natively.

### Approach 2: Hybrid (Local Media + Cloud LLM)
Process media locally for privacy/cost, use cloud LLMs for intelligence.
- **Workflow**: FFmpeg/Whisper local for transcription/clips → Send transcript to cloud LLM (e.g., OpenAI/Anthropic) → Generate JSON → Assemble local assets.
- **Architecture**:
```
Local Folder 
  ↓ FFmpeg/Whisper
Transcript + Raw Clips/Screenshots
  ↓ Send Transcript
Cloud LLM API (JSON summary)
  ↓ Assemble
Local Output Folder
```
### Approach 3: Fully Offline Open-Source Stack
End-to-end local using Whisper, Llama/Mistral LLM, FFmpeg—no cloud dependency.
- **Workflow**: Whisper transcribes → Local LLM generates summary → FFmpeg cuts clips/screenshots.
- **Architecture**:
```
Local Folder
  ↓ Whisper (transcribe)
Transcript
  ↓ Local LLM (prompt → JSON)
Structured Data
  ↓ FFmpeg (cut clips/screenshots)
Local Output Folder
```
Ideal for sensitive data; requires GPU for speed.

## JSON Schema for Summary.md
Robust schema ensures structured, parseable output—minimal hallucination via strict prompting. 
```json
{
  "metadata": {
    "filename": "string",
    "duration": "HH:MM:SS",
    "processed_date": "YYYY-MM-DD"
  },
  "high_level_summary": "string (2-3 sentences)",
  "highlights": [
    {
      "timestamp": "HH:MM:SS",
      "description": "string",
      "screenshot": "screenshots/{filename}.png",
      "clip": "clips/{filename}.mp4"
    }
  ],
  "takeaways": ["string"]
}
```

## Prompt Quality & Ambiguity Handling
**Prompts**: Zero-shot, structured for reliability—e.g., "From this transcript, output ONLY valid JSON per schema. Use timestamps accurately. No extra text. If ambiguous, flag in 'notes' field." Chain prompts: first classify highlights, then extract.
**Ambiguity**: User review flow—generate draft Summary.md with confidence scores; UI/webhook for human edit/approve before finalizing assets. Bulk errors logged to report.json. 

## Bulk Generation Strategy
- Process folder in parallel (e.g., multiprocessing for offline/hybrid).
- Error handling: Skip failures, log to `bulk_report.json` (video, error, partial output).
- Naming: `output/{original_filename}/{assets}`—incremental for resumes.

## Comparison Table

| Criterion          | Approach 1 (Cloud) | Approach 2 (Hybrid) | Approach 3 (Offline) |
|--------------------|--------------------|---------------------|----------------------|
| **Cost**          | High (per GB/API calls) | Medium (LLM only)  | Low (one-time setup)  |
| **Latency**       | Fast (cloud infra) | Medium (local media) | Slow (local compute) |
| **Privacy**       | Low (upload data) | High (transcripts only) | Highest (all local) |
| **Scalability**   | Excellent (auto-scale) | Good (parallel local) | Limited by hardware |
| **Offline Capable**| No                | Partial            | Yes                 |
| **Ease of Setup** | Easy (APIs)       | Medium (tools)     | Hard (models/GPU)    |

## Recommendation

##### *Hybrid (Approach 2) balances cost, privacy, and practicality—leverages local FFmpeg/Whisper (free, fast for clips) with cloud LLMs for superior prompt quality. Next steps: Prototype schema/prompts, test on sample video, iterate on review flow.*


---

# Problem 2: **Zero-Shot Prompt to generate 3 LinkedIn Post**

Design a **single zero-shot prompt** that takes a user’s persona configuration + a topic and generates **3 LinkedIn post drafts** in **3 distinct styles**, each aligned to the user’s voice and constraints. The output must be structured so the app can: show 3 drafts to the user. Assume we are consuming **OpenAI API / Gemini API** with **one prompt call** (no fine-tuning). Your prompt must reliably produce valid, structured output. [READ MORE ABOUT THE PROJECT](./linkedin-automation.md)

**TASK:** Write a prompt that can work.

### Your Solution for problem 2:

## Zero-Shot Prompt to Generate 3 LinkedIn Posts
##### **Candidate:** Somya Khandelwal
---

# 1. Problem Understanding

The objective is to design a **single zero-shot prompt** that:

* Accepts a user’s persona configuration (background, tone, language style, do’s/don’ts)
* Accepts a topic (with optional context, audience, and goal)
* Generates exactly 3 LinkedIn post drafts in distinct styles
* Produces strict structured JSON output for reliable application parsing
* Maintains consistent persona alignment

The publishing workflow (approval, scheduling, and LinkedIn API posting) is handled by the application layer.
This assignment focuses specifically on prompt design for reliable draft generation.

---

# 2. Key Requirements Identified

The solution must:

* Maintain persona consistency across all drafts
* Generate 3 meaningfully different styles
* Prevent hallucination of achievements, metrics, or experience
* Avoid spammy or policy-violating content
* Produce valid, parseable JSON
* Work reliably in a single API call (zero-shot)
* Support bulk generation and basic error handling

---

# 3. High-Level Architecture (GenAI-Focused)

Although this task centers on prompt design, the system operates in two logical layers:

## 3.1 Generation Layer (LLM)

Input:

* Persona configuration
* Topic + optional context
* Audience
* Goal

Output:

* 3 structured LinkedIn drafts in strict JSON

## 3.2 Application Layer

Handles:

1. JSON validation
2. Draft storage
3. User review and approval
4. Scheduling logic
5. LinkedIn API publishing
6. Status tracking (draft / approved / scheduled / published / failed)

### Simplified Flow

1. Generate drafts via prompt
2. Validate JSON structure
3. Store drafts
4. User selects one draft
5. Send selected draft to publishing module

This keeps generation logic separate from publishing responsibilities.

---

# 4. Prompt Design Strategy

## 4.1 Zero-Shot Reliability

Since no examples are provided, reliability is achieved through:

* Explicit structural instructions
* Strict output constraints
* Negative rules (what NOT to do)
* Defined style expectations
* Clear JSON schema definition

This reduces malformed output and unpredictable behavior.

---

## 4.2 Persona Alignment

The prompt enforces:

* Strict adherence to tone and language style
* Respect for do’s and don’ts
* Prohibition of invented job titles, metrics, achievements, or case studies
* Neutral professional fallback if persona data is incomplete

If details are missing, the model must remain general rather than fabricate information.

---

## 4.3 Style Variation Strategy

The three required styles are clearly defined:

* **Concise Insight**
  Direct, focused viewpoint with minimal storytelling

* **Story-Based**
  Narrative, reflective, professional tone

* **Actionable Checklist**
  Structured, practical steps or insights

All posts must:

* Cover the same topic
* Preserve persona voice
* Differ clearly in structure and flow
* Remain under 3000 characters

---

## 4.4 JSON Robustness

To ensure safe API integration:

* Output must be valid JSON only
* No markdown
* No commentary
* No trailing commas
* No additional fields
* `character_count` must exactly match the length of the `text` field

This ensures easier parsing in backend systems and consistent validation.

---

# 5. Final Zero-Shot Prompt

```
You are a professional LinkedIn content generator specializing in persona-aligned posts.

USER PERSONA CONFIGURATION:
{persona_json}

TOPIC INPUT:
- Topic: {topic}
- Optional Context: {context}
- Target Audience: {audience}
- Goal: {goal}

REQUIREMENTS:

1. STRICTLY maintain persona alignment (tone, language style, do's/don'ts).
2. NEVER invent achievements, job titles, metrics, years of experience, or case studies.
3. If information is missing, use neutral professional tone and remain general. Do NOT fabricate.
4. Generate EXACTLY 3 posts in these styles:
   - "Concise Insight"
   - "Story-Based"
   - "Actionable Checklist"
5. Each post must:
   - Be LinkedIn-ready
   - Be under 3000 characters
   - Include 2–4 concise, relevant hashtags at the end
   - Hashtags must relate directly to topic or industry
   - Do NOT repeat identical hashtags across all posts
   - End with a clear CTA aligned with {goal}
   - Avoid spammy or engagement-bait language
   - Maintain professional tone

OUTPUT RULES:

- Return ONLY valid JSON.
- Do NOT use markdown.
- Do NOT wrap output in code blocks.
- Do NOT include commentary before or after JSON.
- Do NOT include trailing commas.
- character_count must exactly equal the number of characters in the "text" field.
- JSON must strictly follow the schema with no additional fields.

JSON SCHEMA:

{
  "posts": [
    {
      "style": "Concise Insight",
      "character_count": integer,
      "text": "Full post text here...",
      "hashtags": ["#example1", "#example2"]
    },
    {
      "style": "Story-Based",
      "character_count": integer,
      "text": "Full post text here...",
      "hashtags": ["#example1", "#example2"]
    },
    {
      "style": "Actionable Checklist",
      "character_count": integer,
      "text": "Full post text here...",
      "hashtags": ["#example1", "#example2"]
    }
  ]
}
```

---

# 6. Ambiguity Handling Strategy

To improve robustness:

* Missing persona data → Default to neutral professional tone
* Ambiguous topic → Create broadly relevant content aligned to goal
* Minimal context → Expand using general professional reasoning without unverifiable specifics
* Style overlap risk → Enforce structural difference between formats

---

# 7. User Review Flow

1. Drafts are generated and validated
2. User is shown all 3 drafts
3. User selects one draft
4. Only approved draft is sent to publishing module

This ensures explicit approval before publication.

---

# 8. Bulk Generation & Basic Error Handling

Although this prompt handles one topic per call, it can support bulk workflows.

For multiple topics:

* Assign unique `generation_id` per request
* Store output against persona + topic + timestamp
* Validate each response independently

After receiving output:

1. Parse JSON
2. Confirm exactly 3 posts exist
3. Validate required fields
4. Verify `character_count` accuracy

If parsing fails:

* Trigger one optional retry attempt
* If the second attempt fails, log the failure for review

This approach supports reliability without overcomplicating the system.

---

## Problem 3: **Smart DOCX Template → Bulk DOCX/PDF Generator (Proposal + Prompt)**

Users have many Word documents that act like templates (offer letters, certificates, invoices, contracts). They repeatedly change only a few fields (name, date, amount, address, role, etc.). Doing this manually is slow and error-prone, especially in bulk. [READ MORE ABOUT THE PROJECT](./docs-template-output-generation.md)

We want a system that:

1. Converts an uploaded **DOCX** into a reusable **template** by identifying editable fields.
2. Supports **single generation** (form-fill → DOCX/PDF download).
3. Supports **bulk generation** via **Excel/Google Sheet** rows.

### **Task (No coding)**

Submit a **proposal** for building this system using GenAI (OpenAI/Gemini) for “template field detection” and “field schema generation”. We want a practical design, not code.

### Your Solution for problem 3:

## Smart DOCX Template → Bulk DOCX/PDF Generator
## GenAI-Based Proposal (Template Field Detection + Schema Generation)
##### **Candidate:** Somya Khandelwal
---

# 1. Introduction

Many organizations use Word documents (offer letters, invoices, certificates, contracts) as templates where only a few fields change repeatedly (name, date, amount, role, address, etc.). Manual editing becomes slow, error-prone, and inefficient — especially when generating documents in bulk.

This proposal describes a practical system that:

* Converts a DOCX file into a reusable template
* Uses GenAI for intelligent field detection and schema generation
* Supports single document generation via form
* Supports bulk generation via Excel/Google Sheet
* Produces structured output files and a clean generation report

The design focuses on reliability, formatting preservation, minimal hallucination risk, and scalable bulk processing.

---

# 2. System Architecture (Clear & Practical Design)

The system separates deterministic logic from GenAI usage to ensure reliability.

## 2.1 High-Level Components

### 1. Document Ingestion Layer

* User uploads DOCX file.
* System extracts:

  * Raw text
  * Structured elements (tables, headers, footers)
  * Paragraph segmentation
* No rewriting occurs at this stage.

---

### 2. GenAI Field Detection Engine

LLM is used only for:

* Identifying likely editable fields
* Suggesting field types
* Generating a structured field schema

The LLM does NOT:

* Modify formatting
* Rewrite the document
* Generate final documents

---

### 3. Template Schema Storage

* Generated schema is stored as structured JSON.
* Drives:
  * Form UI generation
  * Excel column template
  * Validation rules
  * File naming logic

---

### 4. Document Generation Engine (Deterministic)

* Replaces placeholders at XML level
* Preserves:
  * Tables
  * Headers/footers
  * Logos
  * Signatures
* Converts DOCX → PDF
* Handles batch generation

---

### 5. Bulk Processing Engine

* Row-by-row processing
* Independent validation
* Error isolation
* ZIP bundling + summary report

---

## Why This Architecture Is Practical

* LLM is used only for structured analysis.
* Document rendering is deterministic.
* Formatting is preserved.
* Bulk failures do not break entire jobs.
* Human review reduces error risk.

---

# 3. GenAI Role in the System

GenAI is used in two controlled phases:

### A) Editable Field Detection

Extract fields that are likely to change between document instances.

Examples:
* Candidate Name
* Joining Date
* Salary
* Address
* ID numbers

---

### B) Field Schema Generation

Convert detected fields into a structured JSON schema that defines:

* Field ID
* Field type
* Required/optional status
* Validation rules
* Formatting rules
* File naming pattern

---

# 4. JSON Schema Design (Robust and Production-Ready)

Each template generates a structured schema like:

```json
{
  "template_name": "Offer Letter",
  "version": 1,
  "fields": [
    {
      "field_id": "candidate_name",
      "label": "Candidate Name",
      "type": "text",
      "required": true,
      "validation": {
        "min_length": 2,
        "max_length": 100
      }
    },
    {
      "field_id": "joining_date",
      "label": "Joining Date",
      "type": "date",
      "required": true,
      "format": "DD-MM-YYYY"
    },
    {
      "field_id": "salary_amount",
      "label": "Salary",
      "type": "currency",
      "required": true,
      "currency": "INR",
      "validation": {
        "min": 0
      }
    }
  ],
  "file_naming_pattern": "{candidate_name}_{template_name}_{joining_date}"
}
```

The schema supports optional blocks using conditional placeholders (e.g., render section only if a boolean field is true).

---

## Why This Schema Is Strong

* Strict typing (text, number, date, currency)
* Validation-ready
* Bulk-compatible
* Supports file naming logic
* Easily extensible
* UI auto-generation ready

---

# 5. Prompt Design (Reliable, Zero-Shot, Low Hallucination Risk)

## 5.1 Field Detection Prompt

**System Instruction:**

You are a document structure analyzer. Do not rewrite content. Do not invent fields.

**Prompt:**

> Analyze the following document content.
> Identify fields that are likely to change between document instances.
>
> Rules:
>
> * Extract only variable fields (name, date, amount, ID, address, etc.).
> * Do not invent new information.
> * Do not rewrite the document.
> * Return JSON only.
> * For each field include:
>
>   * field_label
>   * suggested_field_id (snake_case)
>   * type (text | number | date | currency | email | phone | optional_block)
>   * confidence (0–1)

---

### Why This Prompt Is Reliable

* Constrained classification task
* JSON-only output
* Explicit no-invention instruction
* No generative rewriting
* Type restrictions reduce hallucination

---

# 6. Handling Ambiguity & User Review Flow

Ambiguity is expected in template detection.

## 6.1 Confidence-Based Review

Each detected field includes a confidence score.

UI behavior:

* > 0.8 → Auto-selected
* 0.5–0.8 → Suggested
* < 0.5 → Hidden under review

---

## 6.2 Human-in-the-Loop

User can:

* Add missing fields
* Remove incorrect suggestions
* Change field types
* Mark fields as optional

Final schema is saved only after confirmation.

---

# 7. Single Document Generation Flow

1. User selects saved template.
2. System generates dynamic form from schema.
3. User fills values.
4. Validation is applied.
5. Document is generated.
6. User downloads:
   * DOCX
   * PDF

All formatting is preserved.

---

# 8. Bulk Generation Design (Strong Error Handling)

## 8.1 Spreadsheet Template Generation

System auto-generates Excel template:

| candidate_name | joining_date | salary_amount |

Each column matches schema field_id.

The system can support Google Sheets integration via secure OAuth-based read access, using the same validation pipeline as Excel uploads.

---

## 8.2 Row-Level Validation

Each row validated independently:

Checks include:

* Missing required fields
* Invalid date formats
* Currency below minimum
* Invalid type

---

## 8.3 Failure Handling

* Entire job does NOT fail.
* Each row processed independently.
* Failed rows logged with reason.

---

## 8.4 Generation Report Example

```json
{
  "job_id": "BULK_2026_02_28_01",
  "total_rows": 250,
  "successful": 242,
  "failed": 8
}
```

Report is downloadable as CSV.

---

## 8.5 File Naming Strategy

Pattern defined in schema:

```
{candidate_name}_{template_name}_{joining_date}.pdf
```

Rules:

* Remove special characters
* Enforce max length
* Add row_number fallback if duplicate

---

# 9. Formatting Preservation Strategy

Formatting must remain unchanged.

Approach:

* Insert structured placeholders (e.g., {{candidate_name}})
* Replace fields at DOCX XML level
* Do not regenerate document using LLM

This ensures:

* Tables remain intact
* Headers/footers preserved
* Logos and signatures unchanged

---

# 10. Security Considerations

* Secure file upload
* Temporary storage with auto-cleanup
* Encrypted storage
* Limited OAuth access for sheet reading
* No training on user documents

---

# 11. Alignment with Evaluation Criteria

### Clarity and Practicality of Architecture

* Clear separation of LLM and deterministic logic
* Human review stage
* Scalable bulk processing

### Robust JSON Schema Design

* Strong typing
* Validation support
* File naming control
* Optional block support

### Prompt Quality

* Zero-shot
* Constrained output
* JSON-only
* Hallucination minimized

### Handling of Ambiguity

* Confidence scoring
* Manual review
* Editable schema

### Bulk Generation Thinking

* Row isolation
* Error reporting
* ZIP bundling
* Predictable naming

---

# Conclusion

This proposal presents a structured and practical GenAI-powered system that:

* Converts DOCX files into reusable templates
* Uses LLM safely for field detection and schema generation
* Supports single and bulk document generation
* Preserves formatting
* Handles ambiguity with human-in-the-loop validation
* Produces clean and reliable output reports

The system balances GenAI intelligence with deterministic document processing to ensure reliability and scalability.

---

## Problem 4: Architecture Proposal for 5-Min Character Video Series Generator

We want to build a system that helps a user create a short video series (around **5 minutes per episode**) using predefined characters. The user defines characters (image + personality) and relationships once, then provides a short story/situation for an episode. The system outputs a complete episode package and optionally a final video. [READ MORE ABOUT THE PROJECT](./char-based-video-generation.md)

### **Task**

Create a **small, clear architecture proposal** (no code, no prompts) describing how you would design and build this system.

### Your Solution for problem 4:

## Architecture Proposal for 5-Min Character Video Series Generator
##### **Candidate:** Somya Khandelwal
---

# 1. Objective

Design a system that allows users to:

* Define characters and relationships once (Series Bible)
* Generate multiple 5-minute episodes using short story prompts
* Maintain character consistency across episodes
* Produce a structured episode package and optionally a rendered video
* Support iteration and bulk generation

The system must minimize hallucination, enforce canon rules, and control episode duration.

---

# 2. High-Level Architecture

The system is divided into:

1. Persistent Canon Layer (Series Bible)
2. Episode Generation Pipeline
3. Validation & Control Layer
4. Asset Planning & Media Generation
5. User Review & Iteration Layer

---

## System Flow

```mermaid
flowchart TD
    A[User Episode Input] --> B[Canon Context Builder]
    B --> C[Structured Context Object]
    C --> D[LLM Script Generator]
    D --> E[Consistency & Duration Validator]
    E --> F[Asset Planner]
    F --> G[Media Generation Services]
    G --> H[Episode Package / Final Video]
```

This separation ensures clarity and controllability.

---

# 3. Data Architecture

The system operates on two main structured objects:

* SeriesBible (persistent canonical data)
* EpisodePackage (generated per episode)

---

## 3.1 Series Bible Schema

The Series Bible defines the long-term canon.

```json
{
  "series_id": "uuid",
  "world_rules": {
    "genre": "string",
    "tone": "string",
    "setting_description": "string"
  },
  "characters": [
    {
      "character_id": "uuid",
      "name": "string",
      "reference_image_url": "string",
      "personality_traits": ["string"],
      "speaking_style": "string",
      "behavior_rules": ["string"],
      "visual_consistency": {
        "age": "number",
        "clothing_signature": "string",
        "color_palette": ["string"]
      },
      "voice_profile": {
        "voice_id": "string"
      }
    }
  ],
  "relationships": [
    {
      "character_a": "uuid",
      "character_b": "uuid",
      "relationship_type": "friend | rival | parent | mentor",
      "dynamic_rules": ["string"]
    }
  ]
}
```

This structured approach prevents free-form canon drift.

---

# 4. Canon Context Builder

## Definition

The Canon Context Builder is a deterministic pre-generation component that:

* Fetches the Series Bible
* Filters only selected characters
* Extracts relevant relationships
* Applies tone and world rules
* Constructs a structured generation context

## Purpose

* Prevents hallucinated characters
* Ensures relationship constraints
* Supports partial cast episodes
* Minimizes token usage

Output:

```json
{
  "selected_characters": [...],
  "relationship_graph": [...],
  "world_rules": {...},
  "tone_constraints": {...},
  "episode_prompt": "..."
}
```

This object is injected into the LLM system instructions.

---

# 5. Episode Generation Pipeline

## 5.1 Episode Input

```json
{
  "series_id": "uuid",
  "episode_prompt": "short situation",
  "selected_characters": ["uuid"],
  "tone": "comedy",
  "target_duration_seconds": 300,
  "dialogue_ratio": 0.8,
  "aspect_ratio": "9:16"
}
```

---

## 5.2 Script Generation (LLM Stage 1)

The LLM generates a structured script only — not visuals.

```json
{
  "episode_id": "uuid",
  "estimated_duration_seconds": 295,
  "scenes": [
    {
      "scene_id": 1,
      "duration_seconds": 45,
      "location": "string",
      "characters_present": ["uuid"],
      "objective": "string",
      "dialogues": [
        {
          "character_id": "uuid",
          "line": "string",
          "emotion": "string"
        }
      ],
      "narration": "optional"
    }
  ]
}
```

Key controls:

* Scene-level duration allocation
* Explicit character IDs
* Structured emotional tagging
* No undefined characters allowed

---

# 6. Consistency & Duration Validator

After generation, a validation layer checks:

1. Only selected characters are used
2. Relationship rules are respected
3. Personality constraints are followed
4. Total duration within ±5%
5. Tone alignment

If issues are detected:

* Automatic repair attempt
* Or structured feedback for user review

---

# 7. Asset Planning (LLM Stage 2)

Once script is validated, an Asset Planner generates:

* Scene-level visual prompts
* Character pose/expression prompts
* Voice line extraction
* Music cues

```json
{
  "visual_assets": [...],
  "audio_assets": [...],
  "music_cues": [...]
}
```

This separates narrative logic from media generation.

---

# 8. Media Generation Layer

Independent services handle:

* Image generation (reference conditioning for consistency)
* Voice synthesis (voice_id locked per character)
* Background music selection
* Timeline-based video assembly

Character consistency ensured via:

* Reused reference embeddings
* Locked seed values
* Voice profile persistence

---

# 9. User Review & Iteration Flow

Users can:

* Edit script before rendering
* Regenerate a specific scene
* Swap characters
* Adjust tone
* Lock approved scenes

Episodes are versioned:

```
Series
 ├── Episode_01_v1
 ├── Episode_01_v2
 └── Episode_02_v1
```

This supports controlled iteration without full regeneration.

---

# 10. Prompt Quality Strategy (System-Level Stubs)

## Script Generation System Role

* Use only provided characters.
* Respect relationship_graph strictly.
* Do not introduce new entities.
* Allocate duration per scene.
* Target total duration: X seconds.
* Output strictly in defined JSON schema.

## Asset Planning System Role

* Use validated script as single source of truth.
* Generate prompts consistent with character visual_consistency.
* Do not alter dialogue text.
* Output structured asset plan only.

This structured prompting reduces hallucination risk.

---

# 11. Bulk Generation Design

## Batch Schema

```json
{
  "batch_id": "uuid",
  "episodes": [
    { "episode_prompt": "...", "selected_characters": [...] }
  ],
  "status": "queued | running | completed | failed"
}
```

## Bulk Processing Strategy

* Each episode processed independently
* Worker queue architecture
* Partial failures allowed
* Per-episode retry logic
* Batch summary report generated

## Bulk Report Example

```json
{
  "total": 10,
  "success": 8,
  "failed": 2,
  "errors": [
    {
      "episode_id": "uuid",
      "error_stage": "script_generation",
      "reason": "relationship constraint violation"
    }
  ]
}
```

Naming convention:

```
SeriesName_Ep03_v2_9x16.mp4
```

---

# 12. How This Meets Evaluation Criteria

### Clarity & Practicality

* Clear component separation
* Defined generation stages
* Validation and iteration included

### Robust JSON Schema

* Strict structured outputs
* Character ID enforcement
* Scene-level duration control
* Versioning support

### Prompt Quality

* Canon Context Builder reduces hallucination
* Multi-stage generation
* Schema-locked outputs
* Explicit guardrails

### Handling Ambiguity

* Structured user review
* Scene-level regeneration
* Tone and duration adjustment

### Bulk Generation Thinking

* Worker isolation
* Partial failure handling
* Batch reporting
* Naming strategy
* Retry logic

---

# Conclusion

This architecture separates canon management, structured LLM generation, validation, and media rendering into controlled stages.

By enforcing structured schemas, deterministic canon retrieval, and validation checks, the system maintains character consistency across episodes while allowing scalable, repeatable generation of 5-minute video content.

---
