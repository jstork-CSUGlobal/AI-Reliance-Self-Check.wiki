# Reading Guide

This reading path starts with purpose and behavior, then follows the implementation from rules into the UI and deployment.

1. [`README.md`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/README.md) - Project goals, instructions, limitations, research context, and setup options.
2. [`reliance_planner.py`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/reliance_planner.py) - The clearest end-to-end reference implementation. Read settings and facts first, then `Rule`, `forward_chain()`, `TaperProblem`, `best_first_search()`, and `main()`.
3. [`web/index.html`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/web/index.html) - Shows the complete questionnaire and result regions.
4. [`web/engine.js`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/web/engine.js) - Maps the Python rules and search problem to browser and Node-compatible JavaScript.
5. [`web/app.js`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/web/app.js) - Traces browser form input through `E.run()` to local storage and rendered output.
6. [`tests/parity.test.js`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/tests/parity.test.js) - Defines the behavioral contract shared between implementations.
7. [Deployment workflow](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/.github/workflows/pages.yml) and [WordPress plugin](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/wordpress/ai-reliance-self-check/ai-reliance-self-check.php) - Cover static hosting and iframe embedding.
