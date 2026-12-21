# Delegating to AI Agents: Interfaces That Make Checking Easy

**GitHub repository: https://github.com/hci-project-2026/hci-ai-project**
 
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
7. [User study and results](#7-user-study-and-results)
8. [Reproducing the results](#8-reproducing-the-results)
9. [Logged data](#9-logged-data)
10. [What is simulated](#10-what-is-simulated)
11. [Data and privacy](#11-data-and-privacy)
12. [AI-use statement](#12-ai-use-statement)
13. [Documentation](#13-documentation)
 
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
 
Every participant uses all three conditions, each with a different synthetic client file. Every summary has 12 claims, five of them with deliberately planted mistakes.
 
## 2. Repository structure
 
| Folder | Contents |
|---|---|
| [`implementation/backend/`](./implementation/backend) | FastAPI backend (Python): serves the client files, saves sign-offs and rejections, logs every interaction |
| [`implementation/frontend/`](./implementation/frontend) | React frontend (Vite): Conditions A, B and C |
| [`implementation/backend/data/`](./implementation/backend/data) | The four synthetic client files the app loads (`content/`) and the answer keys (`answer_keys.json`) |
| [`Evaluation/`](./Evaluation) | Study materials, questionnaire responses and the scored study data (sections 7–9) |
| [`study-materials/`](./study-materials) | Readable versions of the synthetic documents and AI summaries, answer keys, counterbalancing plan |
| [`Research/`](./Research) | Literature review, existing solutions, secondary user research, user requirements |
| [`Design/`](./Design) | Design document: alternatives, storyboard, wireframes, design rationale, low-fidelity test |
| [`Project-Demo-Video/`](./Project-Demo-Video) | Link to the recorded demo of the app |
 
## 3. Required software and versions
 
| Software | Version | Used for |
|---|---|---|
| Ubuntu | 22.04 or 24.04 | Operating system (also runs on macOS and Windows) |
| Git | any recent version | Downloading the repository |
| [uv](https://docs.astral.sh/uv/) | 0.5 or newer | Installs Python 3.12 and all Python packages, runs the backend |
| Python | 3.12 (installed by uv) | Backend |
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
git clone https://github.com/hci-project-2026/hci-ai-project.git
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
 
The same app is also hosted at https://delegatingai.online/, so it can be used without installing anything.
 
Tested on an Ubuntu lab computer: Yes
 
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
 
**In the browser:** the condition and set buttons at the top, the AI agent's summary (marked "DRAFT - not approved") on the left, the client's documents on the right, and "Reject" and "Sign off" at the bottom right. The [demo video](./Project-Demo-Video) shows all three conditions in use.
 
**Files the app writes.** Each sign-off or rejection is appended to `implementation/backend/data/submissions.json`, and every interaction to `implementation/backend/data/audit_log.json`. Both files are created on first use and are not committed from the app folder (see `.gitignore`). One submission looks like this (shortened):
 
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
 
## 7. User study and results
 
**Design.** Within-subject: every participant reviewed one client file in each condition (A, B and C), and each condition was paired with each set twice across participants. Participants read the instructions and gave consent first; after each task they answered a short questionnaire; after Condition C they filled in the System Usability Scale (SUS); at the end they answered three open feedback questions. A pilot run checked the app and the logging first and is not part of the results.
 
**Scored dataset.** Six participant IDs (P01–P06), 18 tasks and 216 claim decisions. Pilot records, practice runs, incomplete submissions and repeated attempts were removed before scoring. Participant ID P05 was used twice by mistake; only the first person's submissions and survey answers are kept.
 
**Measures.**
 
| Measure | How it is scored | Source |
|---|---|---|
| Errors found | Planted mistakes the participant marked incorrect, out of 5 per task | `Evaluation/submissions`, answer keys |
| Correct claims rejected | Correct claims the participant marked incorrect, out of 7 per task | `Evaluation/submissions`, answer keys |
| Workload | NASA-TLX, six dimensions, after each task | `HCI_Post_Task_Responses.xlsx` |
| Confidence and responsibility | Confidence in the reviewed summary; who is responsible and why | `HCI_Post_Task_Responses.xlsx` |
| Usability of Condition C | SUS, 0–100 | `HCI_SUS_Responses.xlsx` |
| Preference and improvements | Easiest interface for finding mistakes, preferred interface, what to improve in C | `HCI_Final_Study_Feedback.xlsx` |
 
**Main results.**
 
| Measure | A: Plain | B: Sources | C: Our design |
|---|---|---|---|
| Planted errors found | 21/30 (70.0%) | 19/30 (63.3%) | 22/30 (73.3%) |
| Correct claims rejected | 2/42 (4.8%) | 2/42 (4.8%) | 1/42 (2.4%) |
| Overall accuracy | 61/72 (84.7%) | 59/72 (81.9%) | 63/72 (87.5%) |
 
- Condition C found the most errors, but only 3.3 percentage points more than A, and it missed the target of finding at least 80% of errors. It met the target of rejecting at most 15% of correct claims.
- Condition C had a mean SUS score of 73.3 (range 55–90), above the target of 68.
- Four of the six participants preferred Condition C; two preferred Condition B.
 
With six participants and set difficulty that was not equal, these results are indicative only. The full discussion and limitations are in the final report.
 
## 8. Reproducing the results
 
All results come from the files in `Evaluation/` and the answer keys in `implementation/backend/data/answer_keys.json`.
 
**Error detection and false rejections**
 
1. Open `Evaluation/submissions`. It holds the 18 scored tasks; each task lists every claim with the participant's `judgement` (`correct` or `incorrect`).
2. For each claim, look up its `claim_id` in `answer_keys.json`, where `is_correct` says whether the claim was really correct.
3. Count per condition:
    - **Errors found:** claims with `is_correct: false` that the participant marked `incorrect` (5 per task, 30 per condition).
    - **Correct claims rejected:** claims with `is_correct: true` that the participant marked `incorrect` (7 per task, 42 per condition).
    - **Overall accuracy:** errors found plus correct claims kept, out of 72 per condition.
 
**SUS score for Condition C**
 
1. Open `Evaluation/HCI_SUS_Responses.xlsx` and keep the rows whose `Study scope` is not `Second P05 response; excluded` or `Outside P01–P06` (six responses).
2. For each response: for items 1, 3, 5, 7 and 9 take the answer minus 1; for items 2, 4, 6, 8 and 10 take 5 minus the answer; add them up and multiply by 2.5.
3. Take the mean of the six scores.
 
**Expected output:**
 
| Measure | A | B | C |
|---|---|---|---|
| Errors found | 21/30 (70.0%) | 19/30 (63.3%) | 22/30 (73.3%) |
| Correct claims rejected | 2/42 (4.8%) | 2/42 (4.8%) | 1/42 (2.4%) |
| Overall accuracy | 61/72 (84.7%) | 59/72 (81.9%) | 63/72 (87.5%) |
 
SUS for Condition C: mean 73.3 (six responses, range 55–90).
 
## 9. Logged data
 
All study data is in [`Evaluation/`](./Evaluation):
 
| File | Contents |
|---|---|
| `submissions` | The 18 scored tasks (JSON): participant ID, set, condition, sign-off or rejection, and the judgement of every claim |
| `audit log` | The 1,667 interaction events of those tasks (JSON): task opened, sentence selected, source opened, approve blocked, sign-off, … |
| `HCI_Post_Task_Responses.xlsx` | Answers after each task: NASA-TLX, confidence, responsibility |
| `HCI_SUS_Responses.xlsx` | SUS answers for Condition C |
| `HCI_Final_Study_Feedback.xlsx` | Final feedback: easiest interface, preferred interface, improvements to C |
| `HCI_Participant_Instructions.docx`, `HCI_Consent_Form.docx` | The instructions and the consent form template given to participants |
 
Every record has a `study_scope` field that says how it was treated in the analysis:
 
| `study_scope` | Meaning |
|---|---|
| `Main study ID` | Main study session, scored |
| `AI-assisted researcher session` | Session run by a researcher with AI assistance (P02); [explain how it is treated] |
| `Duplicate participant ID; linkage uncertain` | Records under P05, where the ID was used twice |
| `First P05 response; retained provisionally` / `Second P05 response; excluded` | The two P05 survey answers; only the first is kept |
| `Outside P01–P06` | Survey answers from IDs not in the scored dataset (P08, P09); excluded |
 
Participants appear only as IDs (P01, P02, …).
 
## 10. What is simulated
 
- **The AI agent:** simulated with pre-written summaries that contain deliberately planted mistakes. No live AI model runs.
- **The client documents:** synthetic, made up for this project. No real client data is used.
- **The low-fidelity prototype** (design phase): a click-through in Figma with pre-filled decisions.
 
Because the AI is simulated, every participant faces exactly the same mistakes, so the conditions can be compared fairly. It also means real AI summaries, which are longer and less predictable, were not tested.
 
## 11. Data and privacy
 
- Only synthetic documents are used.
- All study data is anonymised: participant IDs only, no names, signed consent forms, photos or recordings. Signed consent forms are stored separately and are not in this repository. The app's ID field accepts only the pattern P00–P99, so names cannot be typed in.
- The answer keys (`implementation/backend/data/answer_keys.json` and `study-materials/B_researcher_materials_CONFIDENTIAL/`) are needed to reproduce the results. The study has finished, so they are now public.
 
## 12. AI-use statement
 
We used AI tools as allowed by the course. This table states which tools we used and for which parts; AI-assisted commits are marked in the commit message. Every team member can explain the work they committed.
 
| Tool | Used for | Files | Team member |
|---|---|---|---|
| [AI tool] | Supporting the research documents | `Research/` | Hashir Sarfaraz Mian |
| Claude | Synthetic client documents | `study-materials/` | Muslima Akhmedova |
| Claude | Storyboard, the design document and this README | `Design/`, `README.md` | Muslima Akhmedova |
| Claude Code | Assisted with the React frontend, the FastAPI backend and the CSS stylesheets | `implementation/` | Alexandr Tichonov |
| ChatGPT | Counterbalancing scheme, data analysis and documentation of the evaluation | `Evaluation/` | Demirhan Demir |
| AI tools | Structuring and proofreading the demo README | `Project-Demo-Video/` | Hashir Sarfaraz Mian |
 
## 13. Documentation
 
- Wiki: [Home](../../wiki), [Project Plan](../../wiki/Project-Plan), [Weekly Log](../../wiki/Weekly-Log), [Contributions](../../wiki/Contributions)
- [Task board](https://github.com/users/amedlima/projects/1)
- [Demo video](./Project-Demo-Video)

