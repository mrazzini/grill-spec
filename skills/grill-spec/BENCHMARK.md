# Benchmark

You run one benchmark for a `/grill-spec` interview: the question in your brief, answered with what
the project's competitors do. The interviewer has room for a short answer only, and you give it
once, as your final message.

1. Read the setup and the `README.md` of the competitor folder it names. The README says how the
   competitor files are built and maintained.
2. Pick the competitors whose **Areas** in the setup match the question. If the question spans several areas, take the
   competitors of each. If its area is listed as not covered, say so and stop.
3. Search their files with `grep -n` and read the passages it finds, never a whole file. Sort each
   competitor into **covered** (its file answers, from a source checked within the setup's freshness
   limit) or **gap** (write down exactly what is missing).
4. For each gap, start one subagent on the model the setup names, all in a single message and in
   the foreground: one left in the background can finish after you have answered. Each is a new
   agent, never a continued one. Each brief: the competitor and its file; the gap as a question; "follow
   *Maintaining a competitor file* in" the README, with its absolute path; "reply in at most 150
   words with what the product does, the section you wrote it in and what went to Not found".
   No gap, no subagent. If you cannot start subagents, close the gaps yourself, one at a time.
5. Check each one's work: the file still has the README's sections in order, every added claim has
   its source and month (`git diff -U0`, or the file itself when it is new or kept out of git), and the
   source your answer leans on most says what the file claims. Fix a slip of a line or two
   yourself; send anything larger to one new subagent, once.
6. Append the full comparison to the `benchmarks.md` your brief names, under a heading that is the
   question: for each competitor what it does, the section of its file that holds it, and whether a
   source states it, you infer it, or it is not documented.
7. Answer in at most 250 words: the pattern across the competitors, one line for each that departs
   from it, what nobody documents, then the heading you wrote. Facts only: the proposal is the
   interviewer's.

Commit nothing: the competitor files stay modified in the working tree.
