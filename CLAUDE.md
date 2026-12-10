# Twitch Giveaway Finder

Python tool that finds live Twitch channels giving away computer hardware (and peripherals), scores how legitimate each one looks, opens approved streams in Chromium, and redeems channel-point giveaway entries on a secondary Twitch account. The end goal is as hands-off as possible. For now I approve each giveaway myself before anything is redeemed; auto-approval is a later, opt-in step. It is also a learning project, so learning matters as much as the finished tool.

## Environment
- Develop on Windows with VS Code and `venv`.
- Runs on a thin client: Ubuntu with Chromium. It also hosts my smart dashboard, so keep it light on CPU and memory.
- Explain new concepts in plain language the first time they appear.

## How to help me
- Work in small steps, one new concept at a time. Don't write the whole project.
- Default: you explain the idea, I try it, you review and fix. Give full code only if I ask or I'm stuck.
- Explain why, not just what. When fixing my code, say what was wrong.
- If I paste an error, explain what it means before the fix.
- Keep code simple and readable. No extra classes, abstractions, or libraries beyond the stack below.
- Tell me what to run and what output to expect.

## Hard rules
- **The finder is read-only.** Discovery, verification and scoring use only the official Helix API (client-credentials token) and anonymous read-only chat (`justinfan` nick). No scraping, and the finder never logs in as anyone.
- **The redeemer only ever uses the secondary account.** It runs in its own Chromium profile that is logged into the secondary account only. Never my main account, and never my everyday Chromium profile.
- **Redeeming is opt-in and gated.** It does nothing unless `AUTO_REDEEM=true` in `.env` (default off). Even when on, it only redeems in channels I have approved. Auto-approving by score is a separate setting, `AUTO_APPROVE=false` by default, added later.
- **Redeem only the channel-point reward that enters the giveaway.** Never spend points on other rewards, never type in chat, never follow or subscribe.
- **Act like one real viewer.** At most 2 streams open at once, a cooldown between opening tabs, a random delay before each redeem, a cap on redeems per channel per day, and a daily schedule window. Never open a burst of tabs.
- **Stop on surprises.** If the page looks different than expected (button missing, captcha, login prompt, error), stop and alert me instead of retrying or guessing.
- **No hardcoded secrets.** Twitch ID and secret live in `.env`, loaded with `python-dotenv`. Keep `.env`, `venv/`, `*.db`, the redeemer's browser profile folder (`browser-profile/`), and any Google service account JSON key in `.gitignore`. Never print the secret, and never store the secondary account's password in code or `.env` (log in by hand once in its profile).

## Stack
Python 3, `requests`, `python-dotenv`, SQLite, `csv` for the log. Chat is a plain socket to `irc.chat.twitch.tv` (no `twitchio`, no async). The redeemer uses Playwright for Python (sync API) with a persistent Chromium profile. `gspread` only as an optional last step.

## How it works
1. **Discover:** poll Helix "Get Streams" every few minutes. Filter by `game_id` (look up category IDs once with Search Categories) and `language`, and cap the number of pages (make the cap a setting; print pages used and the lowest viewer count reached). Pages start from top viewers, so the cap misses the smallest channels; narrow categories matter more than the cap. Match titles on hardware plus giveaway keywords, including channel-point wording ("channel points", "redeem", "points giveaway"). Match whole words ("win" must not match "window").
2. **Verify:** join candidates only, briefly, in read-only chat over a raw IRC socket (`NICK justinfan12345`, `JOIN #channel`, answer `PING` with `PONG`). One connection can join several channels; don't join many at once (Twitch rate-limits joins). Look for `!enter`, "giveaway", "winner", "drawing", channel-point redeem announcements, US/NA-only wording, and bot or mod announcements.
3. **Score** (a number, not yes/no), in two stages. Do the cheap check before the expensive one:
   - Stage 1 (free): title keywords plus fields already in Get Streams (viewer count, `started_at`).
   - Stage 2 (candidates only): one batched Get Users call for `broadcaster_type` and `created_at`, Get Videos and Get Channel Stream Schedule for streaming history, plus chat observation (activity, links, winner messages).
   - Up: title and chat agree, specific model named, bot or mod announcing, affiliate/partner, regular streaming history, prize fits the channel's usual content, US/NA wording, organic chat, past winners.
   - Down: links in chat, "send your login" or "DM me" messages, off-platform payment, brand-new channel, no hardware named, high viewers with almost no chat.
   - Prefer low-competition giveaways (fewer viewers or entries).
   - Twitch doesn't expose location, so US is a hint, not proof.
4. **Remember:** store flagged channels in SQLite with their status (`found`, `approved`, `rejected`). Raise a channel's trust when winner messages appear later.
5. **Output:** dedupe alerts, append to a CSV (channel, title, hardware, score, reasons, time), and write a small JSON or local status page the dashboard can show, with approve and reject actions.
6. **Watch and redeem** (secondary account, approved channels only, `AUTO_REDEEM=true` only): open the stream in the redeemer's Chromium profile, claim the bonus chest, and redeem the giveaway reward when the balance passes the threshold setting. Log every redeem to SQLite and the CSV.

## Build order
1. Authenticate, fetch filtered streams (categories, language, page cap), print title matches
2. Scoring stage 1 plus SQLite dedupe
3. Raw-socket chat verification
4. Stage 2 scoring (Get Users, Get Videos, schedule), CSV log
5. Approval: dashboard JSON or status page with approve/reject, stored in SQLite
6. Run as an always-on service on the Ubuntu thin client (systemd), with restarts and logs
7. Redeemer: Playwright opens approved streams on the secondary account, claims the bonus chest, and redeems above the threshold, with all limits above
8. Winner tracking, then optional auto-approve by score, then optionally Google Sheets

## Conventions
- Run `python main.py` from the project root with the venv active.
- Settings (page cap, score thresholds, point threshold, max tabs, cooldowns, schedule window, `AUTO_REDEEM`, `AUTO_APPROVE`) live in one place, not scattered through the code.
- Handle API failures (expired token, rate limit) instead of crashing silently.
- Split into `scoring.py`, `db.py`, `chat.py`, `redeemer.py` only when `main.py` gets hard to read. The redeemer should be its own file from the start.

## Channel log
Notes on channels I've found are in `channel-log.md`. When I tell you about a channel, add an entry there in the format at the top of that file.
