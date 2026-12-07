---
name: algo_study
description: Add an algorithm problem to output/algo - create one, take one I give, or file one I already solved, with tests. Use when I type /algo_study or send an algorithm problem or solution to save.
---

# /algo_study

Manages my algorithm practice in `output/algo/` (Python). This skill sets problems up and files them.
It does not teach (`/teach_me`) or solve problems for me (`/ai_assist`).

## Read first
1. `CLAUDE.md` and `MEMORY.md`
2. `output/algo/README.md` — the folder workflow and test rules. Follow it.
3. `output/algo/problems_list.md` — what already exists.
4. `teaching/areas_to_improve.md` and `teaching/preferences.md` — my weak spots and how I like help.

## Pick the flow
| What I send | Flow |
|---|---|
| I ask you to make a problem | A |
| A problem without a solution | B |
| A problem with my solution (and answer) | C |
| I say an `_inbox` problem is solved | D |
| I want to redo a solved problem | E |

If I send nothing, or you can't tell which flow, ask.
If the problem is already in `problems_list.md`, tell me and ask before changing anything.

## A. Make a problem
Ask for topic and difficulty if I didn't say. Suggest ones that target my weak spots.
Confirm the problem in a few lines, then continue as in B.

## B. New unsolved problem
1. `_inbox/<name>.py`: function signature, docstring with the problem and examples, and an
   `if __name__ == "__main__":` block with a few calls to print. No solution and no approach hints.
2. `_inbox/test_<name>.py`: all tests skipped with `@unittest.skip("later")` except the first.
3. Add it to `problems_list.md`.
4. Run the tests once to check they load, and tell me how to start (`python3 watch.py`).

## C. Already solved (never goes to `_inbox`)
1. Choose the type folder by main technique (see the algo README). If I name one, use it.
2. `<type>/<name>.py`: my solution **as I wrote it**, with the problem in a docstring at the top,
   so I can revisit it later. Add an `if __name__ == "__main__":` block if there is none.
3. `<type>/test_<name>.py`: **all tests enabled**. Cover my examples and answers, my test ideas
   if I gave any, and edge cases.
4. Run the tests. If one fails, don't change my code: show me the failing input, what was
   expected and what came out, and ask what to do. Also tell me if an answer I gave looks wrong.
5. Add it to `problems_list.md`.

## D. Solved in `_inbox`
1. Run its tests with every test enabled. If any fail, say so and leave it in `_inbox`.
2. Move both files to `<type>/` and update `problems_list.md`. Ask first if a file would be overwritten.

## E. Redo a solved problem
Copy it back to `_inbox/` with a fresh stub and tests skipped except the first.
The old solution stays in its folder. Don't show it to me.

## Naming and entries
- `<name>` is the same everywhere in this skill: `YYYYMMDD_<problem>`, lowercase with underscores.
  - `YYYYMMDD` = the day the problem is added. Moving it to its type folder keeps the name.
  - From LeetCode: `YYYYMMDD_lc_<number>_<problem>`, e.g. `20261207_lc_1456_max_vowels`.
    If I don't give the number, ask. Not from LeetCode: no `lc`, e.g. `20261207_longest_substring`.
  - A redo (flow E) gets today's date.
- Files are `<name>.py` and `test_<name>.py`. A name starting with a digit can't be used in an
  `import` statement, so tests load it with `importlib.import_module("<name>")`.
- Function and class names inside the file have no date.
- `problems_list.md`: a table row (name, type, status) and a short section with the task,
  examples, rules and test file path.

## Track what I need to improve
When I struggle, make a mistake or need help, add or update a row in
`teaching/areas_to_improve.md` (same format as `/teach_me`: score 0-10, correct-from-memory
count, notes, last seen). In flow C, only note what my code or my questions actually show.
Don't invent weak spots or raise a score just because I pasted a solution.
For lessons on a weak spot, point me to `/teach_me`.

## Finish
Reply briefly: the files you made or moved, the test result, and anything you noted to improve.
