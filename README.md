# Amer Karim — Calculus Project: from the function to the decision / مشروع التفاضل: من الدالة للقرار

The calculus the student actually has to decide with: differentiate a function,
draw the tangent, find the turning points, and answer the optimisation question
the problem is really asking. The page is in Arabic, like the book.

Live page: <https://amerkarim114-hab.github.io/Amer-Karim-Calculus-Project/>

## What it does

- **The derivative** — type a function of x and get its derivative worked
  symbolically, not numerically.
- **The tangent** at a point you choose, drawn on the plot.
- **Turning points** in a window you set, each named as a maximum or a minimum.
- **Related rates** — the sliding ladder, the expanding circle, the growing
  sphere, and two cars leaving a junction.
- **Optimisation** — the biggest open box from a square sheet of paper, and the
  least material for a closed can of fixed volume.

## Why the numbers can be trusted

`mathcore.js` holds the maths and is loaded by the page and by both test files.
`test.js` is the original smoke test and still runs unchanged; it checks the box
problem (a 30 cm sheet gives a 5 cm square base and 2000 cm³) and the ladder.
`test/mathcore.test.mjs` adds 14 groups, including the symbolic derivative
checked against a numerical one for six functions, the turning points of
x³ − 3x + 2 (a maximum at −1, a minimum at 1 with y = 0), the four related-rate
cases, and the two optimisation answers with the neighbours checked so the
"best" answer really is the best.

Both suites run in CI on Node 18, 20 and 22.

## Run it

```sh
git clone https://github.com/amerkarim114-hab/Amer-Karim-Calculus-Project.git
cd Amer-Karim-Calculus-Project
node test.js       # the original smoke test
node --test        # 14 test groups
```

Open `index.html` in a browser. No build step, no dependencies, no network
calls.

## Files

- `mathcore.js` — the shared maths core (parser, derivative, critical points,
  related rates, vectors, surds, optimisation).
- `common.js` — the shared page furniture: navigation, themes, canvas helpers.
- `app.js` — this page's logic.
- `index.html`, `style.css` — the page.
- `test.js` — the original smoke test, kept as it was.
- `test/mathcore.test.mjs` — the fuller suite.
- `.github/workflows/ci.yml` — runs both suites on Node 18, 20 and 22.

## Licence

MIT. See `LICENSE`.

Built by Amer Karim.
