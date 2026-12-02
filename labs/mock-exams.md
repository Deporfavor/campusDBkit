# Mock exams · CampusDB

| | Covers | Command | Time |
|---|---|---|---|
| **Mock exam 1** | Lab 1 Meet the database · Lab 2 Build CampusDB | `labctl exam 1` | 45 minutes |
| **Mock exam 2** | Lab 3 Lock it down · Lab 4 Defend it | `labctl exam 2` | 45 minutes |

Each exam has **20 scenario questions** (situations from the CampusDB server, the registry, finance and the student portal), all multiple choice, **1 mark each**. Closed book. Keep a second terminal with MySQL open if your lecturer allows it.

## How to sit the exam

```bash
labctl exam 1
```

![What the exam screen looks like](img/exam-screen.svg)

| To... | Type |
|---|---|
| answer | `a`, `b`, `c` or `d`, then Enter. It is saved at once and the next question appears |
| move | Enter = next · `p` = previous · a number (e.g. `12`) = go to that question |
| change an answer | go back to the question and type another letter (`x` clears it) |
| mark a question to come back to | `f` (flag) |
| see all your answers | `r` (review) |
| hand in | `s`, then type `SUBMIT` |
| take a break / leave | `q` saves everything. Run `labctl exam 1` again to carry on |

- **Nothing is lost.** Every answer is saved the moment you type it, even if the codespace disconnects.
- **No marks are taken off** for wrong answers, so answer every question.
- **Your options are shuffled.** Your neighbour's "B" isn't your "B", so don't compare.
- After `SUBMIT` your answers are locked.

## Hand it in

After `SUBMIT`, labctl shows one file: `my-work/exam/campusdb-mock1_<your-username>.json`.
Right-click it in the Explorer > **Download**, then upload it to the course page, just like your evidence files.
Don't edit it: it carries an integrity stamp, and your lecturer's marker flags files that were changed after submission.

`labctl exam 1 --receipt` shows what you handed in. Your lecturer has the answer key; it's not in this kit.
