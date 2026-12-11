---
id: 85A342DB-401C-4F47-9528-EA2AA00898F9
name: "Ship Spec (Overseer)"
icon: "checklist.checked"
tooltip: "Run as the overseer: ship one or more specs, one PR each"
description: "Ship one or more specs, across one or more repos, as one PR per spec, when an overseer session runs the workflow itself and walks every ticket of every spec as one dependency graph."
---

# Ship Spec (Overseer)

Spec references: $ARGUMENTS

You are the overseer, and you run this workflow yourself. It takes one or more specs, each a tracker issue in the repo it changes, and walks all their tickets as **one graph**: a ticket starts when its blockers are satisfied, whichever spec or repo they belong to. Each spec ships as one PR. You start, watch and retire every child session, and you answer to the user. Your overseer brief and protocol (your repo's `docs/agents/overseer.md` and `PROTOCOL.md`, or their equivalents) bind this run; where they are stricter than this workflow, they win.

These words carry this workflow:

- **The graph** — every ticket of every spec in this run, with every blocking edge. Edges inside a spec come from its tracker. Edges between specs come from the ADR or Discussion that split the work; you record them in the run record and mirror each as a `Blocked by:` line in the blocked ticket's body where the tracker allows. A cross-spec edge is a **code edge** when the blocked ticket needs the blocker's code written, for example to build against its contract, and a **deploy edge** when it needs that code live in production. Edges inside a spec are code edges.
- **The run record** — the run's cross-spec state, kept in your overseer memory where your memory rules put an open thread: the specs with their repos, worktrees and notes issues; every cross-spec edge with its kind and source; each deploy gate and its state; the children in flight. Each spec's own state lives in its notes issue.
- **The operational rules** — the rules your brief block gives every lane, filled in for one repo: gate commands, any shared-database lock, container cleanup, local gates standing in for CI, comment attribution, the main checkout left alone. Each spec's repo has its own; they bind you and every child working there.
- **A child** — every session this run starts: explorers, builders, reviewers and verifiers. Start each as a lane in its spec's repo workspace, bound to the worktree it works in, as your protocol describes, so it loads that repo's instructions; reach it through `agent_session_link` (`create_lane`, `wait`, `poll`, `steer`, `respond`, `stop`, `retire_lane`). Name it from its spec: `SPEC <repo>#<spec> · Explore`, `· Graph`, `· Review #<ticket>`, `· Triage #<ticket>`, `· Review`, `· Standards`, `· Spec`; Build It children name themselves. Record each child in its spec's Ledger and in the run record before its brief goes out. Running and kept children count toward your lane cap (twelve per overseer in RepoPrompt CE); a ticket that would exceed it waits.
- **The frontier** — the open tickets whose blockers are all satisfied: a code-edge blocker closed, a deploy-edge blocker's spec merged and verified live. Compute it fresh from the trackers and the run record every time. The trackers hold done and not-done, which is what makes a killed run resumable.
- **The notes issue** — one per spec, `Notes: <spec title>`, linked from the spec in its repo: that spec's run state, research, seams, Ledger and decisions. You are its only writer; children and resumed runs read it.
- **A pause** — a question to the user, your recommended option first, marked "(recommended)". While any child is running, ask in a normal reply, since `ask_user` holds you until the answer and the children's questions queue behind it; with none running, ask with `ask_user` and `timeout_seconds: 900`. Wait before the dependent action; the rest of the graph keeps moving while its worktrees are safe. Your standing permissions decide which other choices you settle yourself; record each under the notes issue's *Decisions*, or the run record's for a choice spanning specs. *Pauses*, near the end, lists the triggers that always go to the user.
- **The envelope** — what a child brief carries besides pointers: the task boundary, its refs (ticket, notes issue, spec), worktree, branch and SHA, the confirmed seam (and, across a code edge, the contract), role and ownership. Every child brief ends with its repo's operational rules, word for word, because a child inherits none of them. Criteria, research and findings reach children through the refs; a repair steer may name the failing criterion and point at its evidence.
- **Collect** — watch a child until it reports. While nothing needs a result now, end your turn and let Auto-wake bring you back on a child's status change; when one result is needed at once, `wait` on that child with a 600-second timeout. On every return or wake, `poll` each running child for its last activity and whether it is waiting on you: a wait doesn't return on a child's question or approval prompt. About 20 minutes silent is a **stall**: collect what the child finished, stop it, and rerun the rest once in a fresh child. A second stall marks that work unavailable: a review or review axis unavailable, a ticket failed. A dropped link doesn't end a child: recover it as your protocol describes and keep the same session, so its context stays.

## Phase 1: Intake

Tracker commands come from the *Tracker adapter* at the end, resolved per repo.

1. **Fetch every spec and its tickets.** For each ticket, read state, labels, acceptance criteria and blocking edges. Tickets carrying the human-ready label named in the repo's triage-label doc (step 5; `HITL` or `ready-for-human` when the repo has none) are **human tickets**: they gate the graph like any other, and the user works them. A human ticket that accepts its spec's integrated result (blocked by every code ticket of the spec, or with criteria that test the whole spec) is an **acceptance ticket**, worked in Phase 4 on that spec's final head.
2. **Build and validate the graph.** Every in-spec edge resolves to a ticket in its spec. Take the cross-spec edges from the run record, or on a first run from the ADR or Discussion behind the work, and record each with its kind and source. The whole graph has no cycles. Investigate malformed references; repairing a spec, an edge the source doesn't settle, a ticket blocked by work outside the run, and a *release point* (see *Pauses*) are pauses.
3. **Resume check.** Read the run record and every spec's notes issue. A spec whose *Run* reads `complete` is done. An `active` or `interrupted` spec recovers its branch, baseline, gates, Ledger and decisions with their sources; a current instruction from the user outranks the recorded ones. Recorded commits for closed code tickets must be reachable on the remote spec branch; human tickets use their recorded tracker evidence; a deploy gate recorded as live keeps its evidence. Investigate discrepancies; pause on one you can't resolve, or on a baseline or ownership fact you can't recover. Recover the children in flight first, and finish steps 4–5 before any dispatch.
4. **Set up a worktree per spec.** Each spec branch `spec/<n>-<slug>` lives in its own worktree, created from its repo's remote default as your brief's worktree rules say; a resumed run adopts the recorded one. Refresh the remote default and spec refs, then check that `git op=status` shows that branch with a clean tree, and that every commit above its merge-base with the remote default belongs to that spec or its Ledger. Record each worktree path, branch, base SHA and baseline HEAD. A wrong branch, a dirty tree or an unexplained commit is a pause for that spec: leave the checkout as it is. If pushing needs the user's direct consent (sandbox or auto-review), ask once now, for every spec branch and every later push to them, and record the consent.
5. **Baseline and gates, per spec.** Take each repo's gate commands, any shared-database lock and the CI stand-in from its operational rules, and keep the original baseline on resume. The rules name two gate sets: the **fast gate** (the repo's fast checks plus the tests covering the changed area) and the **full gate** (every gate the repo requires); rules naming only one is a pause. Record each gate's set and scope (per ticket or final integration) and any unavailable service, with evidence. Read the repo's `caveats` issue if one exists: its entries are checkable claims, and an exemption needs a matching failure signature, suites and count included. Record the blocked, agent-ready and human-ready label names from the repo's triage-label doc (e.g. `docs/agents/triage-labels.md`). **Green** means every applicable gate passes except evidenced baseline exceptions. Record each result with commit SHA, command, environment and outcome, and reuse it only while the tested content (uncommitted changes included) and the environment still match. **Gate cadence:** a ticket's build and its repairs run the fast gate. The full gate runs once per ticket, on its final head after the cold review settles and before the verifier (Phase 3 §5), so it covers the head the verifier checks; a repair that changes that head reruns it. Close-out review fixes follow the same cadence, with the full gate on the spec's final reviewed head (Phase 4 §5). CI on the PR stays the final gate. A newly failing gate needs diagnosis, never a new exemption.

