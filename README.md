# Delegating to AI Agents: Interfaces That Make Checking Easy

**GitHub repository: [https://github.com/amedlima/hci-ai-project](https://github.com/hci-project-2026/hci-ai-project)**
 
Website: https://delegatingai.online/
 
A prototype web app and user study for LZSCC.241 Human-Computer Interaction, Project 6.
 
**Team:** Muslima Akhmedova, Demirhan Demir, Hashir Sarfaraz Mian, Thaqi Sadathulla Syed, Alexandr Tichonov, Alen Yildiz. Individual contributions are on the wiki [Contributions](../../wiki/Contributions) page.
 
## Contents
 
1. [What the project is](#1-what-the-project-is)
2. [Repository structure](#2-repository-structure)
3. [Required software and versions](#3-required-software-and-versions)
4. [Install (Ubuntu)](#4-install-ubuntu)
5. [Compile and run](#5-compile-and-run)
6. [Example of expected output](#6-example-of-expected-output)
7. [Reproducing the analysis](#7-reproducing-the-analysis)
8. [Logged data](#8-logged-data)
9. [What is simulated](#9-what-is-simulated)
10. [Data and privacy](#10-data-and-privacy)
11. [AI-use statement](#11-ai-use-statement)
12. [Documentation](#12-documentation)
 
## 1. What the project is
 
More and more work is delegated to AI agents, for example "summarise this client's credit file and flag anything that differs from last year". The human's job shifts from doing the work to checking the AI's result and being responsible for it. People tend to over-trust fluent answers, and checking long documents is slow.
 
We designed and tested a web app in which an AI agent summarises a fictional client's documents and a person checks, corrects and signs off the summary, with an audit record of who decided what.
 
**Research question:** Do interfaces that show sources, uncertainty and a clear sign-off step help people find AI mistakes better, and know who is responsible, than interfaces that show only the AI's answer?
 
The app has three conditions, compared in a within-subject study:
 
| Condition | What the participant sees |
|---|---|
| A | The AI summary only. Each sentence can be marked correct or incorrect and corrected. |
| B | The same summary with source links; clicking a sentence highlights its source row in the documents. |
| C | Our design: the summary as claim cards with the agent's status (Supported, Uncertain, Discrepancy), sources side by side, approve or reject per claim, a "Changes since last year" view, a blocked sign-off until every claim is decided, and an audit log. |
 
Every participant uses all three conditions, in counterbalanced order, each with a different synthetic client file. Every summary contains five deliberately planted mistakes.
 
## 2. Repository structure
 
| Folder | Contents |
|---|---|
| [`implementation/backend/`](./implementation/backend) | FastAPI backend (Python): serves the client files, saves sign-offs and rejections, logs every interaction |
| [`implementation/frontend/`](./implementation/frontend) | React frontend (Vite): Conditions A, B and C |
| [`implementation/backend/data/content/`](./implementation/backend/data/content) | The four synthetic client files the app loads (practice set and Sets 1–3) |
| [`evaluation/`](./evaluation) | Study protocol, consent form, questionnaires, interview guide, the anonymised study data and the analysis script |
| [`study-materials/`](./study-materials) | Readable versions of the synthetic documents and AI summaries, answer keys, counterbalancing plan |
| [`Research/`](./Research) | Literature review, existing solutions, secondary user research, user requirements |
| [`Design/`](./Design) | Design document: alternatives, storyboard, wireframes, design rationale, low-fidelity test |
 
## 3. Required software and versions
 
| Software | Version | Used for |
|---|---|---|
| Ubuntu | 22.04 or 24.04 | Operating system (also runs on macOS and Windows) |
| Git | any recent version | Downloading the repository |
| [uv](https://docs.astral.sh/uv/) | 0.5 or newer | Installs Python 3.12 and all Python packages, runs the backend and the analysis |
| Python | 3.12 (installed by uv) | Backend and analysis |
| [Node.js](https://nodejs.org/) | 22.12 or newer (or 20.19+) | Installs and runs the frontend; required by Vite |
| npm | comes with Node.js | Installs the frontend packages |
| A web browser | recent Chrome or Firefox | Using the prototype |
 
Exact package versions are pinned in `implementation/backend/uv.lock` and `implementation/frontend/package-lock.json`. The main ones:
 
| Package | Version |
|---|---|
| FastAPI | 0.163.1 |
| Uvicorn | 0.54.0 |
| Pydantic | 2.14.3 |
| React and React DOM | 19.3.1 |
| Vite | 8.3.8 |
| @vitejs/plugin-react | 6.3.0 |
| Analysis: pandas, matplotlib, scipy, tabulate | installed automatically by `uv run --with` (section 7) |
 
## 4. Install (Ubuntu)
 
**1. Install Git and curl**
 
```bash
sudo apt update
sudo apt install -y git curl
```
 
**2. Install uv** (it installs Python 3.12 itself)
 
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv --version
```
 
**3. Install Node.js 22** (the Node.js in Ubuntu's own package list is too old for Vite)
 
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 22
node --version              # must show v22.12.0 or newer
```
 
**4. Download the repository**
 
```bash
git clone https://github.com/amedlima/hci-ai-project.git
cd hci-ai-project
```
 
**5. Install the backend**
 
```bash
cd implementation/backend
uv sync                     # creates .venv with Python 3.12 and the exact versions from uv.lock
cd ../..
```
 
**6. Install the frontend**
 
```bash
cd implementation/frontend
npm ci                      # installs the exact versions from package-lock.json
cd ../..
```
 
## 5. Compile and run
 
There is no separate compile step: Vite compiles the React frontend when it starts. (For a production build, `npm run build` in `implementation/frontend` writes a compiled version to `dist/`; it is not needed to use the prototype.)
 
The backend and the frontend each need their own terminal, and both must stay open.
 
**Terminal 1: backend**
 
```bash
cd hci-ai-project/implementation/backend
uv run uvicorn app.main:api --reload
```
 
**Terminal 2: frontend**
 
```bash
cd hci-ai-project/implementation/frontend
npm run dev
```
 
**Then open http://localhost:5173 in the browser.** To stop either part, press `Ctrl+C` in its terminal.
 
**Using the app:** enter a participant ID (P01, P02, …; P00 is for testing), choose a condition (A, B or C) and a client file (practice set or Set 1–3), check the summary against the documents, and sign off or reject.
 
Tested on an Ubuntu lab computer: [yes, on DATE / not yet].
 
## 6. Example of expected output
 
**Terminal 1 (backend)** when it is ready:
 
```text
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Application startup complete.
```
 
**Terminal 2 (frontend)** when it is ready:
 
```text
  VITE v8.3.8  ready in 412 ms
 
  ➜  Local:   http://localhost:5173/
```
 
**In the browser:** the condition and set buttons at the top, the AI agent's summary (marked "DRAFT - not approved") on the left, the client's documents on the right, and "Reject" and "Sign off" at the bottom right.
 
![Condition C in the browser](evaluation/screenshots/condition_c.png)
 
**Files the app writes.** Each sign-off or rejection is appended to `implementation/backend/data/submissions.json`, and every interaction to `implementation/backend/data/audit_log.json`. One submission looks like this (shortened):
 
```json
{
  "submission_id": 1,
  "participant_id": "P01",
  "set_id": "set1",
  "condition": "C",
  "status": "reject",
  "message": "Operating profit comparison is wrong",
  "claims": [
    { "claim_id": "S1-C01", "judgement": "correct",   "corrected_text": null },
    { "claim_id": "S1-C05", "judgement": "incorrect", "corrected_text": "Operating profit fell to £174,000 from £182,000 the previous year." }
  ],
  "submitted_at": "2026-12-08T10:21:44.812+00:00"
}
```
 
One audit-log event:
 
```json
{ "event_id": 42, "participant_id": "P01", "set_id": "set1", "condition": "C",
  "event": "source_opened", "details": { "claim_id": "S1-C05" },
  "client_time": "2026-12-08T10:18:03.201Z", "logged_at": "2026-12-08T10:18:03.215+00:00" }
```
 
Both files are created automatically on first use and are not committed from the app folder (see `.gitignore`); the anonymised study data is in `evaluation/data/` (section 8).
 
## 7. Reproducing the analysis
 
The analysis script scores the logged decisions against the answer keys, adds the questionnaire answers, and writes tables, charts and a report against our acceptance criteria. It needs only uv: `uv run --with` installs the analysis packages into a temporary environment.
 
From the repository root:
 
```bash
uv run --python 3.12 --with pandas --with matplotlib --with scipy --with tabulate \
  python evaluation/analysis/analyse.py \
  --logs evaluation/data \
  --keys implementation/backend/data/answer_keys.json \
  --questionnaires evaluation/data \
  --out evaluation/results
```
 
**Expected output** in the terminal:
 
```text
Done: [N] participants, [3×N] tasks -> evaluation/results
```
 
and in `evaluation/results/`:
 
| File | Contents |
|---|---|
| `results.md` | Acceptance-criteria table (met / not met), summary per condition, Wilcoxon tests, responsibility answers, set-difficulty and order checks, mistakes found by type |
| `per_task.csv` | One row per participant and task: mistakes found, false rejections, time, flagged claims inspected, questionnaire answers |
| `summary_by_condition.csv`, `sus_scores.csv` | Summary tables |
| `charts/detection.png`, `false_rejections.png`, `time.png`, `tlx.png` | One chart per measure, with each participant shown as a dot |
 
To check the script without the study data, generate a simulated dataset first (clearly labelled; never reported as results):
 
```bash
uv run --python 3.12 python evaluation/sample/simulate.py \
  --keys implementation/backend/data/answer_keys.json --out evaluation/sample/simulated_data
uv run --python 3.12 --with pandas --with matplotlib --with scipy --with tabulate \
  python evaluation/analysis/analyse.py --logs evaluation/sample/simulated_data \
  --keys implementation/backend/data/answer_keys.json \
  --questionnaires evaluation/sample/simulated_data \
  --out evaluation/sample/simulated_results --label "SIMULATED DATA"
```
 
How each measure is scored is described in [`evaluation/README.md`](./evaluation/README.md).
 
## 8. Logged data
 
The anonymised data from the user study is in [`evaluation/data/`](./evaluation/data):
 
| File | Contents |
|---|---|
| `submissions.json` | Every sign-off and rejection, with each participant's judgement of every sentence |
| `audit_log.json` | Every interaction, time-stamped (task opened, sentence marked, source opened, approve blocked, sign-off, …) |
| `questionnaires.csv` | Answers after each task: NASA-TLX, responsibility, trust, ease, clarity, confidence |
| `sus.csv` | System Usability Scale for Condition C and the preferred condition |
 
Participants appear only as IDs (P01, P02, …). Test entries (P00) and the practice set are excluded by the analysis.
 
## 9. What is simulated
 
- **The AI agent:** simulated with pre-written summaries that contain deliberately planted mistakes. No live AI model runs.
- **The client documents:** synthetic, made up for this project. No real client data is used.
- **The low-fidelity prototype** (design phase): a click-through in Figma with pre-filled decisions.
 
Because the AI is simulated, every participant faces exactly the same mistakes, so the conditions can be compared fairly. It also means real AI summaries, which are longer and less predictable, were not tested.
 
## 10. Data and privacy
 
- Only synthetic documents are used.
- All study data is anonymised: participant IDs only, no names, signed consent forms, photos or recordings. The app's ID field accepts only the pattern P00–P99, so names cannot be typed in.
- The answer keys (`implementation/backend/data/answer_keys.json` and `study-materials/B_researcher_materials_CONFIDENTIAL/`) are needed to reproduce the analysis. The study has finished, so they are now public.
 
## AI-use statement

We used AI tools as allowed by the course. This table states which tools we used and for which parts; AI-assisted commits are marked in the commit message. Every team member can explain the code they committed.

| Tool | Used for | Files | Team member |
|---|---|---|---|
| AI tool | Supporting the research documents | `Research/` | Hashir Sarfaraz Mian |
| Claude  | Synthetic client documents | `study-materials/` | Muslima Akhmedova |
| Claude  | Storyboard, the design document | `Design/` | Muslima Akhmedova |
| Claude Code | [Assisted with] Frontend (React.js), Python FastAPI and wrote the CSS stylesheets | `implementation/` | Alexandr Tichonov |  

 
## 12. Documentation
 
- Wiki: [Home](../../wiki), [Project Plan](../../wiki/Project-Plan), [Weekly Log](../../wiki/Weekly-Log), [Contributions](../../wiki/Contributions)
- [Task board](https://github.com/users/amedlima/projects/1)
- Report: [link or path to the final report]


