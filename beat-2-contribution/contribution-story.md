# Contribution: import_trace(..., fmt='auto') crashes with IsADirectoryError on empty files

Path: `beat-2-contribution/contribution-story.md`

**Contribution Number:** [1]
**Student:** Savion Kaphar
**GitHub Username:** savion-kaphar-dev
**Issue:** https://github.com/Hoaiduc195/rhinotape/issues/43
**Pull Request:** https://github.com/Hoaiduc195/rhinotape/pull/58

---

## Toolkit

**Unit 9: Installed the scout over issue-select and added a Policy check to my rubric**

I installed issue-scout over my unit 5 skill, wrote my fit profile (it was still blank), and wrote a search strategy with three `gh search issues` queries and five ranking rules. Before trusting it, I re-ran my unit 1 eval: my old rubric had scored 18/20 but was below the bar because it got 0/1 in the policy category (it accepted issue-12, a repo that bans AI-written code). I added a required Policy check, and the full re-run scored 19/20 and passed, with policy 1/1. My first real scan then showed one query returned nothing (gh sent `"llm OR agent OR model OR cli"` as one exact phrase) and one repo filled 3 of the top 5 slots, so I split the query and added a cap of 2 results per repo.

**Unit 10: Graded picks with the scout and claimed an issue**

I graded three candidates in direct mode. The new Policy check rejected emfcamp/Website#1075 because that repo's genai policy forbids AI-authored changes, which is exactly the case I added it for. The scout also accepted HHS/simpler-grants-gov#9805 even though a merged PR had already fixed it, which showed my Unclaimed check only looks for an *open* linked PR. My top pick (memtomem#3258) was then fixed by its owner before I claimed it, and a second pick (memtomem#3725) got an owner PR the same morning, so I learned to claim the moment I decide. I did not build a separate voice-guard tool; I wrote the claim comment by hand.

**Unit 11: Reproduced and planned without the repro/plan tools, and checked the tests by hand**

I reproduced #43 by running the issue's snippet directly and wrote my plan as `plan.md` instead of running repro-check or plan-check, because time was short. To make sure my tests really caught the bug, I ran them against `master`'s `importers.py` (4 failed) and against my fix (4 passed). I did not build a ship-gate; instead I ran every check in the repo's CONTRIBUTING.md myself (ruff, mypy, pytest `-W error`, coverage, secret scan).

**Unit 12: Upgraded pr-precheck to real repos and let it reject my first draft**

