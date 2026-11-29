# Research: why I built Sneaky Robot RPS this way

Sources I used to choose my stack and security setup. "Checked" = the date I opened the source and confirmed it says this.
My career research (job postings) is on my portfolio: https://ac2928.github.io/portfolio/research.html

| Decision | Source | What it says (my words) | Checked |
|---|---|---|---|
| Use a real login library, not my own | [Flask-Login docs](https://flask-login.readthedocs.io/en/latest/) | Stores the signed-in user's ID in the session and lets you lock pages to signed-in users with `login_required` | Nov 29, 2026 |
| Store passwords as hashes, never plain text | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Passwords should be hashed with a slow password-hashing algorithm, and most frameworks have built-in helpers for this | Nov 29, 2026 |
| Protect every form from forged requests | [Flask-WTF CSRF Protection](https://flask-wtf.readthedocs.io/en/latest/csrf/) | `CSRFProtect` turns on CSRF protection for the whole Flask app | Nov 29, 2026 |
| SQLite instead of PostgreSQL | [SQLite: Appropriate Uses](https://www.sqlite.org/whentouse.html) | SQLite is meant for simple, low-to-medium-traffic sites and apps, not big shared servers | Nov 29, 2026 |
| Start from the course Bot Lab | [IS218 Bot Lab example](https://kaw393939.github.io/is218-studio/examples/full-game.html) | A complete Flask + SQLite account game the course says we can build on | Nov 29, 2026 |

## Where each choice lives in my code
- Flask-Login: `app/auth.py` (`LoginManager`, `login_required` on dashboard, account and game pages)
- Password hashing: `app/auth.py` (Werkzeug `generate_password_hash` / `check_password_hash`)
- CSRF: `app/__init__.py` (`CSRFProtect(app)`)
- SQLite: `app/db.py`
- My robot: `app/rules.py` (`sneaky_guess`, `sneaky_robot`)

## Tradeoffs I accepted
- SQLite is one file on my laptop, so the game is not hosted online. Fine for a class demo, not for many players at once.
- Building on Bot Lab saved time on accounts and security, so I spent my time on my own robot and its tests.