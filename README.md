# Grill Spec

A spec interview where every question arrives with what your competitors do.

You bring a feature. An agent asks you one question at a time. Each question comes with how the
other products in your market handle that point, and with a proposal you can accept with "yes". At
the end you have a spec that another agent, or a colleague, can build from alone.

> **Status: 0.1, early.** The setup and one benchmark have run on one real project. A full interview has not.

## How it works

1. **Set it up once per project.** `/setup-grill-spec` reads your repository, proposes who your
   competitors are, and agrees with you what to compare. You choose; it does the looking.
2. **Grill a feature.** `/grill-spec <issue or idea>` starts the interview.
3. **Benchmarks run behind the questions.** An agent looks in your competitor notes first and goes
   to the web only for what they lack.
4. **The notes stay.** Each competitor has one file in your repository. Every claim has its source
   and the month it was checked, and what nobody documents is written down too. The next feature
   starts from there.
5. **You get a spec**, plus the glossary terms and decision records settled on the way.

## Install

Claude Code:

```bash
claude plugin marketplace add mrazzini/grill-spec
```

```bash
claude plugin install grill-spec@grill-spec
```

Installed as a plugin, the commands are `/grill-spec:setup-grill-spec` and `/grill-spec:grill-spec`.

The skills are plain Markdown, so you can also copy the two folders in `skills/` into your agent's
own skills folder. Keep them side by side. Only Claude Code has been tried.

## Before you start

- **It costs tokens.** In our first test the setup took about 200,000 tokens with six competitors, and
  the first benchmark about as many with three. A question the notes already answer costs far less.
- **It searches the web.** The agents are told to keep your project's name, customers and unreleased
  plans out of their searches. That is an instruction, not a technical barrier.
- **The notes can be sensitive.** They show what others have and you do not. The setup offers to
  keep them out of git, and recommends it for a public repository.
- **It reads public documentation only.** Competitors that hide theirs behind a login make poor
  entries.

## What it writes in your project

| Path | What it is |
|---|---|
| `docs/agents/grill-spec.md` | your settings, editable by hand |
| `docs/competitors/` | one file per competitor, and the rules for keeping them |
| `.grill-spec/<feature>/` | the working notes of one interview, not in git |

## Credits

The interview grew out of [Matt Pocock's skills](https://github.com/mattpocock/skills), mainly
`grilling` and `domain-modeling`. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). This project
is independent of his.

MIT licensed.