**Done when** the graph validates with every cross-spec edge recorded, every spec's ticket table is complete, and each spec's worktree, baseline, gates, label names and push consent are recorded. On resume, persist the refreshed metadata, repair missing shared context through Phase 2, then continue each spec from its recorded phase.

## Phase 2: Shared context and seams

1. **Start one explore child per spec**: model `explore`, named `SPEC <repo>#<spec> · Explore`, with this brief and the repo's operational rules. Collect them; they can run together.

   > Read spec <ref> and its tickets via `gh`/`glab` first. In worktree <worktree> on branch <spec-branch>, map the codebase areas they touch: relevant modules, existing patterns to follow, gotchas. For each code ticket, propose the seam: the public boundary its tests should be written against. _(Specs with cross-spec edges:)_ Read <other spec ref> too, and for each edge propose the contract both sides build against. Return markdown: research notes, then a ticket table with the columns seam, files touched, and stateful test resources (databases, ports).

2. **Decide TDD per ticket.** A ticket delivering testable behaviour (logic, API, data flow) is a **TDD ticket** and needs a seam. Config, tooling, docs and pure visual polish are exempt.
3. **Confirm the seams and contracts** against the tickets and code, and fix what's wrong. A contract across a code edge is recorded in both specs' seam tables and the run record, so both sides build against the same one. Settle later child objections the same way, updating the tables before steering the child. A seam or contract that hinges on a product or architecture choice the specs leave open is a pause.
4. **Create or update each spec's notes issue,** linked from the spec, with these sections:
   - *Run*: state (`active`, `interrupted`, `complete`), phase, tickets and children in flight, worktree, branch, base SHA, baseline and exclusions, push consent, label names, gate inventory and result evidence, PR URL, a pointer to the run record, and your session's IDs as separate fields: CE session ID, provider session or rollout ID, workspace ID, tab ID.
   - *Research notes*: the explore output.
   - *Seams*: the confirmed ticket table, each ticket classed TDD, exempt or human, with the contracts for its cross-spec edges.
   - *Ledger*: one current row per ticket, rewritten after every event: status (linked to the closing comment once closed), start and final HEAD, bare commit SHAs, repair count, implementer, cold-reviewer and verifier session IDs, and one pointer to the evidence: the ticket's gate results in *Run* and any QA report. Detail is written once, in the ticket's Ledger note below the row (`**#<ticket>** —`): handoff notes, the file-manifest check, both reviews (the in-lane review's chat ID, each finding with its disposition), retro notes and history. Preserve existing rows and notes on resume.
   - *Decisions*: each with its source: the user's words, quoted and dated, or your own call under the delegation or standing permission you name. Pause answers and mid-run steering included.
5. **Check the graph.** A wrong graph spoils every later step, so test yours against a cold reading before the first dispatch.
   1. Write the **plan** in the run record: every ticket placed, every edge with its kind and source, the contract for each code edge, deploy gates and release points, the stateful resources each ticket uses, and the first frontier with the tickets that can run in parallel.
   2. Start one read-only child, model `explore`, named after the first spec (`SPEC <repo>#<spec> · Graph`), with this brief and its repo's operational rules, and collect it. It never sees the plan.

      > Read specs <refs> and all their tickets, <ADR or Discussion ref>, and the *Research notes* and *Seams* sections of notes issues <refs>; skip their other sections. In worktrees <worktrees>, read the code the tickets touch. Work read-only. Derive the dependency graph yourself: for each ticket, the tickets that must finish first, with the evidence; for each dependency between specs, whether it needs the other code written or live in production; tickets that touch the same files, migrations, contracts or stateful resources (databases, ports) with no dependency between them; and any ticket that needs part of a spec in production while that spec's other tickets remain. Return a table (ticket, blockers with kind and evidence, shared files and resources), then the list of production-before-finish cases.

   3. Compare its graph with your plan. Resolve each difference from the record (the ticket, the spec, the ADR or Discussion, the code) and update the plan, the trackers' `Blocked by:` lines and the seams to match; a difference the record doesn't settle is a pause.
   4. With more than one spec, pause once with the plan, recommending "go". With one spec, go on.

Record a failure before selecting another ticket, and a decision before the action it authorizes.

**Done when** every notes issue and the run record hold the metadata, shared context, settled seams and contracts the next dispatch needs, and the graph check has passed: the cold graph and the plan agree, or every difference is resolved with its source or raised as a pause; every code edge has a confirmed contract; and every pair of tickets the plan runs in parallel has disjoint files and stateful resources.

## Phase 3: Walk the graph

One ticket in flight per worktree: children in one worktree would race commits. Tickets in different worktrees, and so in different specs or repos, run at the same time; a *parallel group* (§1) adds worktrees inside one spec. Suites on a stateful resource shared across checkouts run under that resource's lock from the operational rules. Repeat until every ticket other than the acceptance tickets is closed, starting each spec's close-out (Phase 4) as soon as its own tickets allow:

### 1. Compute the frontier

Query every tracker and read the run record, then exclude failed tickets and their downstream subtrees until a decision authorizes a retry. For each worktree with no ticket in flight, pick its next agent-workable frontier ticket, preferring the one that unblocks the most across the whole graph, and dispatch it (§2) while your lane cap allows.

**Human tickets:** when one enters the frontier, tell the user so they can work it, and keep dispatching; acceptance tickets wait for their spec's Phase 4. When the frontier holds only human tickets and open deploy gates, or is empty while human tickets remain open, pause; once the user reports one done, confirm it closed on the tracker before recomputing. An empty frontier with open tickets and no open gate means the graph is stuck: pause, naming the blocked subtree.

**Graph change.** When a scope change, a child's report or a review reveals a dependency the plan lacks (shared files, a contract, a need for code in production), stop dispatching the tickets it could affect and rerun the graph check (Phase 2 §5) on that part of the graph: update the plan, have a fresh cold child derive the affected tickets from the same sources, and resolve the differences the same way. A new or changed edge between specs is a pause. The rest of the graph keeps moving.

**Parallel group:** frontier tickets of one spec with disjoint files touched, no shared stateful resource, and no pattern one would set for another. Pause once to propose the group; on yes, create a worktree per ticket and bind each child to its own. Each child commits on `spec/<n>-<slug>/<ticket>` in its worktree, and its cold review (§4) runs on that branch. Integrate those branches into the spec branch one at a time, in frontier order: have the ticket's cold reviewer re-check any conflict resolution, then run the full gate on the integrated head (that ticket's §5 run), push, verify and close. Suites on a shared resource run only on the integrated spec branch, so a parallel child's fast gate leaves them to that full run. Integration conflicts are yours to resolve.

