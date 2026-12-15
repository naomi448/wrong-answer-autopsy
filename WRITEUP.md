# Wrong Answer Autopsy — Devpost write-up draft

**Tagline:** A red cross tells a learner *that* they are wrong. Wrong Answer Autopsy tells them *why* — then springs the same trap again.

**Track:** App / Software Development (also fits Understand and Diagnose)

## Inspiration

ConstructEd's own framing stuck with me: college readiness is falling while grades stay the same, and
learning has become about producing the right answer rather than understanding. Nowhere is that clearer
than in feedback. A learner who answers 1/2 + 1/3 = 2/5 has not made a random mistake — they have
revealed a precise, diagnosable idea about how fractions work. Yet most tools respond with the same red
cross and the same generic explanation they would give anyone. The wrong answer is the most information-rich
thing a learner produces, and we throw it away.

Wrong Answer Autopsy treats every wrong answer as a case file: dissect it, name the error, fix the
thinking, and then prove the fix worked by setting a variant question that springs the same trap with
different numbers.

## What it does

- **Twelve curated case files** across maths and science (fractions, percentages, equations, exponents,
  area, probability, density, photosynthesis, forces, mean, negative numbers, ratios).
- **Every wrong option is a diagnosis, not a decoy.** Each distractor was written to match a real,
  named misconception, so choosing it identifies the exact thinking behind the mistake. Errors are
  classified into four types: **Conceptual** (the underlying model is wrong), **Procedural** (right idea,
  wrong method), **Reading the question** (solved a different problem than the one asked), and
  **Sign / slip** (execution error).
- **The autopsy card** explains why that specific answer was tempting, what thinking produced it, and
  the fix — in plain language, tied to the learner's actual choice rather than a generic solution walkthrough.
- **Prove it — same trap.** Immediately after the diagnosis, a variant question with new numbers springs
  the identical trap. Getting it right is evidence the misconception moved; getting it wrong tells the
  learner (and teacher) the idea needs another pass, not more drill.
- **Error-pattern dashboard.** Attempts accumulate into a personal error profile with a dominant error
  type and a concrete next step ("underline what is asked" for reading errors, "rewrite first" for sign
  slips). A sample teacher view aggregates the same data for a class, so tomorrow's lesson can attack the
  misconception that is actually costing marks.
- **Zero friction:** no account, no backend, no API key. It runs as a single static page, works offline
  once loaded, and every diagnosis is deterministic and explainable.

## How I built it

Solo, as a single self-contained HTML/CSS/JavaScript page — deliberately. The hard part of this idea is
not infrastructure, it is the content model: each problem is structured data where every option carries
its own error type, diagnosis, and fix, plus a matched variant question. That structure is what makes the
feedback specific, and it means new case files can be added by writing data, not code.

I chose deterministic, hand-authored diagnoses over an AI-generated explanation for three reasons:
the feedback is guaranteed correct and consistent; it works with no connectivity or API budget, which
matters for the classrooms that need it most; and a teacher can inspect exactly what the tool will say
before using it. AI assistance was used during development (code and draft text) and is disclosed here as
the rules encourage; the error taxonomy, problem design, and final wording are mine.

## Challenges

- **Writing distractors that diagnose.** A plausible wrong answer is easy; a wrong answer that maps to
  exactly one named misconception is not. Several options had to be rewritten because two different
  errors could produce them, which would have made the diagnosis a guess.
- **Tone.** Feedback about mistakes can easily feel like blame. The autopsy framing is deliberately
  curious rather than corrective — "here is the thinking that produced this" — and correct answers also
  get an explanation of why the trap was tempting, so the tool teaches even when the learner succeeds.
- **Scope discipline.** It would be easy to add accounts, leaderboards, and generated questions. The
  prototype instead proves one loop completely: answer → diagnose → variant → pattern.

## Accomplishments

- A working end-to-end loop: 12 problems, 36 individually diagnosed wrong options, 12 same-trap variants,
  personal and sample-class error dashboards, and a copyable learner summary.
- Internal verification: automated checks confirm every problem has exactly one correct option, every
  wrong option carries a valid error type with a diagnosis and fix, and every variant has a valid answer
  and explanation (12/12 problems, 36/36 diagnoses pass).
- The whole experience runs from one file with no dependencies, so it can be hosted anywhere or used offline.

## What I learned

The most useful unit in learning software might not be the question — it might be the wrong answer.
Designing distractors as diagnostic instruments forced me to think like a teacher marking a stack of
papers: the same wrong answer from ten learners is not ten failures, it is one teachable idea. I also
learned that classifying errors changes the advice completely: a conceptual error needs the model rebuilt,
a reading error needs a highlighter, and giving both learners "more practice questions" helps neither.

## Evaluation and what's next

Honest status: this is a working prototype with internal content verification, not yet a classroom study.
The evaluation I would run next, in order:

1. **Learner pilot (small, qualitative):** 5–10 learners think aloud through case files; check whether
   each diagnosis matches the thinking they actually report, and rewrite any that do not.
2. **Trap-beaten rate:** measure variant-question success after diagnosis versus a control group that
   only sees the correct answer — the core claim of the tool, stated so it can fail.
3. **Teacher review:** ask teachers whether the class error profile matches what they see in marking,
   and which misconceptions they want case files for next.
4. **Content expansion:** author case files from real marked work (anonymised), prioritised by the
   misconceptions teachers report most.
5. **Optional AI layer, carefully:** generate variant questions and draft diagnoses for teacher approval,
   keeping the deterministic, inspectable core — never unreviewed feedback to learners.

## Built with

HTML, CSS, JavaScript (no frameworks, no backend). AI assistant used during development, as disclosed above.
