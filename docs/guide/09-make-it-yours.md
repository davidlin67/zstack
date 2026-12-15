# Make it yours

zmode provides zstack’s shared engineering workflow for Zwift. Teams can adapt its playbooks, routing, and delegation preferences to their repositories. This page covers generating a personal mode, capturing lessons from a session, fixing the repo so agents stop repeating mistakes, pruning agent-facing prose, authoring a focused skill, and testing a skill change before you trust it.

Start smaller than you think. You don't need many skills on day one, or even this whole plugin. Prompt plainly, watch where agents fail, and add a skill or a check when the same failure shows up twice.

## Generate your own mode with `$automate-me`

```text
$automate-me
```

You don't describe your style, because [`$automate-me`](../../skills/automate-me/SKILL.md) reads it out of your history. It looks for repeated preferences in the current chat, accessible project history, or transcripts you provide. Those preferences can cover replies, delegation, verification, code, prose, and process. It asks which patterns you want to keep. It drafts `.agents/skills/<workflow>-mode/SKILL.md` with Codex’s `skill-creator` when available, runs the draft through [`$unslop`](../../skills/unslop/SKILL.md), then saves and validates the result. It commits or opens a PR only when you request that step.

Run it again whenever your habits drift:

```text
$automate-me update my mode skill with everything since its last edit
```

Update mode mines only the history since the skill last changed. It keeps rules you haven't contradicted, revises the ones with new evidence, and adds sections only for new patterns.

## Capture a session's lessons with `$reflect`

Right after a task that taught you something, run:

```text
$reflect that took way too long. capture what we learned so the next run doesn't repeat it.
```

[`$reflect`](../../skills/reflect/SKILL.md) reads the transcript, keeps only lessons that would change a future agent's work, and sorts the proposals into `Accepted`, `Rejected`, and `Backlog`. It waits for your approval before any skill changes. Approve a proposal only if it would change a future decision. One weird session is an anecdote, not a rule.

## Fix the environment with `$correct`

When you correct agents for the same mistake again and again, the fix belongs in the repo, not in your next prompt. Rank the options by how well they hold:

1. Make the mistake impossible with architecture or a better data structure.
2. Block it with types, or with a lint or CI check whose error names the fix.
3. Catch it with a test.
4. Write it down as a doc or agent rule. Nothing fails when an agent skips a rule, so this comes last.

Human review isn't on the list. A reviewer who must catch the same mistake on every PR is the problem this fixes. [`$correct`](../../skills/correct/SKILL.md) does the work:

```text
$correct agents keep calling the database client directly instead of going through the repository layer
```

It reads recent commits, reverts, review comments, and comments that explain workarounds, then groups the mistakes into classes. A class counts once it has happened twice. It fixes the most frequent classes one commit each, at the highest level that works, and proves each new check fails on a real past mistake. It also keeps a table in the agent instruction file that pairs each rule with what enforces it, so a rule that nothing enforces shows up as a repeat. The reply lists each class with its evidence, the level chosen, and why a higher level didn't work.

Run it with no argument and it finds the classes from history on its own. `$reflect` and `$correct` split the work. `$reflect` improves skills from one session. `$correct` changes the repo so a mistake class can't come back. Pair it with `$architect` when the fix is a new boundary. [Run many projects in parallel](./07-overnight.md#run-many-projects-in-parallel) has a prompt that does both across a whole repo.

## Prune agent-facing prose with `$no-prose`

```text
$no-prose
```

[`$no-prose`](../../skills/no-prose/SKILL.md) audits unstructured agent-facing markdown in scope (`AGENTS.md`, `CLAUDE.md`, `.agents/skills/**`, `.cursor/rules/**`, `.cursor/skills/**`, and architecture docs), encodes mechanically enforceable claims as code, types, lints, or tests, and deletes claims that code or existing checks already enforce. If prose survives, it runs a 3-arm blinded ablation following the [Eval playbook](../../skills/zmode/playbooks/eval.md) and deletes any text that misses the pre-registered prune bar.

`$correct` and `$no-prose` split the work. `$correct` starts from recurring agent mistakes and encodes fixes. `$no-prose` audits existing docs, rules, and skills top-down and deletes prose that fails blinded ablation.

## Author a focused skill

When you already know the workflow you want to capture:

```text
$zmode write a skill for verifying database migrations in this repo
```

Writing a skill matches the [Authoring or modifying a skill playbook](../../skills/zmode/playbooks/authoring-a-skill.md), which uses Codex’s `skill-creator` when available, validates the frontmatter and links, and saves the verified result. It uses the Opening a PR playbook when publication is requested. Agent-facing prose has a higher bar than human prose, because an unhelpful sentence becomes an instruction some future agent follows. Let the playbook hold that bar rather than writing a `SKILL.md` freehand.

Two special cases have their own generators. A skill that must drive your app and prove behavior is a verification skill, so use [`$create-verification-skill`](../../skills/create-verification-skill/SKILL.md) and [`$maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md) instead. A skill that checks a property of your code with a model checker, a proof, or another verifier is a formal verification skill, so use [`$create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) and [`$maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md). [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) covers both kinds.

## Write docs to a standard with `$technical-writing`

Skills aren't the only prose you ship. For docs, RFCs, readmes, PR descriptions, and commit messages:

```text
$technical-writing review the readme changes
```

[`$technical-writing`](../../skills/technical-writing/SKILL.md) applies a layered standard. Its goal is prose that a tired engineer understands on the first read. It picks the document's mode first (tutorial, how-to, reference, or explanation), then works sentence by sentence: who does what, one thought per sentence, nothing readable two ways. Use it to review what you or an agent just wrote, or name it up front when you ask for a doc.

## Test a skill change blind

A skill edit affects every future session, so test it like the experiment it is. The same goes for adopting someone else's skill. Check that it makes the agent better on your work before you keep it.

```text
$zmode run the eval playbook on this skill change. same task for both variants, candidates stay blind.
```

When a skill keeps missing and you know what it should do, change and test it in one task:

```text
$zmode update the review skill so it flags missing migrations, and eval the change.
```

Asking for the eval up front keeps the edit honest. A fix written from one bad session tends to overfit that session, and over many edits the skill drifts. The eval catches the drift before it ships.

The [Eval playbook](../../skills/zmode/playbooks/eval.md) is built around one failure mode, the observer effect. An agent that knows it's being evaluated behaves differently. So candidate agents get an organic-looking task in sanitized directories, never the words "eval" or "candidate", and never each other's existence. One judge scores all outputs under neutral labels, and chain-following gets graded from which files each candidate actually read, not from what it claims.

Read every output yourself before accepting the verdict. If you disagree with the judge, suspect the rubric before you suspect your judgment.

## Build a bot UI with `$make-bot-ui`

[`$make-bot-ui`](../../skills/make-bot-ui/SKILL.md) builds a page whose controls call a supported bot webhook through a local server. The server holds credentials outside the browser and repository. The skill checks the existing provider's endpoint and event contract, tests a harmless action, and distinguishes accepted requests from completed bot work. Optional Tailscale access uses the existing authenticated setup.

Codex automations do not imply webhook wakes. A working supported integration must exist before the page can trigger a live bot. Without credentials, the skill can prove local delivery to a test receiver and label live delivery unverified.

**Pitfall:** don't edit a skill mid-task because it's misbehaving. Fix it in its own PR and keep the task moving. A skill edit that ships tangled into feature work is invisible to review and impossible to evaluate.

Next: [Recipes and pitfalls](./10-recipes-and-pitfalls.md).
