---
name: invite-candidates
description: Use when the user wants to add candidates to Paircraft, invite one or more candidates to an assessment, email an interview link, check invitation status, follow up, or revoke an invitation.
---

# Invite candidates

Follow `paircraft-basics`. An invitation is a private interview link for one candidate and one assessment, valid for seven days.

## Prepare

1. Call `get_workspace` for the plan and interview credits. If the workspace can't invite, say so and give the billing link.
2. Find the saved assessment, or a starter from `list_assessment_options`. If more than one could match, ask.
3. Call `search_candidates` by email, or name, to avoid duplicates. If there's no match, call `create_candidate` with the details the user gave. Never guess an email.

## Confirm, then invite

Show the candidate's name and email, the assessment, and whether Paircraft will email the link (`send_email`) or the user will share it. Wait for a clear yes, then call `invite_candidate` and report the result and link.

For several candidates, show one table (name, email, assessment, email or link), get one yes, then invite one at a time and report each result. Stop on plan, credit or daily-limit errors; don't retry them.

## Follow up

`list_interviews` shows who was invited, started, submitted or is ready for review. `get_candidate` shows one person's history. Don't email a candidate again unless the user asks.

## Revoke

`revoke_invitation` stops a link permanently. Confirm the candidate, assessment and interview first. To replace a link, revoke it and invite again.

Candidate details corrected with `update_candidate` apply to future invitations only. Invitations and scores don't change a candidate's hiring status.
