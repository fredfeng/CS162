# CS162 Programming Languages — Winter 2027

AI can now write code faster than any of us. The hard question has moved: how do you know the code is right? Programming languages are where that question gets precise answers. CS 162 introduces the fundamental concepts of programming languages (syntax, operational semantics, type checking, type inference and polymorphism) by building a new language, λ<sup>+</sup>, from scratch.

This quarter the course is taught in **[Lean 4](https://lean-lang.org/)**, which is both a functional programming language and a proof assistant. You will write an interpreter, a type checker and a type inferencer for λ<sup>+</sup> in Lean, and then prove in Lean that they are correct: evaluation is deterministic, the type checker agrees with the typing rules, and well-typed programs don't go wrong. The same ideas power verified systems such as AWS's [Cedar](https://lean-lang.org/use-cases/cedar/), machine-checked mathematics, and today's AI theorem provers.

The course is built around one language, λ<sup>+</sup>, grown across five programming assignments, three in-class exams, and a worksheet in every lecture after the first.

## Logistics

- **Instructor:** Yu Feng (yufeng@cs.ucsb.edu)
- **TAs:** TBA
- **Lecture:** Mon & Wed, 5:00pm - 6:15pm, location TBA
- **Instructor's Office hours:** TBA, HFH 2157
- **Sections:** TBA
- **Office hours (TA):** TBA
- **Slack:** link TBA
- **Textbook (optional):** Pierce, [*Types and Programming Languages*](https://www.amazon.com/Types-Programming-Languages-MIT-Press/dp/0262162091) (TAPL)

## Schedule

Dates follow the UCSB Winter 2027 calendar (instruction 1/4–3/12). No lecture on Mon 1/18 (Martin Luther King Jr. Day) or Mon 2/15 (Presidents' Day). Every lecture from the second onward has an in-class worksheet, handed out electronically during lecture. Lectures are not recorded.

| Week | Date | Topic | Slides | Out | Due |
| ---- | ---- | ----- | ------ | --- | --- |
| 1  | Mon 1/4  | Hello, World! Why PL in the age of AI | [lec1](./lectures/lecture1.pdf) | | |
| 1  | Wed 1/6  | Lean 4 crash course I: functions, inductive types, pattern matching | | | |
| 2  | Mon 1/11 | Lean 4 crash course II: structures, type classes, `Option`/`Except`, `do` | | [hw1](./homework/hw1/) | |
| 2  | Wed 1/13 | Propositions as types: your first proofs | | | |
| 3  | Mon 1/18 | **No class: Martin Luther King Jr. Day** | | | |
| 3  | Wed 1/20 | Lambda Calculus I | | | |
| 4  | Mon 1/25 | Lambda Calculus II | | [hw2](./homework/hw2) | hw1 |
| 4  | Wed 1/27 | **Exam I** | | | |
| 5  | Mon 2/1  | λ<sup>+</sup> and Operational Semantics I | | [hw3](./homework/hw3) | |
| 5  | Wed 2/3  | Operational Semantics II: rule induction, determinism | | | |
| 6  | Mon 2/8  | Type Checking | | | hw2 |
| 6  | Wed 2/10 | Type Safety: progress and preservation | | | |
| 7  | Mon 2/15 | **No class: Presidents' Day** | | | |
| 7  | Wed 2/17 | **Exam II** | | | |
| 8  | Mon 2/22 | Type Inference I: constraints and unification | | [hw4](./homework/hw4) | hw3 |
| 8  | Wed 2/24 | Type Inference II | | | |
| 9  | Mon 3/1  | Polymorphism: Hindley-Milner | | | |
| 9  | Wed 3/3  | Polymorphism II and a glimpse of dependent types | | [hw5](./homework/hw5) | hw4 |
| 10 | Mon 3/8  | Curry-Howard and AI theorem proving | | | |
| 10 | Wed 3/10 | **Exam III** | | | |
| Finals | Fri 3/19 | | | | hw5 |

There is no final exam.

## Programming assignments

You will build one language, λ<sup>+</sup>, in Lean 4. Every assignment has two parts: **Part A** is code (graded by tests) and **Part B** is a proof about that code, checked by Lean. A Part B proof gets credit only if it compiles with no `sorry`, no new `axiom` and no `native_decide`; the autograder checks this with `#print axioms`.

| HW | Out → Due | Part A: build | Part B: prove |
|---|---|---|---|
| hw1 Lean warm-up | 1/11 → 1/25 | lists, trees, an expression evaluator | simple inductive facts, e.g. `reverse (reverse l) = l` |
| hw2 Lambda calculus | 1/25 → 2/8 | substitution, reduction strategies, Church encodings | substitution introduces no new free variables |
| hw3 λ<sup>+</sup> semantics and type checking | 2/1 → 2/22 | small-step and big-step evaluators, a type checker | evaluation is deterministic; the checker is sound w.r.t. the typing rules |
| hw4 Type inference | 2/22 → 3/3 | constraint generation, unification, an inferencer | progress (preservation for extra credit) |
| hw5 Polymorphism, with an AI co-prover | 3/3 → 3/19 | Hindley-Milner inference with let-polymorphism | preservation, completed with an LLM prover of your choice, plus a one-page reflection on where the AI got stuck and how you fixed it |

Assignment descriptions are in [`homework/`](./homework/), and each assignment's handout and submission instructions are posted when it is released. Everything is due at 11:59 pm Pacific on its due date.

## Grading

| Component | Weight |
|---|---|
| Exams I, II and III | 60% (20% each) |
| Five programming assignments | 30% (6% each) |
| In-class worksheets | 10% |

**Exams.** There are three closed-book, pencil-and-paper exams, held during lecture on Wednesday January 27, Wednesday February 17, and Wednesday March 10. There is no final exam.

**Cheat sheet.** You may bring a "cheat sheet" comprising a single letter-sized sheet of paper (you can use both sides if you wish).

**Worksheets.** We will have "in class" worksheets (10%) distributed electronically in each lecture (except the first) and which are to be turned in at the end of the lecture. Turn in 75% of the worksheets to get full credit. Responses will be graded on participation (not correctness).

Letter grades (no curving):

| Letter | Percentage |
|--------|------------|
| A+     | 95–100%    |
| A      | 90–94%     |
| A-     | 85–89%     |
| B+     | 80–84%     |
| B      | 75–79%     |
| B-     | 70–74%     |
| C+     | 65–69%     |
| C      | 60–64%     |
| F      | <60%       |

## Policies

1. We will not be podcasting lectures.
2. We will have worksheets to be filled in and submitted in every lecture after the first; they are distributed electronically in class.
3. We have a no-screens policy: students must keep their devices off during lectures, except for the few minutes needed to fill in and submit the worksheet. If you have a DSP accommodation that requires a device, please see the instructor in the first week.
4. We require all exams be taken on the announced dates and times (see Grading). There are no makeups or alternate sittings except for documented emergencies handled through the university's process; plan travel and interviews around these dates now.

## Integrity of Scholarship

University rules on integrity of scholarship will be strictly enforced. By taking this course, you implicitly agree to abide by the [UCSB Academic Integrity policy](https://studentconduct.sa.ucsb.edu/academic-integrity). In particular, all academic work will be done by the student to whom it is assigned, without unauthorized aid of any kind.

You are expected to do your own work on all assignments. You may, and are encouraged to, engage in general discussions with your classmates regarding the assignments, but specific details of a solution, including the solution itself, must always be your own work.

You may use Copilot/ChatGPT/Claude or any AI prover for your programming assignments. Lean decides whether a proof is correct, no matter who wrote it. But do so at your own risk: the three exams are pencil-and-paper and are built directly on the code and proofs in the assignments (derivation trees, proof outlines, reading a Lean goal and writing the next step). Doing well on them requires a thorough understanding of your own solutions. These exams will be entirely analog: no tools other than your brain, your cheat sheet, and a writing instrument are to be used.

Submitting, sharing, or publishing staff solutions or solutions from previous quarters is prohibited, as is leaving your own solution visible to others (e.g., in a public repository).

Incidents which violate the University's rules on integrity of scholarship will be taken seriously. In addition to receiving a zero (0) on the assignment/exam in question, students may also face other penalties, up to and including expulsion from the University. Should you have any doubts about the moral and/or ethical implications of an activity regarding the course, please see the instructor.

## Resources

You will find the [λ<sup>+</sup> materials](./homework/lamp.pdf) very helpful during
this course.

Setting up Lean: install [elan](https://github.com/leanprover/elan) and the Lean 4 extension for VS Code. Each assignment pins its Lean version in `lean-toolchain`; we use core Lean only (no Mathlib).

These resources are helpful for learning Lean:

1. [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/): Lean as a programming language. Matches the crash course.
2. [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/): propositions as types and tactics.
3. [The Hitchhiker's Guide to Logical Verification (2024 Edition)](https://lean-forward.github.io/hitchhikers-guide/2024): the chapters on operational semantics and inductive predicates complement weeks 5–6.
4. Pierce, *Types and Programming Languages* (optional): chapter 22 for type inference and polymorphism.
5. [Lean Zulip](https://leanprover.zulipchat.com/): the Lean community's chat; the "new members" stream is beginner-friendly.
