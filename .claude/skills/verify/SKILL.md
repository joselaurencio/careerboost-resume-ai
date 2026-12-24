---
name: verify
description: Check a change in this repo actually works before calling it done
---

Try to break the change, don't just confirm it.

## Steps

1. make a venv and `pip install -r requirements.txt`.
2. `python app.py`, open it, submit the form, try empty input.

## Report

- what you ran and what it printed
- what you could not test: deployment
