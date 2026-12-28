# Grill Spec setup

Read by `/grill-spec`. Edit it by hand, or run `/setup-grill-spec` again.

## Product

{What it is, who uses it, who pays for it: three or four lines.}

**Areas**: {comma-separated list}

## Competitors

| Competitor | File | Areas | Read from | Why it is here |
|---|---|---|---|---|
| {name} | `{Name}.md` | {names from the list above, exactly as written there} | {documented, or light} | {one line} |

**Not covered**: {areas no competitor covers, or "none"}. Questions about them run without a benchmark.

## Way of working

| Setting | Value |
|---|---|
| Interview language | {the language the user writes in. Default: that} |
| Languages of the interface | {every language user-facing text ships in. Default: the one found} |
| Requests come from | {where, and the command or path to read one. Default: GitHub issues when the remote is GitHub, else the user's message} |
| The spec goes to | {one place. Default: the issue, rewritten; else `docs/specs/<date>-<slug>.md`} |
| Spec format | {"default", or the path of the project's own template. Default: "default"} |
| Closing lines of a spec | {text every spec ends with. Default: "none"} |
| Last verification step | {who checks the finished work, and where. Default: "the user tries it in the running product"} |
| Branch | {name pattern and what it is cut from. Default: "none", the current branch} |
| Glossary | {path. Default: the one found, else `GLOSSARY.md`, created with the first term} |
| Decision records | {folder. Default: the one found, else `docs/adr/`, created with the first record} |
| Wording rules | {where the project's rules on terms and style are. Default: "none"} |
| Competitor notes folder | {path. Default: `docs/competitors/`} |
| Competitor notes in git | {"yes" or "no". Default: "yes" in a private repository, "no" in a public one} |
| Notes are current for | {Default: 6 months} |
| Benchmark model | {a name the agent tool accepts. Default: the one running this session} |
| Competitor model | {a name the agent tool accepts. Default: the next cheaper one that can search the web} |

## Hand-offs

| When | Use |
|---|---|
| The spec is approved | {the installed skill or command that builds from a spec. Default: "nothing"} |
| A screen needs a mockup | {an installed skill that builds mockups. Default: "the built-in sketch"} |
