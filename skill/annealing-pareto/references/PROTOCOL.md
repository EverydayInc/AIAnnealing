# Annealing + Pareto protocol

## 1. Prepare the operation

Create an operation directory. Keep all briefs, openings, revisions, critiques, verdicts, and checks there. Do not overwrite prior artifacts.

Record:

- operation ID;
- whole outcome;
- work classification;
- source files and hashes;
- peer pair identities, rotating driver/navigator duties, model providers/families/builds, and harness;
- maximum rounds;
- authority boundary;
- acceptance and falsifiers.

If the case is duty-bound, apply `SAFETY-BOUNDARIES.md` before agent dispatch.

## 2. Freeze one brief

The brief is current reality, not a request for advocacy. Include:

- observed evidence;
- attributed claims;
- unknowns;
- current artifact;
- constraints and non-goals;
- decisions already made;
- reversible assumptions;
- required human choices;
- risks and control stops.

Hash it. Both principals receive the same bytes. Neither sees the other's opening.

The principals are an equal pair. Both may originate, implement, test, challenge, and revise. Driver and navigator identify the current turn only; they do not create rank. The coordinator owns sequencing and records, not the answer. Pareto evaluates movement, not people, and cannot direct the pair.

There is no lead, master/slave, or Warden role.

## 3. Independent openings

Each principal writes `opening-<role>.md` plus a round-report JSON record. A complete opening covers decision, evidence, assumptions, design, alternatives, risks, reversibility, experiments, first useful piece, falsifiers, and human choices.

Freeze and hash both before cross-reading.

## 4. Pair loop

For round N:

1. Name the driver and navigator. Rotate those duties after every completed revision.
2. Driver reads the frozen brief, both current positions, and prior Pareto verdict.
3. Driver identifies the open decision, what observation could change it, and the cheapest authorized way to find out. Get the evidence before revising: check the primary source or run a bounded experiment.
4. Driver creates a new complete artifact. Never edit the prior revision.
5. Driver records movement and new evidence.
6. Navigator critiques the exact artifact hash, looks for defeating evidence, and checks a consequential claim against the source or the smallest discriminating case where feasible. The navigator does not edit the frozen revision.
7. The pair records the revision and critique as one completed round.
8. Pareto compares the current and prior rounds using `agents/PARETO.md`.
9. Coordinator validates the verdict JSON.
10. Continue only on `continue` with non-empty expected movement, then swap driver and navigator duties.

No round begins because an agent says “I can improve it further.” Name the dimension that will move. Neither principal becomes the supervisor, default maker, or permanent critic.

### Evidence and experiments

**Data drives decisions.** In an anneal or adversarial pass, check the cheapest primary source or existing measurement first. If it cannot distinguish the alternatives, run the smallest safe, reversible experiment already within scope. Set the expected observations for the alternatives and the effort limit before running it. Have the navigator or an independent reader pick an unseen case when the result depends on the authors' choice of examples. Never bypass a control or widen access to run a test.

Keep an experiment register with stable IDs. Record the question and decision it could change, owner, exact artifact and method, expected versus observed result, evidence link and limitations, and a proposed disposition: **close**, **repeat**, or **explore further** with a specific next question and trigger. Keep negative and inconclusive results. Mark proposed or blocked experiments **not run** and say why. When a live review view exists, link these records alongside the critique.

If no feasible lookup or experiment could change the choice, return now. Separate observations, unknowns and opinion; show what was tried or why nothing was run, and ask the human to make the remaining judgment. Do not turn unanswered evidence needs into preferences: surface blocked evidence and required obligations explicitly.

## 5. Dry-strike accounting

Count a dry strike only after comparing artifacts and evidence. Typical dry changes:

- synonym or tone changes;
- expanded explanation of an existing decision;
- repeated objection with no new evidence;
- moving sections without changing the decision path;
- adding a recommendation that current grounding cannot support;
- ritual critic/defender role performance.

Do not count a subtle change as dry merely because it is small. A changed boundary, falsifier, evidence status, or verification method can be material.

One dry strike records poor aim. Two consecutive dry strikes require `human_return`. A control stop overrides the count.

## 6. Human return

The coordinator assembles:

```text
human-return/
├── current-artifact
├── movement.md
├── evidence.md
├── disagreements.md
├── obligations.md
├── verdict.json
├── restart-seam.md
└── manifest.sha256
```

The package must be useful without the transcript. Include only links to full transcripts when needed for audit.

Link the experiment register and call out which results, if any, justify further exploration; distinguish proposed next tests from completed evidence.

## 7. Restart

A new operation is useful only when at least one changes:

- grounding or evidence;
- human preference;
- authority;
- environment;
- specialist;
- problem cut;
- verification method.

Do not restart from “try again.”

## 8. Software pair variant

For software, each revision lives in an isolated branch/worktree or patch. The driver is the temporary writer and runs checks. The navigator is the temporary reviewer, receives the exact diff/hash, and does not edit that revision. Accepted findings move into the next revision after the duties swap.

Both principals retain equal authority to originate, implement, test, challenge, and revise across the operation. Neither principal nor Pareto approves, merges, deploys, or accepts risk unless separate authority explicitly grants that action.
