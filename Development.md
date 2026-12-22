# Development

## Python

Python 3 is sufficient; the CLI uses the standard library only.

```bash
python reliance_planner.py
python reliance_planner.py --demo
```

Hours are entered in half-hour increments. Press Enter to accept the bracketed default.

## Browser

Serve `web/` with a local HTTP server:

```bash
cd web
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Parity test

Run the browser/Python parity test from the repository root:

```bash
node tests/parity.test.js
```

The test checks flags, at-risk habits, required support steps, actions, plan cost, and A*/uniform-cost expansion counts across 41 cases plus a support-only edge case.

## GitHub Pages

The workflow in `.github/workflows/pages.yml`:

1. Checks out the repository.
2. Installs Python 3.12 and Node.js 20.
3. Runs `node tests/parity.test.js`.
4. Uploads `web/` and deploys it to GitHub Pages for pushes to `main`.

Pull requests run the parity test but do not deploy.
