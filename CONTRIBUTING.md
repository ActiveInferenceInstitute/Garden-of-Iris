# Contributing

Thanks for your interest in Garden-of-Iris! This is an experimental,
research-oriented repository stewarded by the Active Inference Institute, and
all contributions are published publicly.

## Ground rules

- **No secrets.** The repository is public. Never commit API keys, bot
  tokens, or personal archives. The scripts read credentials from environment
  variables (`OPENROUTER_API_KEY`, `DISCORD_BOT_KEY`, `AIRTABLE_API_KEY`); see
  [.env.example](.env.example) for the shape of these variables.
- **No personal data.** Untracked inputs such as
  `prophet_thought_dump_ALL_THOUGHTS_2023.csv`, `data/tweets.js`, and
  `tarot_text.csv` are private archives — do not add them to git (they are
  already covered by `.gitignore`).
- **Match reality.** Documentation and comments must describe what the code
  actually does. If a claim in the docs is wrong relative to the source, fix
  the claim.
- **Small, focused changes.** Keep commits scoped and message them clearly
  (e.g. `docs: ...`, `fix: ...`).

## How to contribute

1. Fork the repository (or work on a branch of `main`).
2. Make your change, keeping the existing style.
3. Verify with the repository gate (one entry point, the same arms CI runs):
   - `pip install -r requirements-dev.txt -c constraints-dev.txt` (the exact versions the gate was last verified with),
   - `python scripts/gate.py` — the `fast` arm: the offline unit suite, which
     stubs the model client, so no API key is needed,
   - `python scripts/gate.py docs` — relative links and anchors plus the
     generated-number check,
   - `python scripts/gate.py syntax` — the compile check,
   - `python scripts/gate.py all` before proposing a merge; `models` needs
     network, and `gnn` needs Python 3.12–3.14. See the
     [run guide](docs/RUN_GUIDE.md) for prerequisites.
   Add a test when you change behavior.
4. Open a pull request against `main` describing what you changed and why.

## Refreshing pinned versions

`constraints-dev.txt` pins every package that `requirements-dev.txt` resolves to,
so the same commit installs the same test environment. To refresh it, create a
clean Python 3.12 environment, run `pip install -r requirements-dev.txt` (no
constraints), run `python scripts/gate.py all`, and on success replace the
package lines with `pip freeze` output (minus `generalized-notation-notation`,
which the `gnn` arm installs from `.github/gnn-pin.json`). Keep the header and
update its date. `requirements.txt` (the optional component set) stays unpinned.

## Reviewing documentation

If you edit `docs/` or this file:

- Prefer relative links between repository files.
- Keep table columns aligned with the actual CSV/JSON schemas (see
  [docs/architecture/DATA.md](docs/architecture/DATA.md)).
- State clearly when a script is a non-runnable sketch rather than implying
  it works (see [docs/architecture/ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md)).

## License

By contributing you agree that your contributions are licensed under the
repository's [CC BY 4.0](LICENSE) license.
