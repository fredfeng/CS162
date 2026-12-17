# CS162 Programming Languages — Winter 2027

Programming Languages are the bricks, mortar and steel of the information age. Over the last thirty years, a variety of languages with diverse features have been developed, expressive radically different perspectives of the idea of computation. CS 162 is an introduction to these different perspectives, the fundamental concepts of languages, and how modern language techniques and idioms can be used to engineer software systems. For this purpose, we will learn how to build a new programming language, λ<sup>+</sup>, from scratch, including its operational semantics, type checking, type inference, and correctness.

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

Dates follow the UCSB Winter 2027 calendar (instruction 1/4–3/12). No lecture on Mon 1/18 (Martin Luther King Jr. Day) or Mon 2/15 (Presidents' Day). Every lecture from the second onward has an in-class worksheet, handed out electronically during lecture. Lectures are not recorded. Reading refers to sections of TAPL.

| Week | Date | Topic | Slides | Read | Out | Due |
| ---- | ---- | ----- | ------ | ---- | --- | --- |
| 1  | Mon 1/4  | Hello, World! | [lec1](./lectures/lecture1.pdf) | | | |
| 1  | Wed 1/6  | OCaml crash course I | [lec2](./lectures/lecture2.pdf) | | | |
| 2  | Mon 1/11 | OCaml crash course II | [lec3](./lectures/lecture3.pdf) | | [hw1](./homework/hw1/) | |
| 2  | Wed 1/13 | OCaml crash course III | [lec4](./lectures/lecture4.pdf) | | | |
| 3  | Mon 1/18 | **No class: Martin Luther King Jr. Day** | | | | |
| 3  | Wed 1/20 | Lambda Calculus I | [lec5](./lectures/lecture5.pdf) | | | |
| 4  | Mon 1/25 | Lambda Calculus II | [lec6](./lectures/lecture6.pdf) | | [hw2](./homework/hw2) | hw1 |
| 4  | Wed 1/27 | **Exam I** | | | | |
| 5  | Mon 2/1  | λ<sup>+</sup> and Operational Semantics I | [lec7](#) | 10.3 | [hw3](./homework/hw3) | |
| 5  | Wed 2/3  | Operational Semantics II | [lec8](#) | | | |
| 6  | Mon 2/8  | Type Checking | [lec9](#) | | | hw2 |
| 6  | Wed 2/10 | Type Checking (continued) | | | | |
| 7  | Mon 2/15 | **No class: Presidents' Day** | | | | |
| 7  | Wed 2/17 | **Exam II** | | | | |
| 8  | Mon 2/22 | Type Inference | [lec11](#) | 22.1-22.4 | [hw4](./homework/hw4) | hw3 |
| 8  | Wed 2/24 | Type Inference (continued) | [note](#) | | | |
| 9  | Mon 3/1  | Polymorphism | [lec12](#) | | | |
| 9  | Wed 3/3  | Polymorphism (continued) | | 22.7 | [hw5](./homework/hw5) | hw4 |
| 10 | Mon 3/8  | Curry-Howard isomorphism | [CHI](#) | | | |
| 10 | Wed 3/10 | **Exam III** | | | | |
| Finals | Fri 3/19 | | | | | hw5 |

There is no final exam.

## Programming assignments

You will build one language, λ<sup>+</sup>, in OCaml. Assignment descriptions are in [`homework/`](./homework/), and each assignment's handout and submission instructions are posted when it is released. Everything is due at 11:59 pm Pacific on its due date.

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

You may use Copilot/ChatGPT/Claude etc. for your programming assignments, but do so at your own risk: the three exams will be heavily based on the assignments, and doing well in them will require a thorough understanding of the solutions to the programming assignments. These exams will be entirely analog: no tools other than your brain, your cheat sheet, and a writing instrument are to be used.

Submitting, sharing, or publishing staff solutions or solutions from previous quarters is prohibited, as is leaving your own solution visible to others (e.g., in a public repository).

Incidents which violate the University's rules on integrity of scholarship will be taken seriously. In addition to receiving a zero (0) on the assignment/exam in question, students may also face other penalties, up to and including expulsion from the University. Should you have any doubts about the moral and/or ethical implications of an activity regarding the course, please see the instructor.

## Resources

You will find the [λ<sup>+</sup> materials](./homework/lamp.pdf) very helpful during
this course.

These resources are helpful for learning OCaml:

1. [OCaml From the Ground Up](https://ocamlbook.org/): this is a good
   step-by-step introduction to OCaml.
2. [Real World OCaml](https://dev.realworldocaml.org/guided-tour.html): a
   comprehensive guide on OCaml: how to use it, the ecosystem and tooling, and
   common libraries.
3. [The OCaml system](https://ocaml.org/releases/4.11/htmlman/index.html): the
   official user manual for OCaml. Part I is helpful for seeing examples of what
   OCaml has to offer. You may also want to look at Part III, Chapter 17 for
   information on how to use the debugger.
4. [OCaml official documentation](https://ocaml.org/learn/)
5. [Learning OCaml in Y mins](https://learnxinyminutes.com/docs/ocaml/)
