# Evals for the design-tokens skill

Each folder is one test case in the layout that `claude plugin eval` reads: `prompt.md`, `case.yaml`, and `graders/`.

The cases run the skill on real projects: an audit of a project with its own token scheme, an audit of a project that owns its tokens, a proposal for a new status colour, a proposal for a floating layer, and the creation of a token set from nothing.

- The paths in the prompts point to projects on the author's machine (`/Users/konstantinvelichko/work/...`). Change them to run the cases elsewhere.
- Run every case with the skill and with the previous version of the skill. Compare the pass rates.
- The folder is outside `files` in `package.json`, so the package does not include it.
