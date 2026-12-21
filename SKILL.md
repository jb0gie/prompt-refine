---
name: prompt-refine
description: Use when a prompt is soft. Rewrite with the five-pass.
version: 1.1.1
author: b0gie, Cleetus
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Prompt, Rewrite, Canonical, Epistemic]
---

# Prompt refine

Rewrite a soft prompt so a model returns one defensible result. The words name moves. Pasting the unused ones makes the result worse.

## When to Use

Preferred entry is the slash command `/prompt-refine`. The text after it is the raw ask. A bare `/prompt-refine` has nothing to rewrite — ask what to refine and stop. Do not run the five-pass on an empty message.

`/refine` is not this skill. That name is the built-in session review (save lessons to memory). Do not bind this pass to it.

Also load when:

- The user asks to refine, sharpen, or rewrite a prompt, brief, or instruction.
- A generation brief (Savi, an image job, a pipeline request) is still an adjective.
- You are about to send a prompt whose source of truth is ambiguous.

Don't use for: chat, a prompt that already names its source, its rule, its standing place, and its one artifact, or any contract a world already specifies (keep that shape; only tighten the sentences inside it).

## The five-pass

Run these in order. Each one must change a sentence. If it changes nothing, the prompt already had that move — do not add the label anyway.

1. **Epistemic.** Split claims into known, inferred, and open. Known cites the source. Inferred is marked inferred. Open is a question, not a fake fact. Delete any sentence that promotes an inference into a fact.
2. **Canonical.** Name the one source that wins, and name the stale siblings it beats. One line: "If A and B disagree, A wins." A source with no name is not canonical.
3. **Heuristic.** Replace every adjective (`better`, `epic`, `clean`, `immersive`) with a rule the model can apply alone. Include the fail test: what observation means "stop and say so" instead of averaging.
4. **Immersive.** Put a body in the place the work happens. Name where they stand, what they can touch, and what changes in that place when the work is done. A sentence that is only true in a file, a menu, or a note fails. Do not add weather, music, or the word "immersive." If you cannot point at the standing place, stop and say so.
5. **Synthesize.** Demand one artifact. Say what the whole must satisfy and what to leave out. A list of takes is a failed synthesize.

Done when the prompt a cold model sees contains all five moves, whether or not the five words appear as labels. Default shape, labels on:

```
Epistemic: known = <source>. inferred = <only what follows>. open = <unset>. Do not promote inferred to known.
Canonical: <named source> wins over <named stale siblings>.
Heuristic: <rule>. Fail if <observation>. Do not average.
Immersive: standing at <place>, the body <touches>. Done when <change in that place>. Fail if the work is only true in a file, a menu, or a note.
Synthesize: one <artifact> that <criterion>. Leave out <excluded>.

<the task, concrete nouns and numbers>
```

## Second pass

Only if a named gap survives the five-pass. Pick at most three operators from `references/operators.md`. Apply the operation. You may name the operator once, on its own line, when the move is the point. Never append the catalog.

Pick by the gap, not by taste:

- Something important is hiding → Salience, Anomaly, Lacuna, Insight, Discernment.
- The frame itself is wrong → Anagnorisis, Reconceptualization, Inversion, Paradigm Shift, Abduction.
- The space was never opened → Divergence, Orthogonality, Counterfactuality, Possibility Space, Permutation.
- Two frames should meet → Bisociation, Isomorphism, Analogy, Consilience, Exaptation.
- The answer is sprawling → Convergence, Unification, Holism, Falsification.
- The method is the bug → Metacognition, Recursion.

## Procedure

1. The raw ask is the text after `/prompt-refine`, or the sentence they asked to refine. Restate it in one sentence. Done when a reader who did not hear the user can point at it.
2. Name the missing moves from the five-pass (subset of epistemic, canonical, heuristic, immersive, synthesize). Done when each gap is one clause, not a paragraph.
3. Rewrite. Fold in at most three second-pass operators. Done when no adjective remains that the heuristic did not replace, the artifact names the standing place, and exactly one artifact is requested.
4. Deliver only the refined prompt, plus at most three bullets of what changed. Do not deliver the menu.

## Pitfalls

- Stuffing the word list into the prompt makes the model role-play the vocabulary. The user named five words that help: Heuristic, Synthesize, Canonical, Epistemic, Immersive. Those five are the pass. The rest are optional tools.
- "Make it immersive" is the adjective the heuristic already deletes. The move is a standing place and a change you can see from there. Atmosphere is not the move. The immersive line sits inside a host contract; it does not replace that shape.
- More than three second-pass operators dilutes the heuristic.
- "Be canonical" without a file, a decision, or a quote is the word with no move.
- Epistemic labels on every clause are noise. Label only claims that would change the work.
- Do not let this skill override a host contract (a pipeline request shape, a Savi brief, a world's AGENTS.md). Refine inside it.
- The source list repeats Divergence, Orthogonality, Serendipity, Consilience, Isomorphism, and Bisociation, and cuts Falsification off mid-word. The reference has one entry each. Falsification means: seek the observation that would kill the current explanation.

## Verification

Read the refined prompt alone. You can point at: the known source, the sibling it beats, the decision rule, the fail test, the standing place, and the single artifact. If any of the six is missing, it is not done. The unused operators do not appear.
