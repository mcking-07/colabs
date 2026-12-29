# AGENTS.md

Umbrella repository indexing standalone Google Colab projects as git submodules.

## Submodules

- `inference/`: Anthropic- and OpenAI-compatible open-weight inference server on Google Colab.
- Commit changes inside the submodule first, then commit the updated submodule pointer in `colabs`.
- Keep each submodule self-contained (`.python-version`, `ruff.toml`, `.gitignore`, `LICENSE` live in the submodule).

## Checks

- Before committing, run `npx markdownlint-cli '*.md'`.
- `.markdownlint.json` holds the settings.

## Git

- Write commit messages as one line, lowercase, imperative, with a trailing period. No conventional-commit prefixes, no scopes, no bodies.
