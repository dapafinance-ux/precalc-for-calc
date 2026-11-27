# Precalc → Calc

An interactive web app covering every precalculus concept you need before calculus.

**Live site:** https://dapafinance-ux.github.io/precalc-for-calc/

## What's inside

- **9 modules**, in priority order of where calculus points are actually lost:
  1. Algebra Mechanics
  2. Functions
  3. Lines & Analytic Geometry
  4. Polynomial & Rational Functions
  5. Exponentials & Logarithms
  6. Trigonometry
  7. Sequences, Series & Sums
  8. Parametric, Polar & Vectors
  9. Bridge to Calculus (limits, secant → tangent)
- **10 interactive graphs:**
  - completing the square
  - function transformations
  - tangent lines
  - rational functions (holes and asymptotes)
  - exponentials and logs as inverses
  - unit circle
  - trig graphs
  - Riemann sums
  - polar curves
  - secant → tangent
- **62 randomized problem generators.** Every problem has a hint and a worked solution. Answers are checked numerically, so `sqrt(3)/2`, `√3/2`, and `0.866` are all accepted. Difference quotients are checked as expressions.
- **Spaced-repetition flashcards** (Leitner boxes) for the 90+ formulas you must know cold.
- **Mixed diagnostic exam** with a per-module breakdown and a full review of every answer.
- **Printable cheat sheet.**
- **[Magic Hexagon trainer](https://dapafinance-ux.github.io/precalc-for-calc/magic-hexagon/)** (`magic-hexagon/`) covers the 27 trig identities the hexagon encodes: 6 reciprocal, 12 quotient, 6 product, and 3 Pythagorean, plus 6 optional cofunction identities as a bonus. It has five tabs:
  - **Explore:** trace each identity on the hexagon and check it numerically at any x.
  - **Practice:** instant feedback on every answer.
  - **Test:** generated tests, including a 27-identity gauntlet.
  - **Sprint:** answer as many as you can in 60 seconds.
  - **All identities:** printable reference.

  The page has five question types: fill the blank, click the vertex, true or false, name the family, and build an identity. Every answer key is verified numerically.

Progress is saved in the browser's `localStorage`.

## Tech

The app is static HTML, CSS, and vanilla JS with no build step. KaTeX is vendored in `vendor/katex`. Graphs are drawn on canvas by a small custom plotter (`js/graph.js`), and a safe expression parser (`js/mathparse.js`) checks answers without using `eval`.

Run it locally with:

```bash
python3 -m http.server
```
