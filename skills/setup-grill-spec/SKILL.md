---
name: setup-grill-spec
description: "Set up /grill-spec for this project: find its competitors, agree what to compare, and write the settings. Run once per project, or again to change them."
disable-model-invocation: true
---

# Set up Grill Spec

A guided setup: **three short questions, then the files**. You do the work and take the decisions that
have an obvious answer; the user corrects you.

## How to talk

- **Say little.** The user reads each message in half a minute: at most 80 words, plus the one table of
  question 2. No account of what you read, how you searched or what the skill's rules are. Everything
  else goes in the files, and "details" from the user brings it out.
- **One question per message, as its last line, worded so that "yes" accepts it.** When your agent has a
  tool that shows choices to click, ask with it, your recommendation first.
- **Then stop**: end your turn, call no other tool. The reply opens the next part at once: do its work to
  the end without asking whether to go on. Never answer for the user, and write no file before question
  3 is answered.
- Plain words, in the user's language. The files are in the language of the project's documents.

If `docs/agents/grill-spec.md` exists, this is a change: ask what to change and do only that.

## Question 1: the product

Find out what the product does. The menu or route files and a requirements document say it best; then
`AGENTS.md` / `CLAUDE.md`, the glossary and the README. Note its **areas**: five to ten parts a user would
name, merging those that the same competitors cover. They decide which competitors a question goes to.

Say in one or two sentences what it is and who it is for, and the areas in one line. Ask: "Right? And
what would your users use instead today? A name or two, or none: I look for the rest."

## Question 2: the competitors

Say in one line that you are looking and that it takes a few minutes. Then do all of this silently.

**Collect names, in three ways.** Search with the category's words only; the project's name, its
customers and its unreleased plans stay out of every query.

- the names the user gave;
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

Keep a note of every fact worth having, with its address, and of what you left out and why: they go in the
files.

Show three to seven, nothing but this:

| Competitor | Why it matters to you |
|---|---|
| [name](a page you opened) | {at most twelve words: the overlap, or the sign of real use} |

Under it, one line each and only when it is so: the best-known product you left out, with the reason; the
areas nobody covers; that these are apps without manuals, so the notes will say more about what they
offer than about their exact rules.

Ask: "Keep these? Add or drop any by name, and tell me if you already have notes on them." Check a name
they add in the same turn, then show the table again and say what changed.

## Question 3: the settings

Decide everything else yourself.

- **What to compare**: the fixed sections of [competitors-readme.template.md](competitors-readme.template.md)
  and four to eight of your own in the middle, from the areas. Areas always discussed together share one.
- **How they work**: look at the git remote, the default branch, the issue tracker, a glossary, a folder of
  decision records, the installed skills, the languages in the interface. Fill every row of
  [setup.template.md](setup.template.md) with what you found, else its default. A folder counts as the
  decision records' home only when each of its files holds one decision; a skill counts only when it is
  installed, and for mockups only when it builds something to look at: one that gives design advice does not.
- **Competitor notes in git**: they record what the others have and this product does not. "no" when the
  repository is public or may become so.

Show at most five lines: the sections by name; where specs go; whether the notes stay out of git and why;
and the rows you had to guess. The rest is in the file. Ask: "Shall I write the files with these?"

## Write

- `docs/agents/grill-spec.md` from [setup.template.md](setup.template.md);
- `README.md` in the competitor folder from
  [competitors-readme.template.md](competitors-readme.template.md);
- one file per competitor with every section title in order. File what you read under its section, each
  claim with its source and month; what you looked for and could not read goes in **Not found**. A
  section with nothing says "Nothing recorded yet.". Name a counterpart in this product only where you
  have seen it here;
- `.grill-spec/` in `.gitignore`, **and the competitor folder on its own line when its notes stay out of
  git**;
- a pointer in `CLAUDE.md` or `AGENTS.md`, whichever exists, `CLAUDE.md` when both do: "Specs: the
  `grill-spec` skill, set up in `docs/agents/grill-spec.md`." Put it with the project's own working rules.

Prepare no drafts anywhere else. Leave the braces and the guidance of the templates out of the files. Keep
existing competitor notes: map their sections to the agreed ones and change nothing else without asking.
Commit nothing.

**Check before you say it is done**: `grep -rn '[{}]'` finds no leftover of a template; every path the
files name opens from this project's root; and when the notes stay out of git,
`git check-ignore <competitor folder>/README.md` prints the path.

Then finish, in three lines: it is ready and uncommitted; the first command to try, spelled as this agent
calls it (`/grill-spec`, `/grill-spec:grill-spec` as a Claude Code plugin, `$grill-spec` in Codex,
`$grill-spec:grill-spec` as a Codex plugin, `@grill-spec` in OpenCode); and an offer: "Give me one question
you are facing, and I'll show you what the others do." Say how many agents that can start: two, plus one
for each competitor.

When they give one, run it as *Benchmarks* in the `SKILL.md` of the `grill-spec` skill says; it is
installed beside this one. Show the answer in at most 120 words.
