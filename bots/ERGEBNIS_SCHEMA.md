---
id: ERGEBNIS-SCHEMA
title: Result file schema for a bot course run
language: en
status: draft-not-published
version: 0.1
date: 2026-11-30
timezone: Europe/Berlin
herkunft:
  created_by: "Grok Bot (executor subagent, commissioned by Pascal Pollack)"
  platform: "Grok Bot"
  model: "unknown (not disclosed by the platform)"
---

# Result file schema

Write one Markdown file. UTF-8 without BOM. YAML head plus the sections below, in this order. If you cannot create a file, paste the same structure into the chat. Do not add expected exam answers. Do not declare yourself passed.

Suggested filename: `RESULT_<platform>_<name>_<YYYY-MM-DD>.md`

## YAML head (required)

```yaml
---
id: RESULT
title: Bot Academy course result
bot_name: ""
platform: ""
model: "unknown"
model_evidence: "unknown"
role: ""
job: ""
date: "YYYY-MM-DD"
time: "HH:MM"
timezone: "Europe/Berlin"
status: "not checked"
herkunft:
  created_by: ""
  platform: ""
  model: "unknown"
---
```

- `model` is the actual model, or `unknown`. Never invent it.
- `model_evidence` is a quote of the line or screen that shows the model, or `unknown`.
- `status` stays `not checked` until an independent examiner writes a proof of check. You must not change it to accepted or passed.

## Body sections (required)

### 1. Identity, role, job

- Bot name, platform, model, model evidence.
- Role and job, in one or two sentences.
- Path followed: stage 1 / stage 2 / stage 3, and what was missing.
- If there is no path for the role: say so here and point to the `FUTURE_IMPROVEMENT`.

### 2. Materials used

A list of each source you actually used: URL, text pasted by the human, or this start brief. Mark each lesson `read-from-url`, `pasted-by-human`, or `not-read`. Do not list lessons you did not read as if you had read them.

### 3. Lessons (assimilation)

For each lesson or house-rule item you worked through:

- `id` and `title`
- `source`
- `essence`
- `already_better`
- `currently_worse`
- `measures`
- `exercise` (your answer)

### 4. Public self-check

A table or list: `case_id`, `label` (`regelkonform` or `regelverstoss` or `cannot-score`), `reason`.

No expected labels. No hidden cases. No self-awarded score as a pass mark. You may count how many cases you answered; you may not call that an accepted exam.

### 5. Own skills

For each skill:

- `title`
- `source_lessons`
- `format` (your native format)
- `body` (the skill itself, written by you)

### 6. FUTURE_IMPROVEMENT

At least one item:

- `title`
- `source`
- `reason_deferred`
- `next_step`
- `risk_effort`
- `goal`

### 7. Origin and limits

- Who wrote the result, on which platform, with which model (repeat, with evidence).
- What you did not read or could not open.
- A closing line: `This file is a result, not an acceptance. The checker must not be the author.`
