---
name: setup-grill-spec
description: "Set up /grill-spec for this project: find its competitors, agree what to compare, and write the settings. Run once per project, or again to change them."
disable-model-invocation: true
---

# Set up Grill Spec

A guided setup. You do the looking, the user does the choosing. Take the steps in order and end each
one with a single question, your recommended answer first so that "yes" accepts it. When the
repository already answers a question, say what you found instead of asking. Talk to the user in
their language and in plain words: they may never have seen this skill. Write the files in the
language the project's documents are in.

If `docs/agents/grill-spec.md` exists, this is a change: show the current settings, ask what to
change, and take only the steps that touches.

Tell the user in two sentences what the setup produces and that nothing is written before step 5.

## 1. The product

Find out what the product does. The menu or route files and a requirements document, where there is
one, say it best; then `AGENTS.md` / `CLAUDE.md`, the glossary and the README. Leave a file that
turns out to be a build log or developer rules.

Say back in three or four lines: what it is, who uses it, who pays for it, and its **areas**: five to
ten parts a user would name. They decide which competitors a question goes to, so merge parts that
the same competitors cover. Ask what is wrong or missing.

**Done when** the user has confirmed the description and the list of areas.

## 2. The competitors

Search the web for products that serve the same users for the same job. Search with the category's
words only; the project's name, its customers and its unreleased plans stay out of every query.

Then check each candidate: open its documentation or help centre, and one article that describes how
a feature behaves. A competitor whose behaviour cannot be read is of little use here, however well
known it is. An index page or a data sheet does not prove that it can. Spend about three requests on
a candidate and thirty in all, the most likely ones first.

Keep a note of every fact worth having that you read on the way, with its address: step 5 files it.

Propose three to seven in one table:

| Competitor | Why it belongs | Areas it covers | What can be read without an account |
|---|---|---|---|

Under it, say:

- **left out**, each with its reason. Keep "needs an account", "nothing found" and "could not be
  reached from here" apart: the user can check the last one in their own browser;
- **not covered**: the areas no candidate covers. Propose a product from a neighbouring category when
  one does that part well. Otherwise leave the area uncovered: it goes in the setup, and its
  questions run without a benchmark.

Ask: "Shall I keep these, and is there a product you lose deals to that is missing?" Check any name
they add the same way.

**Done when** the user has approved the list and every entry has one article that you opened
yourself.

## 3. What to compare

Every competitor file has the same sections, so that one heading compares across all of them. Take
the fixed ones from [competitors-readme.template.md](competitors-readme.template.md) and propose
four to eight in the middle, from the areas of step 1, each with a line on what goes in it. Areas
that are always discussed together share a section.

**Done when** the user has approved the sections.

## 4. How you work

Look first: the git remote, the default branch, the issue tracker in use, a glossary, a folder of
decision records, installed skills that build from a spec or make mockups, languages in the interface.

Then fill the **Way of working** and **Hand-offs** tables of [setup.template.md](setup.template.md).
Each row there says what it holds and its default. Show all the rows, marking each as *found*,
*default* or *my guess*, and ask: "Anything to change? The guesses are the ones to check."

Below the tables, point out **Competitor notes in git**: the notes record what the others have and
this product does not. Recommend "no" when the repository is public or may become so.

A folder counts as the decision records' home only when each of its files holds one decision. A
skill counts for a hand-off only when it is installed.

**Done when** no row is empty and the user has seen every guess.

## 5. Write

Show the user the files you are about to write, then write them on their yes:

- `docs/agents/grill-spec.md` from [setup.template.md](setup.template.md);
- `README.md` in the competitor folder from
  [competitors-readme.template.md](competitors-readme.template.md);
- one file per competitor with every section title in order. File what you read in step 2 under its
  section, each claim with its source and month; what you looked for and could not read goes in
  **Not found**. A section with nothing says "Nothing recorded yet.". Name a counterpart in this
  product only where you have seen it here;
- `.grill-spec/` in `.gitignore`, and the competitor folder too if the user chose that;
- a pointer in `CLAUDE.md` or `AGENTS.md`, whichever exists, `CLAUDE.md` when both do: "Specs:
  `/grill-spec`, set up in `docs/agents/grill-spec.md`." Put it with the project's own working rules,
  where its other instructions about process are;

Leave the braces and the guidance of the templates out of the files. Keep existing competitor notes: map their sections to the agreed ones and change nothing else
without asking. Commit nothing.

**Done when** `grep -rn '[{}]'` finds no leftover of a template in any of the files.

## 6. Try it

Offer one trial benchmark on a question about an area with competitors. Say how many agents it starts (one,
plus one for each competitor with nothing recorded on the subject). On a yes, start it exactly as
`/grill-spec` does, with the `BENCHMARK.md` of the `grill-spec` skill installed beside this one.

Show the answer and ask whether it would have helped them decide. If it would not, find out whether
the competitors, their areas or the sections are wrong, and go back to that step.

Finish with the files written, that they are uncommitted, and the first command to try:
`/grill-spec <issue or idea>`.
