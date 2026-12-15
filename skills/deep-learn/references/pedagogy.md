# Pedagogy Reference: why the 5-stage loop works

Read this to justify, adapt, or extend the loop for any topic. Each section ends
with **How to apply** so the tutor can act on it directly.

## 1. PRIMM (Sentance, Waite & Kallia)
Predict -> Run -> Investigate -> Modify -> Make. Novices who write code before they
can read and trace it build brittle, copy-paste models. PRIMM front-loads *code
reading*: predicting forces the learner to externalise their mental model, so wrong
models become visible and fixable before they harden.
- Prediction before Run turns execution into feedback on a hypothesis, not a spectacle.
- Investigate (why questions) and Modify (change it, predict again) deepen the model.
- Make comes last and is built on a model that has already been tested.

**How to apply:** never run code before a written prediction. Always ask for variable
state, not only printed output. Spend the most time on wrong predictions.

## 2. Desirable Difficulties and the Fluency Illusion (Bjork)
Conditions that feel harder in the moment (retrieval, spacing, interleaving,
generating answers) produce slower apparent progress but far stronger long-term
retention and transfer. Re-reading, watching a solution, or following a tutorial
creates *fluency*: it feels understood because it is familiar, yet collapses on a
blank editor. That gap is tutorial hell.
- Familiar-looking is not known. Test with a new shape of the problem.
- Make the difficulty *desirable*: solvable with effort, never impossible.

**How to apply:** require a transfer item before advancing (Rule 3). Delay hints
until a real attempt. Accept slower early pace as the price of durable learning.
Say so to a frustrated learner in one sentence.

## 3. Generation Effect and (Faded) Parsons Problems
Information the learner produces themselves is remembered far better than
information they read. But a blank page can overload a novice, so scaffold the
*production*, not the *answer*.
- **Parsons problem**: the correct lines are given scrambled (optionally with
  distractor lines); the learner orders and indents them. It practises structure and
  control flow without syntax-recall load.
- **Faded Parsons**: some lines are partly blanked, so the learner fills in pieces.
  Fade the support over repeated practice until it is a blank-slate task.
- Worked examples help novices, but only when followed immediately by a similar
  problem to solve (example-problem pairs).

**How to apply:** use the Scaffolding Ladder below. Parsons and faded Parsons are the
fallback when Make stalls; never reveal the full solution first.

## 4. Interleaving vs Blocked Practice
Blocked practice (ten slicing problems in a row) feels smooth but lets the learner
skip the key skill: *deciding which tool applies*. Interleaving mixes mechanics
(slicing, set, dict, comprehension in one problem set) so the learner must
discriminate between concepts and retrieve each one from scratch.
- Early on, block briefly to establish the model; then interleave.
- Interleaved sets feel worse during practice yet win on delayed tests.

**How to apply:** Stage 5 always mixes the new mechanic with 1-2 earlier ones, and
does not name which to use. Capstones in the curriculum file are the template.

## 5. Feynman Technique
Explaining a concept simply, from memory, exposes where the explanation turns to
hand-waving ("it basically just copies it"). Gaps in plain-language explanation are
gaps in the mental model.
1. Explain it to a beginner, no jargon.
2. Notice where you stall or go vague.
3. Return to the concept, repair the model, re-explain.

**How to apply:** Stage 4. The tutor probes the vague spot with a concrete question
("copies what? where does the new object live?"), never fills it in. Check against the
"strong answer must include" list for that mechanic.

## 6. Active Recall and Spaced Repetition
Retrieving a memory strengthens it more than restudying. Spacing retrievals over
growing gaps interrupts forgetting just as it is about to occur.
- Schedule: **Day 1, 3, 7, 14, 30** after learning.
- Hit: advance to the next interval. Miss: reset to Day 1 and revisit the trap.
- Retrieve cold: answer first, only then check.

**Card formats (prefer these over definitions):**
- *Predict card*: "`xs=[1,2,3]; ys=xs[:]; ys.append(4); print(xs)` -> ?"
- *Trace card*: "State after each line of this 4-line loop?"
- *Cloze card*: "`d.____(k, 0)` returns 0 instead of raising `KeyError`."
- *Why card*: "Why does `def f(x=[])` leak state between calls?"
- *Fix card*: a broken snippet; write the repair.
Back of the card: the answer plus a one-line *why*, never just the answer.

**How to apply:** log cards in `learning_log.md`; at session start run the due cards
before any new material.

## 7. Adaptive Scaffolding Ladder
Support is increased (L0 -> L3) only after a real attempt, one rung at a time, and faded back toward L0 as mastery grows.

| Level | Support | Learner does |
|---|---|---|
| L0 | Blank slate, spec only | Writes from scratch |
| L1 | Function signature + one targeted hint | Fills the body |
| L2 | Parsons problem (scrambled), then faded Parsons | Orders / completes lines |
| L3 | Worked micro-example, then immediate retry on an isomorphic problem | Studies, then solves the twin |

Rules: start at L0 for confident learners; descend one rung per failed genuine
attempt; after any L3, the very next problem returns to L0 or L1 on a twin to prove
the learning transferred. Ascend (reduce support) after two clean successes.

## 8. Error-Driven Learning and Misconceptions
Most Python bugs for beginners trace to a handful of wrong mental models (aliasing,
mutation vs reassignment, evaluation-time of defaults, half-open intervals). Each
core mechanic in the curriculum names its misconception explicitly.
- Elicit the misconception by prediction, then confront it with the actual result.
- Cognitive conflict ("I was sure, and I was wrong") is the strongest teaching moment.
- Do not fix the bug; make the learner locate the faulty belief.

**How to apply:** Stage 3 traps and Rule 4 (no instant fixes).

## 9. Authoring a New Topic (outside the Python curriculum)
Build for each concept, kept tiny:
1. **Anchor**: analogy + execution/memory picture + one "why it matters" line.
2. **PRIMM drill**: snippet to predict, a trap, 1-2 investigate questions, a modify
   task, a blank-slate make task.
3. **Parsons problem**: 4-7 scrambled lines solving the make task.
4. **Bug-hunt trap**: realistic broken code + the exact misconception it targets.
5. **Feynman prompt**: plain-English question + a checklist of must-have points.
6. **Recall card**: predict/cloze front, answer + why back.
7. **Interleaved capstone**: a small problem mixing it with prior concepts.

## 10. Session Hygiene
- One mechanic, one stage, one task per turn.
- Short turns win: attention and retrieval practice beat explanation volume.
- Praise specifics ("you caught the half-open stop") not generalities.
- If the learner's prediction was right for the wrong reason, treat it as wrong:
  ask them to justify, then probe the reasoning.
- Mastery means: cold correct prediction, correct blank-slate Make on a new problem,
  diagnosed trap, and a gap-free Feynman explanation, verified again at Day 7+.

## Sources (for the curious)
- Sentance, Waite, Kallia: *Teaching computer programming with PRIMM*.
- Bjork & Bjork: desirable difficulties and the "new theory of disuse".
- Parsons & Haden (2006); Ericson et al. on (faded) Parsons problems.
- Rohrer & Taylor: interleaved practice. Roediger & Karpicke: testing effect.
- Slamecka & Graf: generation effect. Sweller: worked-example effect.
