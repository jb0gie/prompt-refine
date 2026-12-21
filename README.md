# prompt-refine

A Hermes skill. It rewrites a soft prompt into one prompt a cold model can defend.

Version 1.1.1. MIT. Authors: b0gie, Cleetus.

The words in this skill name moves. Pasting the unused ones into a prompt makes the result worse. The five passes are the method. Everything else is optional.

## Install

This directory is the skill. `SKILL.md` has to sit at the skill root.

For every profile on the machine:

```bash
mkdir -p ~/.hermes/skills/productivity
cp -a . ~/.hermes/skills/productivity/prompt-refine
```

For one profile:

```bash
mkdir -p ~/.hermes/profiles/<profile>/skills/productivity
cp -a . ~/.hermes/profiles/<profile>/skills/productivity/prompt-refine
```

Hermes reads skills when a session starts. A session that was already open will not see `/prompt-refine` until the next one.

## Use

```text
/prompt-refine the medal sits proud of the plate
```

The words after the slash are the raw ask. A bare `/prompt-refine` has nothing to rewrite. The skill stops and asks what to refine.

It also loads when someone asks to refine, sharpen, or rewrite a prompt, or when a generation brief is still an adjective.

### `/refine` is a different command

Hermes already uses `/refine` to review the current chat and save lessons. This skill does not take that name. The command is `/prompt-refine`.

## What comes back

The refined prompt, plus at most three bullets of what changed. Not a menu of takes.

A finished prompt can be read alone. You can point at six things:

1. The known source.
2. The sibling that source beats.
3. The decision rule.
4. The fail test.
5. The standing place.
6. The single artifact.

If any of the six is missing, it is not done.

## The five passes

Run them in order. Each one must change a sentence. If it changes nothing, the prompt already had that move. Do not add the label anyway.

| Pass | The move |
| --- | --- |
| Epistemic | Split claims into known, inferred, and open. Known cites a source. Inferred is marked inferred. Open is a question, not a fake fact. |
| Canonical | Name the one source that wins, and the stale siblings it beats. "If A and B disagree, A wins." A source with no name is not canonical. |
| Heuristic | Replace every adjective (`better`, `epic`, `clean`, `immersive`) with a rule the model can apply alone. Say what observation means stop, instead of averaging. |
| Immersive | Put a body in the place the work happens. Name where they stand, what they touch, and what changes there. A sentence that is only true in a file, a menu, or a note fails. |
| Synthesize | Demand one artifact. Say what the whole must satisfy and what to leave out. A list of takes is a failed synthesize. |

Default shape:

```text
Epistemic: known = <source>. inferred = <only what follows>. open = <unset>. Do not promote inferred to known.
Canonical: <named source> wins over <named stale siblings>.
Heuristic: <rule>. Fail if <observation>. Do not average.
Immersive: standing at <place>, the body <touches>. Done when <change in that place>. Fail if the work is only true in a file, a menu, or a note.
Synthesize: one <artifact> that <criterion>. Leave out <excluded>.

<the task, concrete nouns and numbers>
```

"Immersive" is not an adjective the prompt is allowed to keep. The move is a standing place and a change you can see from there. Weather, music, and the word itself are not the move. If a world already has a contract (a pipeline brief, a Savi brief, a world's own instructions), the immersive line sits inside that shape. It does not replace it.

## Second pass

Only if a named gap survives the five passes. Pick at most three operators from [references/operators.md](references/operators.md). Pick by the gap, not by taste. You may name an operator once, on its own line, when the move is the point. Never paste the catalog into the prompt.

| The gap | Look here |
| --- | --- |
| Something important is hiding | Salience, Anomaly, Lacuna, Insight, Discernment |
| The frame itself is wrong | Anagnorisis, Reconceptualization, Inversion, Paradigm Shift, Abduction |
| The space was never opened | Divergence, Orthogonality, Counterfactuality, Possibility Space, Permutation |
| Two frames should meet | Bisociation, Isomorphism, Analogy, Consilience, Exaptation |
| The answer is sprawling | Convergence, Unification, Holism, Falsification |
| The method is the bug | Metacognition, Recursion |

## Do not

- Refine chat, or a prompt that already names its source, its rule, its standing place, and its one artifact.
- Override a host contract. Tighten the sentences inside it.
- Put "be canonical" in a prompt with no file, decision, or quote behind it.
- Label every clause. Label only claims that would change the work.
- Use more than three second-pass operators.

## Layout

```text
SKILL.md                  the file Hermes loads
references/operators.md   second-pass moves, one line each
README.md                 this file
LICENSE                   MIT
```

`references/operators.md` is not a prompt. It is the list the second pass picks from.
