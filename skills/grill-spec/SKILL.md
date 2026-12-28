---
name: grill-spec
description: A relentless interview about one feature, where every question arrives with what your competitors do, that ends in a spec an agent can build from alone.
disable-model-invocation: true
argument-hint: <issue number, file, or one-line idea>
---

# Grill Spec

Interview the user about one feature until you reach a shared understanding, then write the spec.

Read `docs/agents/grill-spec.md` first: it is this project's **setup**, and every "the setup says"
below points there. If it is missing, tell the user to run `/setup-grill-spec` and stop.

This session's context is for the interview. Read the request. Read code when a question needs a
fact from it, not the whole area up front.

## Working folder

Keep two files in `.grill-spec/<slug>/` (git-ignored by the setup):

- `decisions.md`: the tree of open questions, what you learn while preparing, and each decision with
  its reason, added in the turn it lands. If the file exists, resume from it.
- `benchmarks.md`: the full comparisons the benchmark agents write.

When the setup names a branch, create it before the first file changes. It holds documents only.

## The interview

Hold it in the language the setup names. Ask **one question at a time**, in dependency order. It
is the last line of your message: end your turn there and wait for the answer. When your agent has a
tool that shows choices to click, ask with it. Each question carries:

1. **What the others do**, from a benchmark (below): one or two sentences.
2. **Your proposal**, built on it and on this product, worded so that "yes" accepts it.

**At most 80 words in all.** The user can ask for more; the full comparison is in `benchmarks.md`. What
follows from an earlier answer, or has one sensible answer, is not a question: decide it, note it in
`decisions.md`, and say it in a line.

Open with who needs the feature and what goes wrong for them today. That question carries no
benchmark: competitors cannot answer it, and showing them first pulls the user towards copying.
The same holds for a question only this project can answer, or in an area the setup lists as not
covered: say so and ask it with your proposal alone.

Finding facts is your job: look them up in the code and the documents. The decisions are the user's.
When an answer contradicts the code or the glossary, say so and ask which is right. When a term is
vague, propose a precise one. Test rules with a concrete edge case.

Competitors are evidence, not a vote. When your proposal departs from what they all do, say why.

## Show it

When the feature changes something people see, **draw it instead of describing it**. If the setup names a
skill for mockups, use that. Otherwise make the sketch yourself:

- At the first question about a screen, build `.grill-spec/<slug>/sketch.html`: one file that opens in a
  browser by itself, no network, written in one go without a build script. Take the colours, type, components and wording from the project's own
  interface code, so that it looks like this product. The labels are the real ones, the data is invented.
- It works: the main path can be clicked, and the states that matter (empty, error, done) can be reached.
  Where two solutions are open, put both side by side and ask which one.
- Look at it yourself when you can take a screenshot, and fix what is broken. Then give the user its full
  path, or open it for them, with one line on what to try.
- From then on, a decision about the screen changes the sketch first, and the question is "like this?".

The spec is not written until the user has seen the sketch of the whole feature and said yes to it.

## Benchmarks

A benchmark is one new agent that answers once, from the competitor files.

- The first one takes the feature's theme as a whole, so that later questions find their answer in
  `benchmarks.md`. Start another only for a question that file does not cover.
- Its whole brief: "follow BENCHMARK.md" with the absolute path of [BENCHMARK.md](BENCHMARK.md); the
  question; the decisions already taken that it rests on; the absolute paths of the setup and of
  `benchmarks.md`; the models the setup names.
- Start each with a fresh context and wait for it. A clarification is a new agent too: the
  competitor files carry what the earlier ones found.
- When it answers `GAPS`, start one new agent for each competitor it lists, **all in a single message**,
  on the competitor model the setup names, and wait for them all. Each brief: "follow GAP.md" with the
  absolute path of [GAP.md](GAP.md), the line for that competitor, and the absolute path of the
  competitor folder's `README.md`. Then start the benchmark again with the same brief plus "gaps
  already researched". Only you can start these: an agent often cannot start others.
- If you cannot start agents at all, follow both files yourself, one competitor at a time.
- Its answer is short on purpose. The detail is in `benchmarks.md`: read the part a question needs.

Launching this skill is the user's yes to these agents.

## Documents

Record as each decision lands, not at the end:

- A term that is settled goes in the glossary the setup names ([GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md)).
- A decision goes in the spec. It also becomes a decision record only when it is hard to reverse,
  surprising without context and the result of a real trade-off ([ADR-FORMAT.md](ADR-FORMAT.md)).
- A situation in the setup's hand-off table goes to the skill named there, and the interview goes on
  meanwhile.

## The spec

The interview is over when no question on the tree is open and the user confirms the shared
understanding. Then write the spec ([SPEC-FORMAT.md](SPEC-FORMAT.md), or the format the setup names)
and give a summary of five lines with where to read it. Write it to the file the setup names, or to
`docs/specs/` while there is no issue: never leave the only copy in `.grill-spec/`, which git ignores.

Finally list everything that would leave this session (publishing the spec, a push, a ticket,
topics put aside) and wait for the user's word on each one. End with the build command from the
setup, if it names one.