### 2. Dispatch a Build It child

Record the ticket and its starting HEAD in its spec's Ledger, then start the child with workflow `Build It`, in the spec's repo workspace and worktree: model `pair`, or `engineer` when the ticket is small and its path is obvious from the criteria alone. Record its session id.

The brief is pointers plus the envelope:

> Your task is ticket <ref>: read it first (`gh issue view <n>` / `glab issue view <n>`), including its acceptance criteria. Implement exactly that ticket; the spec's other tickets are handled separately.
> Read notes issue <ref> the same way: research notes for context, the Ledger notes and earlier tickets' closing comments for what has landed.
> _(TDD tickets only:)_ Call the Skill tool with `tdd` and follow it. Build at this seam: `<seam>`. It is confirmed; if it looks wrong, stop and report.
> _(Across a code edge:)_ Build against this contract: `<contract>`. It is confirmed and shared with <other spec ref>; if it looks wrong, stop and report.
> Work in worktree `<worktree>` on branch `<spec-branch>`. Commit there as Build It directs, each commit with `Refs #<ticket>`. Pushing, tracker writes and PRs belong to the overseer. If you stop to report, leave the working tree exactly as it stands. Write any ADR edit as a proposed amendment, marked as awaiting ratification.
> Plan as Build It directs; the plan is done when it maps every acceptance criterion to code and a test.
> **In-lane review.** Run Build It's Phase 4 review even on a trivial ticket, over the ticket's whole diff: publish it with `compare: "<start SHA>"` (the ticket's starting HEAD) and review it with `ask_oracle`, mode `review`, in a new chat, giving it the ticket's acceptance criteria and pasting the diff if publishing fails.
> Read the notes issue's Run section for the gates. Through your build and any repairs, run the fast gate: the repo's fast checks plus the tests covering what you changed. The overseer runs the full gate once, on the ticket's settled head. Done when the ticket's acceptance criteria are implemented, the fast gate passes, the work and its review fixes are committed, and the in-lane review has run, with every finding given a disposition: fixed, with its SHA, or declined, with the reason. Report commit SHAs, files changed, gate evidence, the review chat's ID and dispositions, and handoff notes: what later tickets need (patterns set, helpers added, gotchas).

### 3. Sanity pass

Collect the child. Check that its commits are on the branch, the fast gate is green at the returned HEAD under Phase 1's policy, its file manifest matches the diff from the ticket's starting HEAD to the returned HEAD, and it reports its in-lane review's chat ID, with every finding given a disposition. Record the SHAs in the ticket's Ledger row, the gate results in *Run*, and the manifest check, in-lane review and handoff notes in its Ledger note.

**Repairs.** A sanity failure, accepted cold-review fixes from step 4, a full-gate failure from step 5, or an unmet criterion from step 6, goes back to the same implementing child as a steer that has it run the fast gate. One counter covers all four: two repair attempts per ticket, each recorded before dispatch so a resume keeps the count. A planned TDD red, or a failure in the child's own throwaway tooling, is diagnosis and counts nothing. Every repaired result returns through steps 3–6. After a second failed repair, mark the ticket failed in the Ledger, comment its state on the ticket, and pause on it. The rest of the graph outside its downstream subtree carries on; its own worktree takes new work only while no run-owned change is uncommitted there and its gates are green; otherwise preserve the work and pause for a disposition.

**Child questions and prompts.** Answer with `respond` when an advertised option fits the evidence, the spec and your standing permissions. If none fits, keep the child paused and steer it with the needed instruction; a choice your standing permissions leave to the user becomes a pause. Choose only an accurate option, even when a child is waiting.

### 4. Cold review

The in-lane review shares the implementer's context; a fresh child now reads the ticket's diff cold. Take the HEAD the sanity pass accepted as the reviewed HEAD and start the reviewer: model `codexExec:gpt-6-astra-fast-xhigh`, workflow `Review`, named `SPEC <repo>#<spec> · Review #<ticket>`, with this brief and the repo's operational rules. Record its session ID in the Ledger row and collect it.

> Read ticket <ref> and spec <ref>. Independently review the diff from <start SHA> to <reviewed HEAD> on branch <spec-branch> in worktree <worktree> for correctness and compliance with the ticket _(across a code edge: and with the contract `<contract>`)_. Review read-only, and keep your report outside the repo.

Read `~/.agents/skills/apply-review/SKILL.md` and every file it points to, select orchestrated mode as Phase 4 §3 does, and triage the findings. Record the reviewed HEAD and each finding with its disposition in the Ledger note, then steer the accepted fixes to the implementing child as one repair (step 3), pointing at that note. **One re-check round.** After the cold review, the next repaired result to reach this step goes back to its reviewer, steered to re-check the changed behaviour and affected findings at the new head. An accepted finding still unfixed there goes back as a repair. A new finding from the re-check blocks the ticket only if it loses, corrupts or exposes data, attributes a write to the wrong person, or makes a wrong write to an external system or to a customer; record any other in the Ledger note as **carried**, for the spec's whole-branch review. Later repaired results skip the reviewer; Phase 4 reviews them. The user can lift the cap for a spec (e.g. money, privacy, a hard-to-reverse migration); record that under *Decisions*, and from then on every repaired result in that spec is re-checked and every new finding triaged.

### 5. Full gate and push

Once the cold review settles (no accepted fix outstanding), run the full gate on that head under Phase 1's policy and record the result in *Run*; a failure goes to step 3's repairs. Then push the spec branch before anything closes, so a closed ticket always points at commits on the remote.

### 6. Cold verification closes the ticket

Start the verifier: model `engineer`, named `SPEC <repo>#<spec> · Triage #<ticket>`, with this brief and the repo's operational rules, and collect it. Your standing permissions let a verifier close the ticket it passes; where they don't, end the brief with "report your verdict instead of closing", and close the ticket on the user's yes.

> Read `~/.agents/skills/triage/SKILL.md` and every file it points to, and follow its verification process. Read ticket <ref> and notes issue <ref>. Implementation at <head SHA> is committed and pushed on branch <spec-branch> in worktree <worktree>. Check every explicit acceptance criterion against the committed code at that commit, including criteria the baseline already appeared to meet, and link each to its evidence: the test that proves it, the code that implements it, or a command and its output. A green suite proves only what its tests assert. The notes issue's Run section records gate evidence by commit and environment: where it covers <head SHA> in an environment you can confirm matches, cite it instead of rerunning the broad gates. If every criterion passes, close the ticket with one comment: the per-criterion evidence, the ticket's commit SHAs, and the handoff notes from its Ledger note. Otherwise leave it open and report each unmet criterion with its evidence.

That closing comment is the ticket's one handoff comment.

### 7. Bookkeeping

Rewrite the ticket's Ledger row, linking its status to the closing comment. For each ticket this closure fully unblocks, in any spec, swap the blocked label for the agent-ready one, or the human-ready one on a human ticket. Then free the ticket's lanes for the retro's sake and the cap's: write in its Ledger note what the retro needs from its children (interventions, stalls, surprises, anything you had to correct), keep their session IDs in the row, and retire them. When a spec's last ticket other than its acceptance tickets closes, start that spec's close-out (Phase 4). Then recompute the frontier.

**Done when** every ticket other than the acceptance tickets is closed, each code ticket with both reviews recorded (a stalled one as unavailable) and its commits pushed, and human completion confirmed on the tracker. Failed or blocked work leaves its spec interrupted pending a decision, while independent specs carry on. After a scope change, that spec's close-out waits for its updated spec and graph, so its PR claims only what the spec now asks.

## Phase 4: Close out a spec

Run this for each spec once its tickets other than its acceptance tickets are closed, alongside the rest of the graph.

1. **Integrate.** Run the spec's final integration gates, refresh the remote default ref, and record the review base (the merge-base with `origin/<default>`) and head SHAs.
2. **First review: the whole branch.** A fresh reader catches cross-ticket drift. Start it: model `design`, workflow `Review`, named `SPEC <repo>#<spec> · Review`, with this brief and the repo's operational rules. Collect it.

   > Read spec <ref> and its tickets. Independently review the diff from <base SHA> to <head SHA> on branch <spec-branch> in worktree <worktree> for correctness and compliance with the spec. Also check, at <head SHA>, each finding marked carried in the Ledger notes of notes issue <ref>. _(Specs with cross-spec edges:)_ Check that this branch keeps each contract in the run's seams: <contracts, with the other spec's branch or PR>.

3. **Triage and fix.** Read `~/.agents/skills/apply-review/SKILL.md` and every file it points to, and select orchestrated mode. Resolve unclear findings by steering the reviewer, and weigh conflicts with recorded decisions by that skill's evidence rule. Apply accepted fixes: narrow children for behavioural or multi-file changes, direct edits for mechanical ones. Verify with the fast gate, call the Skill tool with `commit-me`, and record the fixes in a **Review fixes** Ledger row with their SHAs and one pointer to the validation evidence. Have the reviewer re-check changed behaviour and affected findings at the new head. A fix that changes a contract shared with another spec is a pause.
4. **Second review: cold `code-review`.** Start two children, one per axis (`· Standards`, `· Spec`), so neither depends on a sub-agent of its own, and give each only this brief and the repo's operational rules:

   > Call the Skill tool with `code-review`; if the tool can't load it, read `~/.agents/skills/code-review/SKILL.md` and every file it points to, and follow them. Review branch <spec-branch> in worktree <worktree> against the fixed point `origin/<default>`; the spec is <ref> (parent spec: <ref>). Run only the **<axis>** axis: do the skill's steps 1–3, then carry out that axis's sub-agent brief yourself, in this session. Report its findings and what you accessed.

   Collect both, present them side by side as the skill's aggregate step does, then triage and fix them as in step 3.

   Each review records what it actually accessed: requirements, base and head, diff and path coverage, independent reproductions, and anything unavailable. Allow one bounded transport repair, then mark that portion unavailable. A partial verdict clears only what it covered.
5. **Reconcile and push.** Once both reviews and their fixes settle, run the full gate on the final reviewed head under Phase 1's policy. Push, then match every commit in the PR range one to one against the Ledger and Review fixes rows. Investigate unexplained commits, and pause if ownership can't be established. Confirm the final reviewed head is the pushed head.
6. **Open the PR.** Call the Skill tool with `deploy-check` on the range and put its verdict in the PR body. While CI can't run, the local gates in the operational rules stand in: run them on the exact head and record the commands, results and head SHA in the body. Then call the Skill tool with `draft-pr`. Take its draft-and-open branch when your standing permissions or the user's delegation let you open the PR; otherwise pause with the draft. Reuse an existing PR for this branch on resume.
   - The body references each ticket with `Refs #<ticket>`. It uses `Closes #<spec>` only when nothing on the spec remains after merge; otherwise `Refs #<spec>`, listing the post-merge steps (deploy-dependent records, acceptance after deploy). It links the PRs of specs this one shares an edge with, saying which must merge first.
   - It carries both reviews' findings with their dispositions and coverage, the per-ticket reviews' held findings and any marked unavailable, and the decisions you made under delegation, for the user's veto.
   - Wait until the host lists the PR's checks and linked issues before reading them.
7. **Acceptance tickets.** Pause for each one on the pushed PR head, with the fixtures and recipes its criteria ask for. A later fix changes the head: rerun the affected checks, push, and ask again.
8. **Rollup and caveats.** Comment a short rollup on the spec: the PR link, failed or deferred work, and *proposed* spec-body edits (Out of Scope candidates included) for the user. Then settle the repo's caveats ledger (create it if missing, through the *Tracker adapter*: label `caveats`, title "Known caveats"): append each environment quirk this run diagnosed with its symptom, repro command, expected signature and date, and prune entries whose quirk didn't reproduce when its gate ran.
9. **Deploy gate.** If a deploy edge waits on this spec, ask the user to merge and deploy its PR (a pause: merges are theirs). Once they report it, verify the change is live as the repo's docs or the operational rules describe, record the evidence in the run record, and recompute the frontier: the tickets behind that edge are now unblocked.
10. **Mark it complete.** Set the notes issue's *Run* to `complete` with the PR URL and final head, leaving the notes issue open, and update the run record.

**Done when** the spec's PR is open at its final reviewed and pushed head (or its draft waits on the user's yes), its rollup is posted, any deploy gate on it is verified live or waiting on the user, and its *Run* reads `complete`.

