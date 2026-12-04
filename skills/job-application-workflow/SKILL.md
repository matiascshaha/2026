---
name: job-application-workflow
description: Generate tailored resume, cover letter, and optional application answers inside this repository's `jobs/<company_slug>/` workflow. Use when the user wants to create or update a job application package from `context/` source docs plus `intake/job_description.txt`, or when they ask how to run this repo's application process step by step.
---

# Job Application Workflow

Use this skill when working in this repository to produce role-specific application materials.

## Retrieve canonical context

Before generating, use `python3 scripts/agent.py index` and `search --query "topic"`
from the repo root to find source-linked evidence. Retrieve full relevant records
with `read --id <id>`, and read the tone/quality documents in full. The helper is
read-only and uses no model/API. See `docs/agent-workflow.md` for output contracts.
Keep new private context exports under ignored `.private/`; the repo is public.
Follow `CONTRIBUTING.md` for tooling or owner-confirmed context changes, tests, and
any authorized draft PR. Neither retrieval nor generation permits submission.

You authorize uploading your prepared résumé to an official employer or application site for jobs you’ve approved in this workflow, without asking again just for the upload. This doesn’t authorize public sharing, invented answers or bypassing site requirements. Scheduled searches remain preparation-only until you change that.

## Core Workflow

1. Read `AGENTS.md` first.
2. Confirm the required source files exist in `context/`:
   - `master_brag_sheet.md`
   - `resume_base.md`
   - `preferences.md`
   - `resume_quality_guide.md`
   - `profile_links.md`
3. Read the supplied job description or the ignored local `intake/job_description.txt`.
4. If the user wants application answers, also read `intake/application_questions.txt`.
5. Create or update the company workspace under `jobs/<company_slug>/`.
6. Generate:
   - `<company_slug>_resume.md`
   - `<company_slug>_cover_letter.md`
7. Generate `<company_slug>_application_answers.md` only when requested or when application questions are clearly part of the task.
8. Generate and keep both PDF outputs in addition to the markdown files:
   - `pdf/<company_slug>_resume.pdf`
   - `pdf/<company_slug>_cover_letter.pdf`

## Company Workspace Rules

- Use the employer name from the job description to derive `<company_slug>`.
- Use lowercase and underscores for the slug.
- Keep the job-specific files under `jobs/<company_slug>/`.
- Keep shared source-of-truth files in `context/`; do not duplicate or rewrite them unless the user asks.

Expected job workspace outputs:

- `jobs/<company_slug>/job_description.txt`
- `jobs/<company_slug>/<company_slug>_resume.md`
- `jobs/<company_slug>/<company_slug>_cover_letter.md`
- `jobs/<company_slug>/<company_slug>_application_answers.md` (optional)
- `jobs/<company_slug>/pdf/<company_slug>_resume.pdf`
- `jobs/<company_slug>/pdf/<company_slug>_cover_letter.pdf`

## Content Rules

- Use `master_brag_sheet.md` as the evidence source.
- Use `resume_base.md` as the factual scaffold only.
- Follow `preferences.md` and `resume_quality_guide.md`.
- Do not invent experience, metrics, leadership, or scope.
- Prioritize the strongest evidence for the target role.
- Keep personal projects separate from company experience.
- Keep the resume and cover letter concise enough to target one page each when exported.

## Generation Guidance

- Start by compacting the job description into a short mental summary of role needs, stack, seniority, domain, and differentiators.
- Match the highest-signal brag entries to those needs before writing.
- Prefer specific builder/infrastructure/tooling language over generic QA wording when the role is engineering-leaning.
- For AI or platform roles, prioritize agentic tooling, internal workflows, context systems, infrastructure, and cross-functional enablement.
- For QA/SDET roles, prioritize bug isolation, structured testing, automation coverage, CI, and verification loops.

## Repo Execution Guidance

Preferred path when the shell tooling works:

- Run `./scripts/prepare_application.sh --company <company> --job-description ./intake/job_description.txt`
- Optionally run `./scripts/generate_application_answers.sh --company <company_slug> --overwrite`
- Run `./scripts/export_pdfs.sh --company <company_slug>` after generating the markdown outputs so both PDFs are created

Fallback path when the Bash-oriented scripts do not work, especially on Windows:

- Create `jobs/<company_slug>/` manually
- Copy `intake/job_description.txt` into `jobs/<company_slug>/job_description.txt`
- Write the markdown outputs directly into that folder
- Generate both PDFs with an available local PDF generation path rather than blocking on the repo scripts

## Answering "How Do I Use This Repo?"

When the user asks for step-by-step usage, give the short practical flow:

1. Fill in or maintain the source docs in `context/`
2. Paste a new role into `intake/job_description.txt`
3. Optionally add application questions to `intake/application_questions.txt`
4. Prepare `jobs/<company_slug>/`
5. Generate the resume and cover letter from `AGENTS.md`
6. Optionally generate application answers
7. Export resume and cover letter PDFs while keeping the markdown files

## Completion Standard

The task is not complete until the markdown outputs and both PDFs exist in the correct company workspace with company-based filenames, unless the user explicitly waives PDF generation.
