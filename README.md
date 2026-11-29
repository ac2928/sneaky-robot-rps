# Sneaky Robot RPS

Rock-paper-scissors against a robot that guesses your next move from your past moves, then tells you what it guessed.

- **Plan and review record:** [SPEC.md](SPEC.md)
- **Research (sources for my choices):** [RESEARCH.md](RESEARCH.md)
- **My career research:** https://ac2928.github.io/portfolio/research.html

## Run it on your computer
```
sh setup.sh
ARENA_PORT=8080 sh run.sh
```
Then open http://127.0.0.1:8080, create a made-up account, and pick **Sneaky Robot**.

## Checks
```
.venv/bin/python -B -m pytest -q -p no:cacheprovider
```