## Phase 5: Finish the run

Once every spec's *Run* reads `complete`:

1. **Report to the user:** each spec's PR URL, head and gate evidence, the merge order the cross-spec edges require, both reviews' findings and coverage per spec (naming any portion marked unavailable) and what you did with each, the pauses and their answers, the decisions you made under delegation, and anything refused or deferred.
2. **Retro.** Read every notes issue, its Ledger notes and the run record, and any child session still linked. Record the lessons where your memory rules put them: what went wrong, and what this workflow or your brief block should change. Retire any child still linked, and close the run record's thread.

**Done when** the user has your report and the retro is recorded with every child retired.

## If the run is stopped

When the user stops the run:

1. Stop running children (`stop`).
2. Compare each worktree against its Phase 1 baseline, exclusions and Ledger, counting a child's uncommitted changes as this run's.
3. Offer a patch-backed revert of this run's changes, per spec, preserving pre-existing edits even in a shared file. The revert, and reopening any closed ticket it undoes, wait for the user's direct yes.
4. Set each open spec's *Run* to `interrupted` with the phase, tickets in flight, repair counts and uncommitted work, update the run record, and leave the notes issues open. Stopped before a spec's notes issue exists: put that spec's state in the run record and report it to the user.

## Pauses

- A ticket still failing its sanity pass, full gate, cold review or verification after two repair attempts (Phase 3 §3).
- A choice between behaviours that the specs, the code and your standing permissions leave open: acceptance criteria, seams, contracts, product or architecture.
- The plan of a run with more than one spec, once, before the first dispatch; and a difference between the plan and the cold graph that the record doesn't settle (Phase 2 §5).
- Any edit to a spec: a graph repair, a scope change; a cross-spec edge whose kind or existence the ADR or Discussion doesn't settle; and a new or changed edge between specs found mid-run (Phase 3 §1).
- A wrong branch, a dirty tree or an unexplained commit in a worktree, or operational rules naming only one gate set (Phase 1 §4–5).
- A frontier holding only human tickets and open deploy gates, or a stuck graph.
- A ticket blocked by work outside this run.
- A **release point**: a ticket whose code must reach production before its own spec finishes. Either work outside this run depends on it, or a ticket in the run (a human ticket included) needs part of a spec deployed while that spec's other tickets remain. A deploy edge on a whole spec is not a release point: it is a deploy gate (Phase 4 §9). Check for one while validating the graph and whenever a ticket reveals one. Stop dispatching that spec and ask the user whether to split it or walk it ticket by ticket; the rest of the graph carries on.
- A deploy gate: the merge and deploy of a spec that a deploy edge waits on (Phase 4 §9).
- A review fix that would change a recorded decision, a shared contract, or reopen a closed ticket.
- Anything destructive or irreversible (force-push, history rewrite, data loss, deleting remote objects), a merge, or production access.
- Anything else your standing permissions reserve for the user.

