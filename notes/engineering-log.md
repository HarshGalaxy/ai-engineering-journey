# Engineering Log

A running record of what I learn, what I struggle with, and the
decisions I make while building my skills as an engineer.

Format per entry: Date → What I worked on → Where I got stuck →
Key insight or decision → Next step. Kept short on purpose so the
habit survives.

---

## 2026-07-07 — Defined what this repository is (and is not)

**Worked on:** Scoping this repository and settling its architecture
before writing any real content.

**Where I got stuck:** I kept conflating two goals — using the repo as
personal memory vs. using it to impress recruiters. That single
confusion made the whole project feel directionless.

**Key decisions:**
1. This repo serves my memory. My *projects* serve recruiters. They are
   different artifacts optimizing for opposite things: the notebook wins
   by recording everything (including mistakes); a portfolio wins by
   hiding the noise and showing only polished work. One repo cannot do
   both, so I stopped trying.
2. Therefore this repo (`ai-engineering-journey`) is my notebook. Inside
   it, `projects/` is a workshop where projects are born and cooked raw.
   When a project matures (e.g. `father-maintenance-ai`), it moves to its
   own dedicated public repo — clean, documented, recruiter-facing. A
   project earns its own repo only once it exists and works, never before.

**Why this matters:** It resolves the tension that had me stuck, and it
matches how the industry actually works — recruiters browse independent
project repos, not a folder of study notes.

**Next step:** Write `learning-os/Knowledge Architecture.md` — a map of
the five pillars of my degree — so every future entry has somewhere to
connect to.

## 2026-07-07 — Built my first isolated development environment

**Worked on:** Setting up a real Python development environment from
zero: VS Code + the Python extension, a dedicated conda environment,
and running my first script inside it.

**Where I got stuck (five real obstacles, in order):**
1. `git add` silently did nothing — I had a filename case mismatch
   (`Engineering-log.md` vs `engineering-log.md`). Linux is
   case-sensitive; Windows hid the problem.
2. First commit captured an *empty* file (0 bytes). Git records
   whatever state exists — it does not validate content. Precision is
   my responsibility, not the tool's.
3. `conda activate` did nothing — conda was not hooked into PowerShell.
   Fixed once with `conda init powershell`.
4. After the hook, PowerShell blocked the conda profile script:
   execution policy disabled. Fixed with
   `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`.
5. Editor vs terminal used different interpreters — terminal was in
   `ai-journey`, VS Code was still pointing at `base`.

**Key decisions and why:**
- **Isolated env, not `base`.** Experiments in `base` can break the
  whole Anaconda install. A dedicated env (`ai-journey`) is a sandbox:
  break it without consequences elsewhere.
- **Python 3.11, not 3.13.** In data science, "newest" ≠ "most stable".
  Libraries lag behind new Python releases. 3.11 is mature and widely
  supported. Stability over recency.
- **`RemoteSigned` + `CurrentUser` scope.** Least privilege: allow my
  own local scripts, still block unsigned scripts from the internet,
  and change policy only for my user — no admin rights, no system-wide
  change. Open only what the problem requires.
- **Env lives on `D:`** (`D:\conda_envs\ai-journey`) because `C:` is
  nearly full. Data science envs are multi-GB; disk planning matters.

**Recurring lesson:** The machine is literal. Four of five obstacles
were tools doing exactly what I said, not what I meant — and staying
silent about it. Verify against evidence; never assume. My first
program proves this: it prints its own interpreter path to *demonstrate*
which env it runs in rather than trusting it.

**Next step:** Begin Cisco Python Essentials 1 (Week 1 of the roadmap):
variables, data types, input/output. Build something tiny that runs.

---

## 2026-11-26 — Clean restart: rebuilt the environment after a Windows reinstall

**Context:** Reinstalled Windows on a new 1 TB NVMe SSD. Nothing local was
kept. The repo survived intact because the source of truth lives on GitHub —
one `git clone` restored all seven commits from July.

**What changed in my situation:**
- Study time is now ~3–4 h per weekday (was ~5). The July roadmap stalled at
  Week 1 because it was calibrated for a life that changed, not because it was
  poorly executed.
- New anchor project: automating my own job (bids/licitaciones,
  administration, internal accounting). Real data, real user (me), real pain.
- Hard rule from now on: **my code is public; my work data never is.**
  Contracts, invoices (CFDI), tax IDs and amounts stay out of this repo.

**Rebuilt, with decisions:**
- **Git**: default branch `main`; Git on PATH only (no Unix tools overriding
  Windows); Windows certificate store; Git Credential Manager (browser login,
  key stored in Windows, no plain-text tokens).
- **Commit identity**: GitHub `noreply` email + "block pushes that expose my
  email". The successful push proves the email is configured correctly.
- **Projects live in `C:\Users\bajoe\dev`**: fast SSD, outside OneDrive, no
  admin rights, no spaces in the path. `D:` is now backup only.
- **Miniconda instead of Anaconda**: same `conda` commands, installs only what
  I ask for. "Just Me" install, NOT added to PATH, NOT the default Python.
  Connected to PowerShell with `conda init` instead.
- **Env `ai-journey` on Python 3.12**: `base` ships 3.14. Rule (better than
  memorizing a number): use a version one or two releases behind the newest —
  new enough to get security fixes, old enough for libraries to support it.
- **`.gitignore` now ignores `.vscode/`**: the file held no machine path today,
  but VS Code may add one later and I may not catch it. I removed the risk
  instead of relying on my attention.

**Prevented instead of suffered:** set the execution policy *before*
`conda init`, so the July red error never appeared.

**Lessons:**
- Git tracks files, not folders: the empty `career/`, `resources/` and
  `university/` folders from July never reached GitHub, so the clone could not
  restore them. They return when they have real content.
- Two error families: "path not found" (bad file/folder name) vs "term not
  recognized" (command not found on PATH). Read the error before retrying.
- Silence is information: an empty `Get-Content` output means the file exists
  and is empty.
- Habits to build: `Tab` to autocomplete paths, ↑ to recall commands.
- One commit = one logical change.

**Next step:** Rewrite the roadmap for ~15–20 h/week and the new anchor
project, then start Python fundamentals for real.