pr-precheck refused my first run because its `scope.md` still only allowed the Path Review sandbox, so I rewrote the scope for real repos (any public repo, the repo's own template and CONTRIBUTING are the bar, disclose AI use). On the next run it rejected my PR draft (7/8) because "Before/after shown" failed: I claimed 4 failed / 4 passed but showed no output. I wrote a script that re-ran the repro and tests on `master` vs my branch and pasted the real output into the draft, and the third run accepted it 8/8. I found one tool gap I haven't fixed: the skill assumes the default branch is `main`, but rhinotape uses `master`. I did not build a PR-monitor; I watched the PR by hand and it was merged the same night.

---

## Why I Chose This Issue

I wanted a small Python bug in AI developer tooling that I could finish in a day, since that's where my fit profile points (Python at a beginner-to-intermediate level, interest in AI tools, small bugs and tests). My scan of GitHub surfaced 200 results; the scout graded the top five and accepted three wheelgap issues and rejected two volt-watch issues on In-Use (0 stars, 2 issues). Since the course site is the intended source, I then went through its Python "good first issue" list. Most strong candidates there were already claimed or had open PRs (beets#6770, openalgo#1822 and #1828, the HHS docs fixes). My top site pick, memtomem#3258, was accepted by my scout but closed by its owner the next day before I claimed it, and the follow-up I chose in the same repo (#3725) got an owner PR the morning I picked it. With one day left, I searched GitHub directly for Python "good first issue" bugs with no comments and no linked PR, and found rhinotape#43. **This issue is not from the course site**; I chose it because the site's Python pool was picked over and the deadline was the next day. I emailed my professor on November 30 to explain where the issue came from and why.

#43 fit well: it is a clear bug with a 5-line reproduction, it names the exact function and lines, the maintainer filed and labeled it himself, and nine different outside contributors had PRs merged there in the days before. I wanted to learn how a real project's contribution process works end to end: a strict CI, a PR template, a CHANGELOG. I only graded #43 with my scout after my PR had merged, so it rejected the issue: Alive, In-Use, Scope and Policy all passed, but Unclaimed failed because the issue was closed by my own merged PR #58. That run also showed two flaws. It counted my own claim comment against me, and it passed In-Use by inferring activity from commit cadence instead of checking the issues the rubric names. An honest read of the scout: its Policy check proved itself in the wild (it caught emfcamp's AI ban), but two checks are too easy to fool. In-Use passes any repo that files five issues at once, and rhinotape itself is 5 days old with 4 stars and passed only on that clause. Unclaimed passes an issue whose fix is already merged. I would require issues from at least two different authors for In-Use, and fail Unclaimed on any linked PR, open or merged.

Claim comment: https://github.com/Hoaiduc195/rhinotape/issues/43#issuecomment-7263496183

**Toolkit**

- Tool: issue-scout. I ran one scan with my own search strategy, then graded memtomem#3258, emfcamp/Website#1075 and HHS/simpler-grants-gov#9805 in direct mode.
- What it produced: the scan accepted 3 (wheelgap #795–797) and rejected 2 (volt-watch, In-Use). The direct grades accepted memtomem#3258, rejected emfcamp#1075 on Policy (repo bans generative AI) and accepted HHS#9805. On rhinotape#43, graded after my PR merged, it returned reject: 4 of 5 checks passed, and Unclaimed failed because my own merged PR #58 had closed the issue.
- Difficulties: query 2 returned nothing; one repo filled most of the top 5. HHS#9805 passed Unclaimed even though a merged PR (#9822) had already fixed it. In-Use passed young repos that file many issues at once. The scout can't see that an owner is about to fix an issue himself, and I lost two picks that way. I graded #43 too late, after the fix had merged. That grade counted my own claim as a conflict, and it inferred In-Use from commit cadence instead of checking the open issues.
- What changed: split query 2 into separate `llm` and `agent` queries; added a ranking rule keeping at most 2 results per repo. Logged both claim-check gaps in `scan-notes.md` as candidate rubric fixes; not changed yet, because changing a required check means a new full eval run.

---

## Understanding the Issue

**Problem Description**

rhinotape records an app's AI API calls into "cassette" files so tests can replay them offline. Its importers turn existing logs into cassettes. When you give `import_trace(..., fmt="auto")` an empty log file, it crashes instead of returning an empty cassette. The cause is a helper, `_read_bounded_text()`, that receives either a file path or the file's text as a string and has to guess which one it got. An empty string fails its "this is text" test, so it treats it as a path. `Path("")` means the current folder, so it tries to read a folder as a file.

**Expected Behavior**

An empty (or whitespace-only) trace means "no recorded calls", so the import should return a `Cassette` with no interactions.

**Current Behavior**

It raises `CorruptCassetteError: Failed to read JSONL file .: [Errno 21] Is a directory: '.'`. A whitespace-only file goes down the same wrong branch and raises `TapeNotFoundError: JSONL source file not found` instead.

**Affected Components**

- `src/rhinotape/importers.py`: `import_trace()` (the `fmt="auto"` fallback that passes the file's text to `import_from_jsonl()`), `import_from_jsonl()`, and the shared helper `_read_bounded_text()`, where the wrong guess happens.
- `tests/test_importers_and_sampling.py`: where importer tests live.

**Toolkit**

- Tool: none of my tools; I read the issue and then the code in `importers.py`, with Claude helping me trace the call chain.
- What it produced: the root cause traced to one condition in `_read_bounded_text()`.
- Difficulties: I didn't understand what rhinotape was for at first, and had to step back and learn what record/replay and cassettes are before the bug made sense.
- What changed: nothing in the toolkit. Next time I'd use repro-check here instead of reading the code by hand.

---

## Reproduction Process

**Environment Setup**

macOS 26.5.1, Python 3.14, a `venv` with `pip install -e ".[dev]"` (the maintainer uses `uv`; plain pip installs the same `dev` extras), rhinotape at upstream `master` commit `31c342c`. Setup: `gh repo fork Hoaiduc195/rhinotape --clone`, create the venv, editable install.

Challenges: VS Code crashed twice mid-setup, so I moved to the macOS Terminal app. The GitHub CLI wasn't installed or logged in, so I ran `brew install gh` and `gh auth login`. My Claude Code login had expired, which made my eval harness fail with a blank "claude exited 1" until I ran `/login`. Installing only the `pytest` extra gave unknown-mark warnings, because `pytest-asyncio` comes from the `dev` extra; installing `.[dev]` fixed that.

**Steps to Reproduce**

1. In the venv, run the issue's snippet: write an empty `empty.txt` to a temp folder and call `import_trace(p, fmt="auto", output_path=...)`.
2. `json.loads("")` fails, so `import_trace` falls back to `import_from_jsonl("")`, which calls `_read_bounded_text("")`.
3. Observed: `rhinotape.models.CorruptCassetteError: Failed to read JSONL file .: [Errno 21] Is a directory: '.'`, exactly as the issue describes.

**Reproduction Evidence**

- **Commit showing reproduction:** https://github.com/savion-kaphar-dev/rhinotape/commit/eaa3e8e (my regression tests reproduce the bug: they fail on `master`'s code and pass with the fix).
- **Screenshots/logs:** full traceback screenshot from 2026-11-29; `evidence/repro-before.txt` and `evidence/tests-before.txt` (captured by script).
- **My findings:** the issue's diagnosis was correct. While writing tests I also found that a whitespace-only file fails the same way, with `TapeNotFoundError` because `Path("   ")` doesn't exist.

**Toolkit**

- Tool: none; I ran the issue's snippet by hand instead of using repro-check.
- What it produced: the exact `CorruptCassetteError ... Is a directory: '.'` traceback.
- Difficulties: none in the repro itself; the environment setup was the hard part (above).
- What changed: later I scripted the before/after repro (`add-evidence.sh`) so it re-runs the same snippet on `master` vs my branch and saves the output.

---

## Solution Approach

**Analysis**

`_read_bounded_text(source)` treats a `str` as content only if it starts with `{`/`[` or contains a newline; anything else becomes `Path(source)`. `import_trace(fmt="auto")` reads the file, and when `json.loads` fails it passes the *text* (not the path) to `import_from_jsonl`. For an empty file that text is `""`, which fails both content tests, becomes `Path("")` (= `.`), passes the "does it exist" check, and fails in `read_text()` because `.` is a directory.

**Proposed Solution**

Treat an empty or whitespace-only string as content in `_read_bounded_text()`. Empty content then flows into the JSONL importer, which loops over zero lines and returns an empty `Cassette`. `Path("")` is never a meaningful trace path, so no valid caller changes behavior. Deliberately not changing: the path-vs-content guessing for every other input, `import_trace`'s format detection, or any public API.

**Implementation Plan**

1. In `src/rhinotape/importers.py`, change the condition to `if not stripped or stripped.startswith(("{", "[")) or "\n" in source:`, with a short comment explaining why.
2. Add regression tests in `tests/test_importers_and_sampling.py` for `import_trace(fmt="auto")` on an empty file and directly for `import_from_jsonl("")`.
3. Add a line under Unreleased > Fixed in `CHANGELOG.md`, as every merged fix in this repo does.

Deviations: added the whitespace-only case to the tests (found while writing them; same root cause, same fix). The default branch is `master`, not `main`.

**Toolkit**

- Tool: none of my tools for planning; I wrote `plan.md` by hand (Claude helped me draft it). pr-precheck later graded the PR against that plan.
- What it produced: `plan.md` with root cause, change, testing strategy and Deviations section.
- Difficulties: I skipped plan-check because of time.
- What changed: nothing; next time I'd run plan-check before building.

---

## Testing Strategy

1. **Repro before/after.** The issue's snippet on `master`'s `importers.py` raises `CorruptCassetteError: ... Is a directory: '.'`. On my branch it prints `Cassette with 0 interactions`.
2. **New tests, before and after.** Four parametrized cases (empty and whitespace-only, through `import_trace(fmt="auto")` and through `import_from_jsonl`). With `master`'s source: `4 failed`. With the fix: `4 passed`. This proves the tests catch this bug and don't pass by accident.
3. **The repo's own checks (CONTRIBUTING.md)**, all run locally on the branch: `ruff check`: All checks passed; `ruff format --check`: 472 files already formatted; `mypy`: no issues found in 207 source files; `pytest -W error`: 1536 passed; `coverage report --fail-under=93`: total 93%; `rhinotape verify . --check-secrets --check-pii`: OK.
4. **CI.** After the maintainer approved the first-time-contributor workflow, all 8 CI matrix jobs passed (Ubuntu, macOS, Windows; Python 3.10–3.13).

**Toolkit**

- Tool: no dedicated tool; I ran the checks myself, then wrote `add-evidence.sh` to re-run them and capture the output.
- What it produced: the evidence files and the Evidence section of the PR.
- Difficulties: the first time, I only wrote the results down instead of showing the output, which pr-precheck caught.
- What changed: evidence is captured by a script now, not typed by hand.

---

## Implementation Notes

**2026-11-27**

Installed issue-scout, filled in my fit profile and search strategy, and added a Policy check to my rubric. Eval went from 18/20 (below the bar) to 19/20 (pass). Ran my first scan and fixed the broken query and the one-repo-floods-top-5 problem.

**2026-11-29**

memtomem#3258 was closed by its owner before I claimed it, and #3725 got an owner PR the same morning. Picked rhinotape#43 and claimed it right away. Forked, set up the venv, reproduced the crash. Applied the fix and tests; 4 failed without the fix, 4 passed with it. Installed the `dev` extras and ran every CONTRIBUTING check (1536 passed, coverage 93%). Added the CHANGELOG line and committed. pr-precheck refused on scope, so I upgraded its scope; then it rejected on missing before/after output; I scripted the evidence and it accepted 8/8. Opened PR #58. That evening the maintainer approved CI, reviewed and merged it.

**2026-11-30**

Went back and learned what rhinotape actually does (record/replay of AI API calls into cassette files), so I could explain the bug in my own words.

**Toolkit**

- Tool: the whole toolkit across the week: issue-scout, pr-precheck, and my own scripts.
- What it produced: the log above.
- Difficulties: two picks lost to owner fixes; tool scopes still pointing at the sandbox.
- What changed: upgraded both tools' scopes for real repos and logged every change with a date in `scan-notes.md` and `tool-notes.md`.

---

## Pull Request

**PR Link:** https://github.com/Hoaiduc195/rhinotape/pull/58

**PR Description:** Closes #43. Explains the root cause (`_read_bounded_text()` treated `""` as `Path("")`, the current directory), the one-condition fix, why it's safe (`Path("")` is never a valid trace path), the four regression tests, and an Evidence section with real before/after output and every CONTRIBUTING check. It discloses that I used Claude to help trace the bug and draft the change, and that I reproduced the bug, ran every check and reviewed the diff myself. It fills in the repo's PR template (Bug fix ticked, full checklist).

**Maintainer Feedback:**

- 2026-11-29: Hoaiduc195 approved the workflow, reviewed and verified the fix locally and on CI, noted the tests cover both the empty and whitespace-only cases and that the CHANGELOG is updated cleanly, and merged it.
- 2026-11-29: nothing to address; merged as opened.

**Status:** Merged

**Toolkit**

- Tool: pr-precheck, run on my branch, `plan.md`, and PR draft.
- What it produced: run 1 refused (out of scope: Path Review only); run 2 rejected 7/8 (Before/after shown failed); run 3 accepted 8/8.
- Difficulties: the sandbox-only scope; the skill assumes the default branch is `main`.
- What changed: rewrote `scope.md` for real repos (old one kept as `scope.sandbox.md.bak`); added script-captured evidence to the draft. The `main`/`master` assumption is logged, not fixed yet.

---

## Learnings and Reflections

**Technical Skills Gained**

- The fork, branch, PR flow against a real repo with `gh` (`gh repo fork --clone`, `gh issue comment`, `gh pr create`).
- Python packaging basics: `venv`, editable installs (`pip install -e`), optional extras like `.[dev]`.
- A strict CI toolchain: ruff, mypy, `pytest -W error`, coverage thresholds, secret scanning.
- `pytest.mark.parametrize`, and proving a test is real by making it fail before the fix.
- That `Path("")` is the current directory in Python, and why guessing "is this a path or the content?" from a string is fragile.

**Challenges Overcome**

Losing two picks to owners who fixed their own issues, solved by claiming right after deciding. Both of my tools still being scoped to the sandbox, solved by upgrading their scopes and logging why. An expired Claude Code login that made my eval fail silently, solved by testing `claude -p` directly to see the real error. And not understanding the project at first: I had to learn what rhinotape is for before I could explain the bug.

**What I'd Do Differently Next Time**

Start earlier, so I have time to use repro-check and plan-check instead of skipping them. Claim an issue the moment my scout accepts it and I've decided. Understand what the project does before diving into the bug. Fix the two claim-check gaps in my rubric and the `main`/`master` assumption in pr-precheck before my next contribution.

---

## Resources Used

- rhinotape `CONTRIBUTING.md` (the checks every PR must pass) and `.github/PULL_REQUEST_TEMPLATE.md`
- Issue #43's own reproduction snippet and code references
- AI301 Unit 9 Assignment tab (scout install steps) and the Candidate Issues page
- Claude (AI assistant): helped me trace the bug, draft the fix, tests and PR text, and write setup scripts. I ran every command and check myself.
