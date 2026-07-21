# AGENTS.md

## Cursor Cloud specific instructions

This repository is a personal **Python learning-notes** repo, not a deployable product.

- **Root `.py` files** (e.g. `第一-第三章.py`, `第五章变量.py`, `第四章（组）4-5集合4-6dict字典4-7思维图.py`) are raw IDLE REPL transcripts. They include `>>>` prompts, tracebacks, and intentional `SyntaxError`s, so they are **NOT runnable** as scripts (`python3 file.py` will fail). Treat them as study notes.
- **`SFT/`** is an empty scaffold for a future Supervised Fine-Tuning workflow (`data/`, `configs/`, `scripts/`, `outputs/` hold only `.gitkeep`). No code, configs, or data exist yet.
- **No services, servers, or apps.** There is nothing to run as a long-lived process or to serve on a port.
- **No dependency manifest** (`requirements.txt`, `pyproject.toml`, etc.), **no build**, **no tests**, and **no lint** config exist. The only runtime is the system `python3` (3.12 in this environment).
- To sanity-check the environment, run Python directly (e.g. `python3 -c "print('hello')"`) rather than executing the transcript files.
