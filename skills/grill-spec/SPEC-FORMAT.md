# Spec format

The reader is an agent or a person who knows nothing of this session. One spec is one change that
can be reviewed at once: if it is larger, propose the split before writing.

Sections, in order:

1. **Why** - who needs it and what goes wrong today.
2. **What** - the behaviour, including the edge cases the interview settled. When the feature has a
   screen, the approved sketch: copy it beside the spec, or into `docs/specs/` when the spec is an issue,
   and link it. It shows the intent; the project's own components are what gets built.
3. **Out of scope** - what was considered and left out.
4. **Who it touches** - the roles, and what changes for each.
5. **Acceptance criteria** - each one checkable by someone who was not here.
6. **Verification plan** - how to check it, ending with the last step the setup names.
7. **Decisions** - each decision with its reason, and the competitor evidence where it decided.

Then the closing lines the setup asks for.

What makes it buildable: the glossary's terms verbatim, every user-facing string written out in each
language the setup lists, and no dependency on work that is not finished.
