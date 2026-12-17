# CO 250 · What’s left after the midterm

**Start at Lecture 10, Assignment 5.** Ordinary simplex through Lecture 9 was the cutoff ([@36](https://piazza.com/class/mtlpd1ajyfk4iy/post/36), [@41](https://piazza.com/class/mtlpd1ajyfk4iy/post/41), [@47](https://piazza.com/class/mtlpd1ajyfk4iy/post/47)). Two-phase simplex belongs here even though it started before the midterm date. [Full inventory](learn-inventory.md) · [Lecture index](lecture_slides/index.html) · [Review questions](../exams/final-review-questions.pdf) · [Worked review slides](lecture_slides/lecture_review.html)

The [outline](course_information/outline.html) gives an in-person, 150-minute final worth **55%** before transfers. Group work and quizzes each count 10%, midterm 25%, assignments 0%. You must pass the final, attend at least three quizzes and earn at least 50% overall. Missed quiz and group weights transfer under the outline’s conditions. The instructors describe broad, balanced coverage ([@107](https://piazza.com/class/mtlpd1ajyfk4iy/post/107), [@109](https://piazza.com/class/mtlpd1ajyfk4iy/post/109)). No exact question split or final aid rules were confirmed.

The outline explicitly prohibits GenAI use including processing course materials. Keep the files private and use the original sources for independent practice.

## Work through these in order

For each item, follow one lecture example, close it, attempt the assignment, then check the official solutions in the [inventory](learn-inventory.md). Tick it when you can do the last task unaided. **R** refers to the numbered review PDF questions.

- [ ] **Two-phase simplex** · [L10](lecture_slides/lecture10.html) · [L11](lecture_slides/lecture11.html) · §2.6

  Fix negative right-hand sides, add artificials and maximize their negative sum. Use Bland’s rule, explain what a negative optimum proves, and remove zero basic artificials before restoring the original objective. Finish with a certificate.

  **Practice** — [A5](../assignments/assignment5/assignment5-exercises.pdf) Q1, Quiz 3 Q3, R7.

- [ ] **Geometry and convex sets** · [L11](lecture_slides/lecture11.html) · [L12](lecture_slides/lecture12.html) · [L13](lecture_slides/lecture13.html) · §2.8

  Prove convexity with a line segment. Distinguish polyhedron from bounded polytope. Find vertices using independent tight rows, connect them to basic feasible solutions and disprove extremality with a midpoint. Review kernels, hyperplanes, faces and separation. Lectures 11–12 overlap.

  **Practice** — [A5](../assignments/assignment5/assignment5-exercises.pdf) Q2–4, Quiz 3 Q2, [A7](../assignments/assignment7/assignment7-exercises.pdf) Q2, R13.

- [ ] **Duality and complementary slackness** · [L13](lecture_slides/lecture13.html) · [L14](lecture_slides/lecture14.html) · [L15](lecture_slides/lecture15.html) · §4.1–4.3.1

  Dualize mixed rows and free variables. Explain weak versus strong duality and possible outcome pairs. Recover a missing optimum using slackness, then check feasibility and equal values. Handle degeneracy when the equations leave choices.

  **Practice** — [A6](../assignments/assignment6/assignment6-exercises.pdf) Q1–4, [A7](../assignments/assignment7/assignment7-exercises.pdf) Q4, G4, Quiz 4 Q1–2, R8–9.

- [ ] **Farkas and normal cones** · [L16](lecture_slides/lecture16.html) · [L17](lecture_slides/lecture17.html) · §4.3.2–4.4

  Verify a separating certificate and derive a variant by adding slacks. For maximization with ≤ rows, express the objective as a nonnegative combination of active outward normals. Reverse the objective for minimization.

  **Practice** — [A7](../assignments/assignment7/assignment7-exercises.pdf) Q1–2, [A8](../assignments/assignment8/assignment8-exercises.pdf) Q1, G5 Q1, Quiz 4 Q3, R10 and R14.

- [ ] **Minimum-cost perfect matching** · [L17](lecture_slides/lecture17.html) · [L18](lecture_slides/lecture18.html) · [L19](lecture_slides/lecture19.html) · §3.2

  Write the IP, relaxation and dual. Explain the alternating-cycle integrality proof. Find equality edges, a Hall-deficient set and its neighbours. Update potentials using minimum crossing slack, then certify a perfect matching by equal costs. Original costs stay fixed ([@91](https://piazza.com/class/mtlpd1ajyfk4iy/post/91)).

  **Practice** — [A7](../assignments/assignment7/assignment7-exercises.pdf) Q3, [A8](../assignments/assignment8/assignment8-exercises.pdf) Q2–3, Quiz 5 Q2, R11–12.

- [ ] **Integer programming** · [L19](lecture_slides/lecture19.html) · [L20](lecture_slides/lecture20.html) · [L21](lecture_slides/lecture21.html) · §6.1–6.3

  Use an LP bound, derive a floor cut from a fractional basic row, check validity and show it removes the LP optimum. Reoptimize. Watch negative fractions. Also review convex hulls, branching on floor/ceiling and pruning by infeasibility, integrality or bound.

  **Practice** — [A9](../assignments/assignment9/assignment9-exercises.pdf) Q1–2, G5 Q2, Quiz 5 Q3, R19.

- [ ] **Convex functions and subgradients** · [L20](lecture_slides/lecture20.html) · [L21](lecture_slides/lecture21.html) · [L22](lecture_slides/lecture22.html) · §7.1–7.4

  Use the definition, Hessian or closure under sums and maxima. Explain strict convexity and uniqueness. At a kink find the full set of supporting slopes. Prove why a zero subgradient certifies a global minimum. Never assume differentiability ([@93](https://piazza.com/class/mtlpd1ajyfk4iy/post/93), [@105](https://piazza.com/class/mtlpd1ajyfk4iy/post/105)).

  **Practice** — [A9](../assignments/assignment9/assignment9-exercises.pdf) Q3, [A10](../assignments/assignment10/assignment10-exercises.pdf) Q1, Quiz 5 Q1 and Q4, R15–16.

- [ ] **Convex NLPs and KKT** · [L22](lecture_slides/lecture22.html) · [L23](lecture_slides/lecture23.html) · §7.5

  Check convexity and strict feasibility separately. Write feasibility, nonnegative multipliers, complementary slackness and stationarity using subgradients as needed. Test candidate active sets. Explain why Slater makes the conditions necessary as well as sufficient here ([@106](https://piazza.com/class/mtlpd1ajyfk4iy/post/106)).

  **Practice** — [A10](../assignments/assignment10/assignment10-exercises.pdf) Q2, R17.

- [ ] **Gradient descent** · [L23](lecture_slides/lecture23.html) · [L24](lecture_slides/lecture24.html) · use slides

  Compute iterations, bound smoothness from the Hessian and justify a safe step using the descent lemma. For a quadratic, derive the full stable step range from the coordinate multipliers. Explain oscillation on absolute value. Try the [simulator](lecture_slides/demos/GradientDescent1D.html). Advanced Lecture 24 methods are lower priority, with no explicit blanket exclusion ([@97](https://piazza.com/class/mtlpd1ajyfk4iy/post/97), [@98](https://piazza.com/class/mtlpd1ajyfk4iy/post/98)).

  **Practice** — [A10](../assignments/assignment10/assignment10-exercises.pdf) Q3, R18.

## Check the whole course

- [ ] Do R1–6 without notes. Revisit [A1](../assignments/assignment1/assignment1-exercises.pdf)–2 for LP, binary and graph modelling, Lecture 4 for NLP modelling, [A3](../assignments/assignment3/assignment3-exercises.pdf) for certificates and SEF, [A4](../assignments/assignment4/assignment4-exercises.pdf) for bases and simplex. Use the [midterm](../exams/midterm-solutions.pdf) to check proofs and calculations.
- [ ] Mix R7–19 in a new order. For each miss, record the first incorrect line and redo a different example. The review slides use some different examples, especially for KKT and subgradients.
- [ ] Use the [2024 final](../exams/final-fall2024.pdf) for Q2(a) dual signs, Q3 cuts, Q4 alternatives, Q5 subgradients, Q6 convexity and Q7 short answers. Skip Q1 per [@99](https://piazza.com/class/mtlpd1ajyfk4iy/post/99). Q2(b) also uses shortest paths, so leave it for extra practice. Supplement with matching, KKT, gradient descent and two-phase simplex.
- [ ] Practise explaining why each certificate works. Related proofs can appear ([@89](https://piazza.com/class/mtlpd1ajyfk4iy/post/89)). Skip the KKT theorem proof, Lagrangians and saddle points ([@101](https://piazza.com/class/mtlpd1ajyfk4iy/post/101), [@102](https://piazza.com/class/mtlpd1ajyfk4iy/post/102)). Keep KKT applications.
