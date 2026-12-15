# Wrong Answer Autopsy

A red cross tells a learner *that* they are wrong. Wrong Answer Autopsy tells them *why* — then springs
the same trap again.

Built solo for **ConstructEd 2026** (Devpost), track: App / Software Development,
theme: Understand and Diagnose.

## Run it

Open `index.html` in any browser. That is all — no build step, no server, no account, no API key.
It works offline once loaded.

## How it works

1. Pick a case file (12 curated maths/science problems).
2. Choose an answer. Every wrong option was written to match a real, named misconception, so the choice
   itself identifies the thinking behind the mistake.
3. Read the autopsy: error type (**Conceptual**, **Procedural**, **Reading the question**, or
   **Sign / slip**), why that answer was tempting, and the fix.
4. Prove it: a variant question with new numbers springs the same trap.
5. Watch your error pattern accumulate, with a dominant error type and a concrete next step.
   A sample teacher view shows the same data aggregated for a class.

Progress is stored only in your browser's local storage and can be reset in the app.

## Design choices

- **Deterministic, hand-authored diagnoses** instead of generated feedback: guaranteed correct,
  consistent, inspectable by teachers, and free to run anywhere.
- **Content as data:** each problem is a structured object (options with error type + diagnosis + fix,
  plus a matched variant). Adding a case file means writing data, not code.
- **One file, no dependencies:** host it anywhere static, or use it offline in a classroom.

## Verification

Automated checks run during development confirm: 12 problems, exactly one correct option each,
36 wrong options each carrying a valid error type, diagnosis and fix, and 12 variant questions each
with a valid answer and explanation. JavaScript syntax and HTML structure also pass automated checks.
No classroom study has been run yet — see the evaluation plan in `WRITEUP.md`.

## Disclosure

AI assistance was used during development (code and draft text), as ConstructEd's rules encourage
disclosing. The error taxonomy, problem design, and final wording are the author's.
