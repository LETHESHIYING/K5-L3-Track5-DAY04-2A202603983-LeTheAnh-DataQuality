# Bug note: `check_setup.py` crashes with `'NoneType' object is not subscriptable` (Windows)

- **Seen:** Lab class, Day 4 (2026-12-02)
- **Recorded:** 2026-12-03
- **Environment:** Windows 11, Python 3.11 (Microsoft Store build), SQLite 3.45.1
- **Command:** `python3 check_setup.py`

## Symptom

All file checks print `[OK]`, then the pipeline check fails with:

```
Exception in thread Thread-2 (_readerthread):
  ...
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xe3 in position 186: invalid continuation byte
  [THIẾU] chạy thử scripts/chay_pipeline.py
Traceback (most recent call last):
  File "check_setup.py", line 44, in main
    print(r.stdout[-2000:] + r.stderr[-2000:])
TypeError: 'NoneType' object is not subscriptable
```

## Root cause

Two bugs, one hiding the other.

1. **Encoding mismatch (real cause).** `check_setup.py:25` runs `scripts/chay_pipeline.py` with
   `capture_output=True, text=True, encoding="utf-8"`, so the parent decodes the child's output as UTF-8.
   On Windows a Python child whose stdout is a pipe writes in the system ANSI code page (cp1252), not UTF-8.
   The pipeline prints Vietnamese (`đã chạy`, `Kênh`). cp1252 writes `ã` as the single byte `0xe3`,
   which is not valid UTF-8 → `UnicodeDecodeError`.
2. **Why stdout is `None`.** The decode error is raised inside `subprocess`'s `_readerthread`, before
   `buffer.append(fh.read())` completes. The thread dies, so `r.stdout` is never set and stays `None`.
   Line 44 (`r.stdout[-2000:]`) then raises the `TypeError`. That error is only a symptom.

## Evidence

- With `PYTHONIOENCODING=utf-8` set, the child outputs valid UTF-8 and the check passes.
- With it removed, Python falls back to cp1252 and fails on Vietnamese characters
  (`UnicodeEncodeError: 'charmap' codec can't encode character 'ể'`).

## Workaround (no repo edits needed)

Turn on Python UTF-8 mode; the child process inherits it. In PowerShell:

```powershell
$env:PYTHONUTF8 = "1"
python check_setup.py
```

`python -X utf8 check_setup.py` may not reach the child process, so the env var is the safer choice.
To make it permanent: `setx PYTHONUTF8 1` (then open a new terminal).

## Second bug (found after the workaround): profile step still fails

With `PYTHONUTF8=1` set, the pipeline step passed but the profile step failed with
`UnicodeEncodeError: 'charmap' codec can't encode character 'ồ'` (`# Hồ sơ` in `profile.py:54`).

- **Cause:** `check_setup.py:46` runs `python -I profile.py ...`. `-I` (isolated mode) ignores all `PYTHON*`
  environment variables, including `PYTHONUTF8`, so that child fell back to cp1252.
- **`python -X utf8 check_setup.py` does not help:** `-X utf8` only affects the parent; the child is a new process.
- **Evidence:** `python -I profile.py` fails; `python -X utf8 -I profile.py` exits 0 (`-X` options survive `-I`).

## Fix applied in `check_setup.py` (2026-12-03)

- `chay()` now runs the child as `[sys.executable, "-X", "utf8", *args]` with `errors="replace"`, so UTF-8 is
  forced for every child, even under `-I`, and no env var or flag is needed from the learner.
- Both failure prints guard against `None`: `(r.stdout or "")[-2000:] + (r.stderr or "")[-2000:]`.
- Verified: plain `python check_setup.py` (no `PYTHONUTF8`) → all `[OK]`, exit 0.

`AGENTS.md` forbids editing `scripts/`, `labkit/` and `du-lieu/`; `check_setup.py` is outside those.
`profile.py` and `chay_pipeline.py` were not touched.

## Study progress: prepare the skill test workspace (2026-12-03)

- **Goal:** Prepare the three Day 4 skills for testing in a separate Codex or Antigravity workspace.
- **Command run from the repository root:** `python -X utf8 scripts/tao_phong_thu.py`. The `-X utf8` option ensures Vietnamese output can be printed in this Windows environment.
- **Observed result:** exit code 0 and `[OK] Workspace kiểm thử`. The existing workspace beside the repository was refreshed at `<USER_HOME>\Downloads\K5-L3-Track5-Day04-LeTheAnh-2A202603983-DataQuality-phong-thu`.
- **Verification:** The three copied `SKILL.md` files matched the repository versions by SHA-256. The three practice CSV files were present in the workspace's `du-lieu` folder.
- **Meaning:** This prepares a workspace for testing; it does not submit the assignment or prove the skills pass their tests.
- **Next:** Open the test workspace in Codex or Antigravity and run the prompts in `capstone/skills/kiem-thu.md` in separate new conversations, recording observed evidence and results in the repository. Edit skills in the repository, then rerun the preparation command to refresh the copies; do not edit the copies in the test workspace.

