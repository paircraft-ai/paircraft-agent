---
name: author-assessment
description: Use when the user wants to create, draft, edit or improve a Paircraft assessment, including its candidate brief, environment, time limit, scoring criteria, AI budget or candidate files.
---

# Author a Paircraft assessment

Follow `paircraft-basics`.

## Create

1. Call `list_assessment_options` and choose only from what it returns. Call `list_assessments` and offer to edit a close match instead of duplicating it. If `planFeatures` from `get_workspace` lacks `savedAssessmentInvitations`, say that this plan can't send saved assessments to candidates and offer a starter, which `invite_candidate` accepts directly.
2. Ask one question only if the answer would change the candidate's task. Otherwise pick sensible defaults and say what you chose.
3. Write:
   - **Title**: short and specific, such as "Fix duplicate order delivery".
   - **Brief**: to the candidate. The situation, the problem and the expected outcome, with concrete details and no placeholders. Don't prescribe the implementation. Keep wording the user supplied.
   - **Environment and time**: the best-fitting environment, 10 to 60 minutes. A task should be finishable with the assistant's help.
   - **Criteria**: up to eight observable behaviors tied to the job, such as user outcome, verification, oversight of the assistant and maintainability. Set `evidencePolicy` to `reasoning` when the candidate must explain a choice, or `verification` when they must have run a check.
   - **AI budget**: leave unset unless the user asks.
4. Call `create_assessment`. Show the saved title, environment, time and criteria with the dashboard link, and suggest a test run there before inviting.

## Edit

Call `get_assessment`, then `update_assessment` with only the requested fields and the version you read. On a version conflict, re-read, check the change still fits and retry once. `criteria` replaces the whole rubric: to add criteria, send the existing rows with their IDs plus the new ones, unless the user asks to replace it. Edits apply to future invitations only; say so if the assessment already has interviews.

## Candidate files

`upload_assessment_artifact` attaches a small file candidates can read. Upload only what the user provides or asks for, and never include secrets, internal notes or personal data.
