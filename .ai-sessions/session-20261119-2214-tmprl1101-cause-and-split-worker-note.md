# Session Summary: TMPRL1101 Cause and Split-Worker Note

**Date**: 2026-11-19
**Duration**: not tracked
**Conversation Turns**: three dialogs answered by the owner (three questions, then two, then one); the rest was direct work in the main session
**Estimated Cost**: not tracked
**Model**: claude-fable-5-2

## Key Actions

- The owner asked whether the build knew the public rule page for `TMPRL1101` and what to do with it.
  The owner ruled three things in: a link plus one paragraph, a test before any change to the "depends on timing" wording, and a short note on separate Workflow and Activity Workers.
  The owner ruled deeper interpreter and logging detail out as too far into the weeds.
- Rule page link: the first `TMPRL1101` mention in the root README, the primer, the exercise 02 README, and part 3 links `https://github.com/temporalio/rules/blob/main/rules/TMPRL1101.md`.
- Rule page paragraph (exercise 02 and part 3): the page lists five causes.
  The paragraph names three of them and says the page frames the CPU-bound and blocking-call ones as Workflow code.
  It then says the capture shows a blocking sleep in an `async def` Activity on the same Worker producing the error.
- Scratch test, outside the repository, on `temporalio` 1.33.0 and Python 3.14.3 against the dev server.
  The SDK runs a Workflow activation on a thread and counts the 2-second limit with `asyncio.wait_for` on the Worker's event loop.
  With the loop never held, 300 Workflows that return at once logged no `TMPRL1101`.
  With the loop held as an activation started, 20 Workflows per hold length gave 20 of 20 at 3.0, 2.5, and 2.1 seconds and 0 of 20 at 1.9 and 1.5 seconds.
  In every hit the activation had finished in under 2 milliseconds, and every Workflow completed after a retried Workflow Task.
  In a flood with the exercise 02 shape (2.5-second holds, 0.3-second gaps) two runs logged 4 and 5 errors among 1,490 and 1,340 Workflows.
  The same flood with 1.5-second holds logged none among 1,640.
- The owner chose to state the cause with the test figures.
  Exercise 02 and part 3 now say the SDK counts the 2 seconds on the Worker's event loop, give the 2.1 and 1.9 second results, and say a run may show the error once, several times, or not at all.
  The root README bullet and the primer bullet carry the cause in two lines.
- Split-Worker captures, all on 2026-11-19, practice code, default starter options, a fresh dev server per run.
  One Worker registered only the three Workflows and two registered only the Activities.
  Three bad floods failed 18, 15, and 14 receipts.
  In all three the helper counted no Workflow Task timeouts, the largest first Workflow Task took 111 to 149 milliseconds, and the slowest receipt took 12.40 to 12.80 seconds.
  In all three one Activity Worker held every failed Activity, and the bad run's `ActivityTaskStarted` event for `get_location` carried that Worker's identity.
  A healthy flood on the same layout completed 500 of 500.
  A flood the same day with both roles on each of two Workers failed 20 receipts, with 80 Workflow Task timeouts on one identity.
- The exercise 06 README and part 7 gain a subsection before the Conclusion that reports those floods.
  It quotes the two `--by-identity --summary` lines of the first flood and gives the range across the three.
- The owner asked whether the finding needs a new exercise.
  The answer given was no: receipts still failed, the same tools named the frozen Worker, and the fix did not change.
  The owner then chose to keep the note as a report, with no script for the layout in the repository.
- `CLAUDE.md` and `docs/drafts/smell-reports.md` record the link, the cause, the test figures, and the note.
- Gates: `just preflight` passed and `just lint-keyboard` is clean.
  A whole-repository Vale run before and after the change reads 183 alerts both times, with no new alert.
  `just check` and `just check-practice` exit 0, with 119 root tests passed.

## Prompt Inventory

| Prompt/Command | Action Taken | Outcome |
|---|---|---|
| Question: did the build know the rule page | Fetched the page, read the SDK's detector code, and reported what the repository already said | Three follow-up questions put to the owner in one dialog |
| Answer: link plus a paragraph | Linked the first mention in four files and wrote one paragraph in two | Done |
| Answer: run a test, then report | Ran the scratch test and reported the figures before changing the wording | The owner chose the cause with figures |
| Answer: short note with one capture | Ran three bad floods, one healthy flood, and one combined flood, then wrote the note | Done |
| Question: is a new exercise needed | Answered no with three reasons and asked what to do with the note | The owner kept the note as a report |

## Efficiency Insights

**What went well:**
- The test ran hold lengths on both sides of the 2-second limit, so the result names a threshold and is more than one hit.
- A control run with the loop never held and a run with slow Workflow code showed that the detector still works as the rule page describes.
- Three split floods and a same-day combined flood let the note give a range and a comparison from the same day.

**What could improve:**
- A filter that matched Vale output to changed lines by a suffix of the path compared the exercise 06 README against the root README's lines and reported no hits.
- Two new sentences with a possessive tripped `MasonBase.SentenceCapitalization` and needed new wording after the first lint.

**Course corrections:**
- The owner ruled out interpreter and logging detail, so the work narrowed to the rule page, the timer, and the split layout.
- Self-review narrowed three claims: the rule page frames two of the three named causes as Workflow code, the healthy flood ran on the same layout with different processes, and the helper's zero covers receipt Workflows only.

## Process Improvements

- Match lint output to a changed file by its full path.
- Write "the output of the helper" where a possessive on a common noun would start a false sentence split.
- Bracket a suspected threshold with runs on both sides of it before prose names the threshold.

## Observations

- The test covers one SDK version on one machine.
  The exercise 02 captures are consistent with it and are not a run of it.
- The scripts that started the split Workers and ran the test stay outside the repository, so a reader cannot rerun either from the repository.
  The note says so for the split layout.
- The note states readings and teaches no layout lesson; the fix stays the one in Part D of exercise 06.
- No `TMPRL1101` line appeared in any split or combined flood log.

## Suggested Skills for Next Session

- `content-design:style-linting`: for any prose change that comes out of the owner's review.
- `temporal:temporal-developer`: if the owner later asks for a Worker role switch in exercise 06.
