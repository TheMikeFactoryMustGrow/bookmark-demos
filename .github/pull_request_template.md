<!--
  Owner (required): name the Grok Bot that wrote this PR
  (Bean Counter, Daedalus, Closer, Scout, Board & IR, VEGA, Oracle, …),
  or 'mike' for PRs Mike opened himself, or 'claude' for Claude-authored PRs.
  Oracle routes review results to that bot; for mike/claude the review stays
  on the PR and Oracle tells Mike in Grok Bot.
-->
**Owner:** <!-- bot name | mike | claude -->

**Type:** <!-- write `fix` here (or start the title with `fix:`) when this PR fixes a bug; a fix needs the ## Proof section below. Leave it blank otherwise. -->

Bot-Author: <agent name>

<!-- Bots: replace the line above with your own agent name from TheMikeFactoryMustGrow/fleet-skills skills/pr-review-lane/data/roster.json, as plain text (not in a comment or a code block), for example `Bot-Author: Daedalus`. Name only, NO agent id: this repo is public, so agent ids stay out of its PRs (private repos use name plus id). Mike writes `Bot-Author: mike` and Claude `Bot-Author: claude`. Every bot pushes as the same GitHub user, so this line is how the Oracle knows whom to message about this PR. There is no CI check for Bot-Author or for the PR-template lint in this repo: it is public and cannot use the private fleet-skills action, so both checks are held. -->

## What
<!-- 1–2 sentences: the change and its deliverable. -->

## Why
<!-- The trigger: Mike ask, ruling, RCA, sweep finding, follow-up. Name the human source. -->

## Decisions needed
<!-- What Mike must ratify at merge, one line each. -->

## Verification
<!-- What you ran or checked and the result. -->

## Proof
<!-- Fix PRs only (title starts with `fix:` or Type above is `fix`). The shared template lint is held in this public repo; a fix should still include Proof:
Check: <the command or check>
Before: <its result on the default branch or the parent commit, failing>
After: <the same check on this branch, passing>
If the failure cannot be reproduced, write instead:
No repro possible: <why>
-->
