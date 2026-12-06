# Sneaky Robot RPS — Project Record

## Project and current status
- **Audience:** casual players who like beating a computer.
- **Persona (a guess to test, not a fact):** a casual player who likes beating the computer and comes back to see if they're getting harder to predict.
- **Main task:** play Rock, Paper, Scissors against a sneaky robot that tries to predict my next move, then see my saved results.
- **Dream:** A robot opponent with a personality that learns my habits, taunts me when it predicts me right, and gets smarter the more I play.
- **Promise:** A casual player can sign up, play RPS against a sneaky robot that tries to predict their next move, see their saved wins/losses/ties on a private dashboard, and update their display name and password.
- **Experiment:** Add a one-time "power card" (for example, see the robot's prediction once per game). If it makes the game confusing or breaks the saved scores, I'll remove it and keep the plain game.
- **Stack:** Python 3.12 + Flask + SQLite + Flask-Login, tested with pytest. Same language and test tools I used for RPS-001, and the course's Bot Lab example uses this stack with working accounts and saved scores, so I can build on a checked foundation and focus on the sneaky robot.
- **Deferred:** public leaderboard, multiplayer, email/password reset, online hosting.
- **Repository:** https://github.com/ac2928/sneaky-robot-rps
- **Current stage:** Review 4 (Improve and hand off). Full journey works; 42 tests, Black, Pylint and CI pass. Waiting on a classmate's review for the final fix and retest (see section 4).

## 1 · Plan

### Two concepts
| | A: RPS vs a sneaky robot | B: RPS with a power card |
|---|---|---|
| Idea | The robot watches my past moves and tries to predict and beat my next one. | Once per game I can play a special card, like seeing the robot's move. |
| Effort | Lower: the course's Bot Lab example already has a robot that counters a player's most common move, so I can customize it. | Higher: new rules, tracking whether the card was used, and more tests. |
| Fit with dashboard | Simple wins/losses/ties against the robot. | Scoring gets more complicated. |

**Choice:** A, the sneaky robot. **Reason:** I can finish the full account → game → dashboard journey reliably. **Tradeoff:** less new game mechanics, so B becomes my Experiment instead of being dropped.

**Assumptions still to check:** that casual players find the robot's predictions fun rather than frustrating, which a classmate will try.

### Five stories
| # | Story | Check |
|---|---|---|
| 1 | **Join and return:** As a casual player, I can sign up, sign in, and come back later. | A new account works; a duplicate username or wrong password shows a clear error; passwords are stored hashed. |
| 2 | **Play and save:** As a signed-in player, I can play a round against the sneaky robot, and my result is saved to my account. | The server decides the winner using the nine RPS rules and saves one result; repeating the same request doesn't save it twice. |
| 3 | **See my progress:** As a player, I can see my own wins, losses, ties, and recent rounds on a private dashboard. | A new account shows an empty-state message; totals are correct and still there after a refresh or restart. |
| 4 | **Maintain my account:** As a player, I can change my display name and my password by entering my current password. | After a password change, the old password fails and the new one works. |
| 5 | **Leave safely:** As a player, I can sign out, and nobody can see my private data afterward. | After logout, opening the dashboard directly is denied, and another player can't see my results. |

### Architecture sketch
    Player's browser
         |  (sign up, play a move, view dashboard, change name)
         v
    Flask web app
      - Accounts (auth.py): sign up / sign in / sign out, checks who you are
      - Game (game.py): takes my move, asks the robot for its move, decides the result, saves it
      - Robot + rules (rules.py): the nine RPS rules + the sneaky robot that predicts from my past moves
      - Dashboard / account pages: show only my saved results; edit name/password
         |
         v
    SQLite database
      - users (username, hashed password, display name)
      - rounds (which user, my move, robot move, result, time)

The robot picks its move without seeing my current move. **The core rules live in rules.py.** Results are saved under my account only, and the dashboard reads only my rows.

### Pattern experiment
- **Problem:** The robot needs a way to choose its move, and I may want more than one robot style later.
- **Two approaches:** (A) a simple if/else inside the game code, or (B) the Strategy pattern, where each robot style is its own small function, like sneaky_robot(history), that the game can swap in.
- **Planned comparison:** Build B and test both robot functions with the same move histories. Keep B only if it makes adding or testing a robot easier than the if/else; otherwise go back to the simpler code.

### AI experiment
- **Prediction:** I expect the AI to write the sneaky robot quickly, but it might accidentally let the robot see my current move, which would be cheating.
- **How I'll check:** I'll write my own test first, with expected results decided by me, proving the robot only uses my past moves, and run it against the AI's code.

### Full project plan (planning checklist)

**1. Scope, tasks and milestones**
- In scope: accounts, sneaky robot game, saved rounds, private dashboard, account maintenance.
- Out of scope: leaderboard, multiplayer, email reset, online hosting.
- Acceptance criteria = the "Check" column of the five stories above.
- Responsibilities: I build and test everything (individual project). A classmate reviews through a GitHub issue. AI (Claude) helps explain and draft; I check its suggestions.

| Milestone | Tasks (in priority order) |
|---|---|
| Review 2 (Nov 19) | Start from Bot Lab · add Sneaky Robot · robot tests · pattern + design experiment · CI |
| Review 3 (Nov 30) | Dashboard shows robot + history · account maintenance + ownership checks · try the power card experiment |
| Review 4 (Dec 6) | Peer issue → change → retest · setup instructions · AI-learning note |

**2. Technical architecture**
```
Browser → Flask (auth.py, game.py, rules.py, templates) → SQLite (users, sessions, rounds)
```
| Choice | Why it fits | Alternative and tradeoff |
|---|---|---|
| Flask | Small, I know Python, Bot Lab uses it | Django has more built in but is heavier to learn |
| SQLite | One file, no server, survives restart | PostgreSQL is better for many users but needs a server |
| Flask-Login + Werkzeug hashing | Maintained auth library (required) | Writing my own login is unsafe |
| Server-rendered pages (Jinja) | No JavaScript needed, easier to test | React looks smoother but adds a second codebase |

**3. Code architecture**
| Module | Responsibility |
|---|---|
| `rules.py` | The nine RPS outcomes and the robot strategies. No Flask, no database |
| `game.py` | Starts a round, asks the chosen robot for its move, saves the result once, enforces ownership |
| `auth.py` | Sign up, sign in, sign out, display name and password changes |
| `db.py` | SQLite connection and tables |
| `templates/` | The pages |

- **Strategy pattern:** each robot is a function `robot(history) -> move`, listed in `STRATEGIES`. Reason: I can add the Sneaky Robot without changing `game.py`.
- **SOLID:** Single responsibility (rules don't know about the web). Open/closed (new robot = new function, game code unchanged).
- **Sneaky Robot rule:** it looks at what I played right after my last move in earlier rounds, predicts I'll do that again, and plays the move that beats it. With no history it plays rock. It only gets earlier rounds, never my current move.

**4. Testing**
- Unit: the nine rules; each robot with fixed histories; Sneaky Robot never uses the current move.
- Integration: Flask test client with a temporary database. Sign up, sign in, play, save once, sign out, two users can't see each other's rounds.
- End-to-end: manual browser walkthrough each review (Playwright later if time).
- Local: `pytest` before every commit. CI: GitHub Actions runs tests and linting on every push and pull request.

**5. Linting and static analysis**
- Black (formatting) and Pylint (code problems), same tools as RPS-001.
- Run locally before committing and in CI. If a check fails: fix it. If a rule truly doesn't fit, disable only that rule with a comment explaining why.

**6. Build order and open questions**
1. Bot Lab base runs and its 30 tests pass ✅
2. Write my Sneaky Robot tests first, then the robot in `rules.py`
3. Add it to the opponent list and play it in the browser
4. Pattern experiment (Strategy vs if/else) and design experiment
5. CI workflow

- Open questions: Is the Sneaky Robot fun or frustrating? (classmate check) Does the power card fit in Review 3 or get dropped?
- How I'll improve the plan: after each review, update this section and record peer feedback as GitHub issues.

### Help received
Claude (chat assistant) explained the assignment and helped me organize my decisions; I chose the concepts, audience, and plan.

## 2 · First slice (Review 2)

### What I built
- Started from the course **Bot Lab** (Flask + Flask-Login + SQLite, 30 tests). Commit: "Start from course Bot Lab foundation."
- Added my **Sneaky Robot** in `rules.py`: it looks at what I played right after my last move in earlier rounds, guesses I'll do it again, and plays the move that beats it. No history or no pattern yet → rock.
- Added it to the database's allowed opponents (`db.py`), the opponent dropdown and the game page text.
- Added Black + Pylint (`.pylintrc`, each disabled rule has a reason) and a GitHub Actions CI workflow.

### Checks I actually ran
| Check | Result |
|---|---|
| `pytest` (30 Bot Lab + 7 mine in `tests/test_sneaky.py`) | 37 passed |
| My test that the robot never sees my current move | Passed |
| Black / Pylint | Clean / 10.00 |
| GitHub Actions CI | Green (run link in Canvas) |
| Browser: create account → play Sneaky Robot ×3 → dashboard shows 3 saved rounds | Worked |
| Browser: stop and restart the server → rounds still there | Worked |
| Browser: sign out → open `/dashboard` directly → "Sign in to continue" | Worked |

**Not checked yet (planned):** two-account isolation in the browser (covered only by Bot Lab's tests so far), Playwright end-to-end tests, real classmate review.

### Observation
In my 3 browser rounds the robot played rock every time. That's correct by my rule: I never repeated a move pair, so it had no pattern. It might feel boring at first; I'll ask a classmate whether it does.

### Pattern experiment: Strategy vs if/else
| | Strategy (what I used) | Simple if/else |
|---|---|---|
| Adding Sneaky Robot | 1 new function + 1 entry in `STRATEGIES`; `game.py` unchanged | Add another `elif` branch inside the `move()` route in `game.py` |
| Testing a robot | Call `sneaky_robot([...])` directly, no web server needed | Robot logic is inside a web route, so tests need the app + database |
| Downside | One more idea to understand (a dict of functions) | Fewer pieces at first |

**Decision:** keep Strategy. Adding my robot didn't touch the game code, and I could test it with plain lists. (The if/else version was compared on paper against the real code, not built and run.)

### Design experiment: two presentation approaches
- **A · Calm explainer (current):** after each round, show the moves and result, plus one line explaining how the robot thinks.
- **B · Sneaky personality:** after each round the robot reveals its guess ("I knew you'd play paper!").
- **Choice for this slice:** A, because it's clear and already checked. B fits my Dream and is planned for Review 3 if a classmate finds A boring. (B is not built yet.)

### AI note (expectation → result → next time)
- **Expected:** the AI might let the robot see my current move (cheating).
- **Result:** I wrote my tests first, including a cheating check, and saw them fail before the robot existed. With the robot added, 36 passed and 1 failed: the database only allowed the two original robots. The test caught it, I updated `db.py`, and all 37 passed. The robot only receives earlier, completed rounds.
- **Next time:** before coding, ask the AI to list every place a new opponent must be registered (rules, database, pages).

### Help received
- Course Bot Lab: accounts, saving, dashboard and 30 tests.
- Claude explained steps and drafted code; I decided the robot's expected moves, ran every check myself, and fixed the failures.

## 3 Integrated Build

**Repo:** https://github.com/ac2928/sneaky-robot-rps · **Research:** [RESEARCH.md](RESEARCH.md) · **Career research:** https://ac2928.github.io/portfolio/research.html
**Peer issue:** https://github.com/ac2928/sneaky-robot-rps/issues/2 · **Change:** https://github.com/ac2928/sneaky-robot-rps/pull/3 · **Robot tests:** [tests/test_sneaky.py](tests/test_sneaky.py)
Runs locally (`ARENA_PORT=8080 sh run.sh`); not hosted online (see tradeoffs in RESEARCH.md).

### What works end to end
Sign up / sign in → play Sneaky Robot → result saved on the server → private dashboard history (wins/losses/ties + recent rounds) → Account page to change display name and password → sign out.

### Changed
- **Peer review (classmate, issue #2)** suggested power cards, including seeing the robot's prediction. I built that piece: after each round the robot says *"I guessed you would play ___, so I played ___"* (or *"No pattern yet"*). Tests written first; PR #3.
- Decision: the "4th item that beats anything" and "second chance" cards would change the game rules and how results are saved, so they stay as later ideas.
- Added RESEARCH.md (sources + dates checked) and README links.

### Design / AI experiment outcome
- **Design:** chose **B (robot reveals its guess)** over A (calm explainer). Peer feedback showed players want to see the robot's thinking, and it fits my "sneaky" theme.
- **Pattern:** Strategy held up. Splitting the robot into `sneaky_guess` + `sneaky_robot` let me show the guess without changing how the robot plays.
- **AI:** I expected the AI might let the robot see my current move. My test proves it only uses earlier rounds, and the page rebuilds the same guess from rounds before that one.

### Checked
| Check | How | Result |
|---|---|---|
| Wrong password | Browser | "Username or password was not recognized. Try again." |
| Change display name + password | Browser (Account page) | New name on dashboard; signed in with the new password |
| Second user's access | Browser: opened my round's address from a second account | "Not found" |
| Same result saved twice | Browser: refreshed a result page | Dashboard count stayed the same |
| Expired session | Bot Lab test `test_expired_server_session_denied` | Passes (not tried in the browser) |
| Robot reveals its guess | Browser + `test_result_page_reveals_the_robots_guess` | Showed "I guessed you would play rock, so I played paper." |
| All tests / Black / Pylint / CI | Local + GitHub Actions | 42 passed, clean, 10/10, green |

**Reviewer re-check:** the classmate reviewed the screenshot and confirmed the robot's guess message makes sense; issue #2 closed. **Not checked yet:** Playwright browser tests.

### Next
For Review 4, have a classmate run the game and try one task, then fix what they find.

## 4 Improve and Hand Off

**Selected revision:** `main` · **Setup:** [README.md](README.md): `sh setup.sh`, then `ARENA_PORT=8080 sh run.sh`, open http://127.0.0.1:8080
**Task given to classmates (Dec 5, class review post):** sign up, play a few rounds, sign out, sign back in, check your saved results, then open an issue with what you tried, anything confusing, and one thing to change.

### Real peer review
- **Issue:** Pending. Waiting on a classmate.
- **Change:** Pending.
- **Retest:** Pending.

### Checks
| Check | How | Result |
|---|---|---|
| Automated tests | `pytest` | 42 passed |
| Formatting / lint | Black, Pylint | Clean, 10/10 |
| CI | GitHub Actions on `main` | Passing |
| Full journey | Browser: sign up → play → sign out → sign in → saved results | Pass (section 3) |
| Private data | Browser: second account opened my round's address | "Not found" (section 3) |

### Still needs work
- Runs locally only; not hosted online (see RESEARCH.md).
- No Playwright browser tests yet.
- The "4th item" and "second chance" power cards from issue #2 are deferred, because they would change the rules and how results are saved.

### AI learning note
- **What helped:** writing tests first. The tests caught that the database only allowed the original robots, and they prove the robot never sees my current move.
- **What I changed myself:** I split the robot into `sneaky_guess` and `sneaky_robot`, so showing its guess didn't change how it plays.
- **Next time:** before coding, ask the AI to list every place a new feature must be added (rules, database, pages), then check each one with a test.

### Help received
- Course Bot Lab as the starting foundation.
- AI (Claude) helped draft code, tests and this record. I ran every check myself.
- Classmate review in issue #2 (Review 3).