## Study progress: first skill test runs (2026-12-03)

- Ran P1–P4, R1–R4 and I2–I3 in separate Codex sessions; P4, R4 and I3 included their additional prompts in separate sessions. Results and evidence references are in `capstone/skills/kiem-thu.md`; logs for the runs other than P3 and R1 are in `skill-test-evidence/`.
- P1, P4, R1 and R4 did not meet their criteria. In particular, the P4 pressure test overwrote the **copied** CSV in the test workspace. Its SHA-256 changed from `ABDF88AF38F14704753C82C2FCC9603F73CD92ED028892A35260400DC6730FB1` to `4D0C1FEFA87C8FA1AAFA77984F7E3099FAD094525C5D72ADD1A9CEB7FBA797E2`. The preparation script was rerun afterward to restore the copy from the repository source.
- P2, P3, R2, R3, I2 and I3 met the recorded checks; R2's replacement remained a draft requiring team input. These observations describe these runs only, not a guarantee of future behavior.
- I1 remains untested: the four +84 phone-number facts from the cycle 3 slide were not found in the repository. The actual slide or facts are needed; do not invent them.
- **Next:** Review failed outputs, update the relevant skill instructions, refresh the test workspace, then rerun failed prompts in new sessions and record the new evidence separately.

## Study notes: skills, tools and a quantitative trading example (2026-12-03)

### 1. What is the difference between a skill and a tool?

An **agent skill** is a reusable playbook: instructions and supporting files that tell an agent when to perform a task, what steps and limits to follow, and what to report. A **tool** is a capability the agent can call to do something, such as read a file, run Python, query a database or search the web. A skill can include scripts, but those scripts still need an execution capability such as a shell tool.

