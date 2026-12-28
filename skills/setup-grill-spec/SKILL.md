---
name: setup-grill-spec
description: "Set up /grill-spec for this project: find its competitors, agree what to compare, and write the settings. Run once per project, or again to change them."
disable-model-invocation: true
---

# Set up Grill Spec

A guided setup. You do the looking, the user does the choosing.

**One step per message.** Steps 1 to 5 each end with a question to the user. Ask it as the last line of
your message, then **stop: end your turn, call no other tool, do not start the next step**. Only the
user's reply opens the next step, and it opens it at once: do that step's work in the same turn, to its
end, without asking whether to go on. Never answer for them, not even when the answer looks obvious, and
write no file before they said yes in step 5.

Take the steps in order. Put your recommended answer in the question, so that "yes" accepts it. When the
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
the same competitors cover.

Ask: "Is this right, and what would your users use instead of this product today? One or two names are
enough, or none: I look for the rest."

**Done when** the user has confirmed the description and the list of areas.

## 2. The competitors

**Collect names, in three ways.** Search with the category's words only; the project's name, its
customers and its unreleased plans stay out of every query.

- the names the user gave in step 1;
- the category: products that serve the same users for the same job, and "alternatives to" each strong
  name;
- the users: forums, reviews and comparison lists where they say what they use. A product they keep
  naming goes on the list even when no search for the category shows it.

**Rank them by what the users really choose**, then by how much they overlap. Signs of real use are
the names in those discussions, the number of ratings, customers named, and updates in the last year.
A new product with a perfect overlap and no users ranks below the one everybody mentions.

**Then see how each one can be read**, the most likely first, about three requests each and thirty in
all. Open the page: a search result is a lead, not a source, whatever it quotes. Link only to pages
you opened.

- **documented**: a help centre or manual, and you opened one article that describes how a feature
  behaves. Usual in business software.
- **light**: no such article after one search for "<product> help centre, manual, user guide", which
  often sit at an address the product's site does not link. But you opened two of these, one of them the maker's own: site, store
  page, release notes, blog, source code, reviews. Usual in consumer apps.
- **unreadable**: neither.

The list needs both: products the users choose, and products whose behaviour can be read, because
those answer the questions later. So:

- being light is never a reason to leave out a product that the users choose;
- a documented product in real use goes before a light one that covers the same areas, even when the
  light one is better known. Old or plain-looking software with a full public manual is worth a place;
- leave out the unreadable, and a light one with no sign of real use.

Keep a note of every fact worth having that you read on the way, with its address: step 5 files it.

Propose three to seven in one table:

| Competitor | Why it belongs | Sign of real use | Areas it covers | How it can be read |
|---|---|---|---|---|

Under it, say:

- **left out**: up to ten, the most used first, each with its reason, and how many more you saw. Keep
  "needs an account", "nothing found" and "could not be reached from here" apart: the user can check
  the last one in their own browser;
- **not covered**: the areas no candidate covers. Propose a product from a neighbouring category when
  one does that part well. Otherwise leave the area uncovered: it goes in the setup, and its
  questions run without a benchmark;
- when most are light: that the notes will say what these products offer and what their users think of
  it, and less about exact rules, and that a short try of the app by the user fills that in best.

Ask: "Shall I keep these, and is one missing that your users use?" Check any name they add the same
way, in the same turn. Ask too whether they already have notes on these products, here or in another
project: they save research, and often hold an address that works where yours was refused.

Show the whole table again whenever the list changes, and say which one left it and why.

**Done when** the user has approved the list and every entry is documented or light.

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

Tell the user in one line each what the files will hold, then write them on their yes. Prepare no
drafts anywhere else: a second setup running at the same time could pick them up.

- `docs/agents/grill-spec.md` from [setup.template.md](setup.template.md);
- `README.md` in the competitor folder from
  [competitors-readme.template.md](competitors-readme.template.md);
- one file per competitor with every section title in order. File what you read in step 2 under its
  section, each claim with its source and month; what you looked for and could not read goes in
  **Not found**. A section with nothing says "Nothing recorded yet.". Name a counterpart in this
  product only where you have seen it here;
- `.grill-spec/` in `.gitignore`, and the competitor folder too if the user chose that;
- a pointer in `CLAUDE.md` or `AGENTS.md`, whichever exists, `CLAUDE.md` when both do: "Specs:
  the `grill-spec` skill, set up in `docs/agents/grill-spec.md`." Put it with the project's own working rules,
  where its other instructions about process are.

Leave the braces and the guidance of the templates out of the files. Keep existing competitor notes:
map their sections to the agreed ones and change nothing else without asking. Commit nothing.

**Done when** `grep -rn '[{}]'` finds no leftover of a template in any of the files, and every path
they name opens from this project's root.

## 6. Try it

Offer one trial benchmark on a question about an area with competitors. Say how many agents it starts:
one, or two plus one for each competitor whose notes do not answer it yet. On a yes, run it exactly as
*Benchmarks* in the `SKILL.md` of the `grill-spec` skill says; it is installed beside this one.

Show the answer and ask whether it would have helped them decide. If it would not, find out whether
the competitors, their areas or the sections are wrong, and go back to that step.

Finish with the files written, that they are uncommitted, and the first command to try, spelled
as this agent calls it: `/grill-spec`, `/grill-spec:grill-spec` as a Claude Code plugin,
`$grill-spec` in Codex, `@grill-spec` in OpenCode.
