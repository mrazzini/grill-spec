# Grill Spec

A spec interview where every question arrives with what your competitors do.

You bring a feature. An agent asks you one question at a time. Each question comes with how the
other products in your market handle that point, and with a proposal you can accept with "yes". At
the end you have a spec that another agent, or a colleague, can build from alone.

> **Status: 0.1, early.** Tried on three real projects, business software and a consumer app. What
> changed is in the [changelog](CHANGELOG.md).

## How it works

1. **Set it up once per project.** The setup reads your repository, proposes who your
   competitors are, and agrees with you what to compare. You choose; it does the looking.
2. **Grill a feature.** Give it an issue or an idea and the interview starts.
3. **Benchmarks run behind the questions.** An agent looks in your competitor notes first and goes
   to the web only for what they lack.
4. **The notes stay.** Each competitor has one file in your repository. Every claim has its source
   and the month it was checked, and what nobody documents is written down too. The next feature
   starts from there.
5. **You see it before it is specified.** When the feature has a screen, the agent draws it in your
   product's style, and you click through it and correct it.
6. **You get a spec**, plus the glossary terms and decision records settled on the way.

## Install

### Any agent

Works for Claude Code, Codex, OpenCode, Antigravity and the others the
[skills installer](https://github.com/vercel-labs/skills) knows. Run it in your project; it asks which
agent you use:

```bash
npx skills add mrazzini/grill-spec
```

Take both skills. Update later with `npx skills update`.

### As a plugin

Claude Code:

```bash
claude plugin marketplace add mrazzini/grill-spec
claude plugin install grill-spec@grill-spec
```

Codex:

```bash
codex plugin marketplace add mrazzini/grill-spec
codex plugin add grill-spec@grill-spec
```

Choose one way per agent: with both you get every skill twice.

### Start it

| Agent | Set up a project | Interview a feature |
|---|---|---|
| Claude Code | `/setup-grill-spec` | `/grill-spec <idea>` |
| Claude Code, as a plugin | `/grill-spec:setup-grill-spec` | `/grill-spec:grill-spec <idea>` |
| Codex | `$setup-grill-spec` | `$grill-spec <idea>` |
| Codex, as a plugin | `$grill-spec:setup-grill-spec` | `$grill-spec:grill-spec <idea>` |
| OpenCode | `@setup-grill-spec` | `@grill-spec <idea>` |
| Antigravity | `/setup-grill-spec` | `/grill-spec <idea>` |

### What has been tested

| Agent | Installs | Setup run to the end | Interview |
|---|---|---|---|
| Claude Code | yes | yes | yes, on one feature |
| Codex | yes | yes, except the trial benchmark | not yet |
| OpenCode | yes | not yet | not yet |
| Antigravity | files land in the right folder | not yet | not yet |

Tried it somewhere else? Please open an issue and say how it went.

## Before you start

- **It costs tokens.** In our tests on Claude Opus, at API list prices, the setup came to 3 to 5 US
  dollars for five or six competitors, and a benchmark that had to research several of them to 2 or 3.
  A question the notes already answer costs far less.
- **Use a capable model.** The setup is a short conversation. A small model may rush through it.
- **It searches the web.** The agents are told to keep your project's name, customers and unreleased
  plans out of their searches. That is an instruction, not a technical barrier.
- **The notes can be sensitive.** They show what others have and you do not. The setup offers to
  keep them out of git, and recommends it for a public repository.
- **It reads public pages only.** Business software often has a public manual, and the answers are
  exact. Small consumer apps mostly have a store page, release notes and reviews: you learn what they
  offer and what their users complain about, less how they work inside. Trying them yourself helps.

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