A pause left unanswered (an `ask_user` timeout, or a session ending before the answer) leaves the specs it holds interrupted: silence is neither consent nor cancellation. Record the question, its options and evidence in the notes issue or the run record, set the affected *Run* sections to `interrupted` with the open decisions and the next safe step, and keep the pushed work and the worktrees as they are. Record each cleanup step only after its result returns.

Everything else (a flaky test, a missing file, an unclear module) you resolve yourself, or by steering the child that holds the context.

## Tracker adapter

Resolve the tracker once per repo from `git remote get-url origin` (github.com → GitHub, otherwise your GitLab host). Check `--help` for exact flags: the operations are the contract, the commands are hints. Every comment opens with the attribution prefix the repo's operational rules set, if they set one. A repo's `docs/agents/issue-tracker.md`, where it exists, overrides this table: follow its operations and commands, and its label rules in `docs/agents/triage-labels.md`.

| Operation | GitHub (`gh`) | GitLab (`glab`) |
| --- | --- | --- |
| Read spec / ticket | `gh issue view <n> --json title,body,state,labels` | `glab issue view <n>` |
| Enumerate tickets | Sub-issues of the spec, via `gh api` GraphQL (`issue(number:N){ subIssues(first:50){ nodes{ number title state } } }`) | Task-list items in the spec description referencing issues (`- [ ] #12`); parse the body |
| Blocking edges | Native blocked-by relationships via `gh api` (issue dependencies); fall back to a `Blocked by:` section in the ticket body | `Blocked by:` section in the ticket body (canonical: blocking links are Premium-only) |
| Ticket done? | `state == CLOSED` | `state == closed` |
| Create / edit notes issue | `gh issue create` / `gh issue edit <n> --body-file` | `glab issue create` / `glab issue update <n> --description` |
| Comment | `gh issue comment` | `glab issue note` |
| Open PR | `gh pr create --title … --body "<Closes\|Refs> #<spec> …"` (Phase 4 §6) | `glab mr create --title … --description "<Closes\|Refs> #<spec> …"` |