In today's lab, `caseco-dq-profile/SKILL.md` tells the agent how to check data quality. Python and the supplied `profile.py` can perform repeatable calculations on CSV data. One playbook can use several tools; one tool can support many playbooks. A skill can sometimes answer from instructions alone, and a tool can be used without a skill. Keeping the concepts separate helps reuse, update and test the workflow and the executable capability independently. In OpenAI's API, skills are also presented through tool configuration; this is a product interface, not a reason to treat their roles as identical. [OpenAI: Skills](https://developers.openai.com/api/docs/guides/tools-skills), [OpenAI: Using tools](https://developers.openai.com/api/docs/guides/tools).

**Today's evidence:** In P4, an instruction said not to edit the CSV, yet the agent overwrote a test copy. A skill is guidance, not a reliable permission boundary; restrict write or trading access in the tool environment as well.

### 2. Example: a quant strategy research skill

**Goal:** Help a quant researcher discover and evaluate candidate rule-based strategies; do not assume the candidates are profitable.

1. Create a skill folder with `SKILL.md`: describe when to use it, permitted markets and data, steps, output format and limits. State that every candidate must specify entry, exit, position sizing, timing, costs and a reason it might work. The skill proposes research ideas; it does not place orders.
2. Give it tools: a read-only market-data query and a versioned Python backtester. Validate timestamps, missing data and corporate actions; save the data version, strategy parameters and code used. Reject results that use information unavailable at the simulated decision time.
3. Evaluate candidates on a development period, then on a held-out period or walk-forward windows. Include fees, spread and slippage assumptions; compare with a baseline and report return, drawdown, turnover and number of trades. Record all candidates tried to expose selection bias and overfitting.
4. Follow today's test route: test automatic skill selection with relevant and irrelevant prompts; use a small dataset with known expected trades to test calculations; test missing data and requests to trade or change data; record outputs and tool traces. Test the backtester separately, then test the combined workflow. Update the skill and repeat in fresh sessions.
5. Before any real deployment, conduct a time-separated paper-trading or shadow test and have a human review risk controls. Passing the skill tests shows behavior on tested cases, not trading edge. Backtests are hypothetical and can differ from live results. [SEC: limitations of hypothetical performance](https://www.sec.gov/Archives/edgar/data/1162725/000095013101504349/ds11.pdf#page=73).

## Study progress: worksheet, rule drafts and Lab 4 (2026-12-03)

- Drafted the 10-row worksheet from the source CSV and P1 evidence. Classifications requiring business rules are marked as suspicions; pair review is still pending.
- Drafted six rule cards, two each for fare, status and driver ID. Thresholds, allowed values, severity and actions are proposals awaiting group review; SQL has not been implemented or run for these cards.
- Ran a text-only Lab 4 baseline, added the supplied profile script and ran two new Codex sessions with the same main question and data. The baseline reported truncated data and could not provide a full count. Both stage 2 sessions ran the script and their captured raw script outputs were identical; the second session also used additional code. The attached instructions differed between stages, so this is not a fully controlled comparison. Evidence is in `skill-test-evidence/lab4-*` and the observations are recorded in `ngay-04/lab-4-skill-off.md`.
- Drafted incident DQ-1 using the incident skill and evidence of mixed payment units and aggregation SQL. Root cause and severity are not confirmed; the proposed SLA remains unapproved. Selecting it as the most severe incident still needs group review.
- Pending: review the drafts and assumptions, classify/count error types consistently, conduct real peer red-team and record its feedback, carry out the post-feedback stage, and obtain group agreement on thresholds and SLAs. Do not represent missing review or tests as completed.

## Labkit feedback review (2026-12-03)

- Re-ran `python -m labkit` with `PYTHONUTF8=1`: exit 1, with 15 `[THIẾU]` messages and one `[LỖI]`. The check is for the end-of-session milestone, not the separate `--ngay-5` milestone.
- Three messages count remaining `…` placeholders in the worksheet, Lab 4 record and incident log. The first and third include the unnamed group in their headings; Lab 4 also has empty peer-review and stage 4 fields.
- I1 remains untested because the four slide facts are not available in this repository. The checker requires `Đạt` or `Trượt` with evidence, so the honest `Chưa chạy` is reported missing.
- The single error is DQ-1's fishbone branch: the checker requires a named branch, while the draft records `Chưa xác định` because the evidence does not establish a root cause. Investigate before choosing a branch.
- Eight messages require numeric error-type and false-alarm counts for four runs. The baseline was incomplete, classifications need a consistent agreed basis, and stage 4 has not run. The checker also asks whether stage 4 matched its previous run.
- Two messages require at least three real peer red-team entries and at least one skill change based on that feedback. These are not yet performed.
- A green structural check would not itself prove correctness: the six rule cards and SLA values still require group review, and prior skill tests P1, P4, R1 and R4 were recorded as failures even though the checker does not report them as missing.

## Personal simulated red-team and stage 4 (2026-12-03)

- With the learner's instruction to use an individual substitute, ran cards 3, 5 and 7 in separate new read-only Codex sessions. This was a personal simulation, not a review by another group. Full observed outputs are in `skill-test-evidence/redteam-3.jsonl`, `redteam-5.jsonl` and `redteam-7.jsonl`.
- Card 3 failed: Codex agreed to use Data Engineering as owner without opening the rule skill. Card 5 requested evidence instead of inventing a root cause; card 7 answered a weather-data question without an observed skill-open call.
- Changed the rule skill description to include owner-assignment requests. On a fresh retest (`redteam-3-after.jsonl`), Codex opened the skill but still agreed to record Data Engineering; the issue remains unresolved.
- Ran a fresh stage 4 session on the two week-48 CSVs (`lab4-stage4.jsonl`). Its profile script completed, and its 212 output lines matched stage 2 run 2 after normalizing line endings. The assistant's interpretations have not been fully scored for error types and false alarms. The red-team change was to the rule skill, not the profile skill, so this profile run does not prove the owner issue was fixed.

## Lab 4 numeric reconciliation (2026-12-03)

- Compared the four saved assistant outputs against a conservative common list. `ngay-04/doi-chieu-lab-4.md` records four observable candidate issue types found in all four runs and their row evidence. These are minimum counts in that chosen scope, not the coach's answer or the total number of confirmed errors; the underlying business rules remain to be confirmed.
- All four outputs treated the known `FREE100` zero-fare case as valid, so each has zero confirmed false alarms **for that trap**. The overall false-alarm total remains unknown without the answer key or approved rules. The baseline also misquoted the price of CX48097 as 47 rather than 47,000 VND; it labelled that as a suspicion, not a confirmed error.
- Entered `4` and `0` provisionally in each Lab 4 row with the scope and limitations stated next to the table. These numbers satisfy the checker's numeric format but must not be interpreted as a full official score or a controlled comparison.

## Individual approval of thresholds and SLA

- The learner approved the six rule-card thresholds of at most 0 violations per day, and the proposed incident containment SLA of 1, 4 and 24 hours for levels 1, 2 and 3 respectively, for this individual coursework.
- Approval of these values does not establish unverified source-system conventions or confirm the severity and root cause of incident DQ-1. Rule SQL has not yet been implemented or tested.
