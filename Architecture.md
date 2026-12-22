# Architecture

The project has a Python reference implementation and a browser implementation. The browser engine mirrors the Python behavior, with automated parity tests covering representative cases.

## Primary components

| Path | Responsibility |
| --- | --- |
| `reliance_planner.py` | Python CLI, questionnaire, fact base, forward chaining, symbolic planner, A* search, and uniform-cost comparison |
| `web/index.html` | Browser page structure and loading of the engine, UI, and configuration |
| `web/app.js` | Form population, local storage, result rendering, plan tracking, install behavior, and PWA setup |
| `web/engine.js` | Browser mirror of the Python expert system and planner |
| `web/config.js` | Optional HTTPS audio overview URL and title |
| `web/styles.css` | Responsive UI styling |
| `web/sw.js` | Network-first/offline-capable service-worker cache |
| `web/manifest.webmanifest` | Installable PWA metadata |
| `tests/parity.test.js` | 41 generated and boundary cases comparing browser and Python results |
| `tests/python_reference.py` | JSON bridge for evaluating Python cases from the Node parity test |
| `wordpress/ai-reliance-self-check/ai-reliance-self-check.php` | WordPress shortcode that embeds the hosted app |
| `.github/workflows/pages.yml` | Parity test and GitHub Pages deployment |

## Processing pipeline

1. Answers are collected through the CLI or browser form.
2. The answers become symbolic facts.
3. Six rules are repeatedly fired until forward chaining produces no new facts.
4. Flagged patterns mark their related habits as at risk.
5. Required support steps become additional planning goals.
6. A* search returns the lowest-cost sequence of setup and taper actions.
7. Uniform-cost search is run for comparison in the CLI and browser details.

## Python entry point

`reliance_planner.py` has a `main()` function. Running it without arguments starts interactive mode. `--demo` uses default answers once.

## Browser entry point

`web/index.html` loads `config.js`, `engine.js`, and `app.js`. On initialization, `app.js` builds the habit controls, restores saved answers, and calls `RelianceEngine.run(...)` when the form is submitted.

## Deployment entry point

The GitHub Actions workflow runs `node tests/parity.test.js` and, for pushes to `main`, uploads `web/` to GitHub Pages.
