# Contributing to DoomsBlerg Terminal

Thanks for helping improve `doomsblerg-terminal`.

## Guidelines
1. Fork the repository and create a branch from `main`.
2. Keep quantitative math deterministic in Python — never delegate financial calculations to an LLM.
3. Never commit API keys, `.env` files, or private tokens.
4. Run Python syntax/unit checks before opening a PR:
   ```bash
   python3 -m compileall backend
   python3 -m unittest discover -s tests
   ```

## Data sources
Prefer free, public, no-key-required APIs so the terminal continues running on a $0 budget.
