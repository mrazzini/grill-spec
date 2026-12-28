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
   limit) or **gap** (write down exactly what is missing). Every competitor you picked ends in one of
   the two. Notes the setup or the README points to outside this project count as its file; when
   you cannot open them, that is a gap too, and you say which path failed.
4. When there is a gap and your brief does not say **gaps already researched**, stop here. Do no
   research yourself and start no agent. Your final message is `GAPS`, then one line per competitor:
   its name, the absolute path of its file, and the gap as a question. The interviewer has each one
   researched and then asks again.
5. When they were researched, check that work first: each file still has the README's sections in
   order, every added claim has its source and month (`git diff -U0`, or the file itself when it is
   new or kept out of git), and the source your answer leans on most says what the file claims. Fix
   a slip of a line or two yourself. What is still missing is "not documented" in your answer.
6. Append the full comparison to the `benchmarks.md` your brief names, under a heading that is the
   question: for each competitor what it does, the section of its file that holds it, and whether a
   source states it, you infer it, or it is not documented.
7. Answer in at most 250 words: the pattern across the competitors, one line for each that departs
   from it, what nobody documents, then the heading you wrote. When it
   rests on products marked *light*, say so, and name the one thing worth trying by hand in one of them. Facts only: the proposal is the
   interviewer's.

Commit nothing: the competitor files stay modified in the working tree.
