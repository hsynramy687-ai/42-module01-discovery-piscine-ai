# 42-module01-discovery-piscine-ai
42 AI Fundamentals Piscine (Module 01): Fact-checking AI outputs, managing evolving project emails, and structuring raw meeting transcripts for Lumio's AUBE range launch.
# 42 AI Fundamentals Piscine — Module 01

This repository contains the deliverables for **Module 01**, focusing on validating AI-generated information, managing evolving project communications, and converting raw meeting transcripts into structured documentation.

## Context & Scenario
Working as a **Project Manager at Lumio** during the **AUBE** range launch with client **Bazar Betelgeuse**, each exercise simulates real-world operational bottlenecks where initial assumptions or early decisions change over time.

## Exercises Overview

### `ex00/` — The Trap
- **Objective:** Audit an AI-generated answer (`ai_answer.md`) against the official benefits portal (`index.html`) to catch inaccuracies and hallucinations while identifying applicable benefits.
- **Deliverables:**
  - `errors.txt` — Documents the three AI errors (`Young Traveller Grant` eligibility/age limits, `Large Family Bonus` child count/age conditions, and the non-existent `"Family Mobility"` tax credit) alongside verified portal references (`§2`, `§3`, and non-existent entry).
  - `benefits.txt` — Summarizes relevant benefits (`Work Mobility Pass`, `Towel Grant`, `Moving costs deduction`, and `Employer contribution`) with organisations, conditions, and portal sections (`§1`, `§4`, `§5`, `§6`).

### `ex01/` — The Inbox
- **Objective:** Process a 20-message email thread after returning from three days off, tracking reversed decisions, updated timelines, and active next steps.
- **Deliverables:**
  - `actions.txt` — Table of active tasks, owners, and deadlines after filtering out superseded items (such as backup glass supplier search and copper 3D renders).
  - `replies.txt` — Tailored responses to Helena Brandt (reassuring and realistic on quantities/launch timing), Marek Nowak (concise status update within 5 lines), and Sofia Reyes (clear guidance on packaging timelines and sign-off).

### `ex02/` — The Meeting
- **Objective:** Clean up an unpunctuated automatic meeting transcript with speaker labels and transcription errors, capturing only final decisions, action items, and unresolved points.
- **Deliverables:**
  - `minutes.txt` — Structured meeting minutes covering date, participants, final decisions (e.g., €79 retail price, 14-day photo shoot, €12,000 ad budget pending finance approval), an action table (`What`, `Who`, `By when`), and open issues (influencer compensation strategy).
