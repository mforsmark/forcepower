# Forcepower: Lessons

Read when a lesson is to be written, or when the project's lessons file is over its size at a Session pause or at Finish.

**The file** is `docs/forcepower/lessons.md` in the project: what this project has taught a build session that the next plan's session would otherwise get wrong again. A missing file is created with this header and nothing else above the lessons:

```
# Lessons

Read by Forcepower when a build session starts. One lesson per line. In a merge conflict, keep every line from both sides.
```

A file the user has edited is read as it is, and a new lesson goes at its end.

**A lesson** is one line, `- <date> <diagnose | correction | process> (<plan file name>): <the lesson>`, the file name being the Tiny record's in Tiny mode. The lesson is at most 40 words and says what goes wrong and what to do instead. It never holds a person's name, a password or key, or anything about an identifiable person; a lesson from a correction paraphrases where the user's words name a person.

**What writes one:**

- **Diagnose**, when a hypothesis is confirmed after one or more were disproved and the cause lies outside this task's diff since its base: in the project's tools, its test set-up, existing code or a convention. A first hypothesis confirmed, a cause in the task's own new code, or a bound reached writes none.
- **A repeated correction**, always: the misreading and the right reading.
- **The process check**, at a Session pause or at Finish, for a recurring slip, as that check says.

**Writing it:**

1. Search the file for the same cause; write no second line for it.
2. Append the line with the file tools and commit `docs/forcepower/lessons.md` alone, by exact path, with the message `Lesson: <the lesson>`.
3. Tell the user in one line opening "Lesson noted:", in plain words: in the task's step 8 line, the repeated correction's closing line or the process-check line; when the Diagnose began at Finish or the Tiny finish, in the next message to the user.

**Size.** The file holds 20 lessons. Over 20 lines starting `- ` at a Session pause or at Finish, add one line after the process-check line naming the lesson proposed for dropping (the oldest, or one a later lesson makes unnecessary) and ending "say drop to remove it". On "drop" in this session, remove that line and commit by exact path. Nothing is dropped otherwise, and the proposal comes back at the next check while the file is over 20. No proposal at a Session pause that found a Chain line. Nor at one that drives: its next session may already be writing.
