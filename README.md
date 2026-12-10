# Twitch Giveaway Finder

A Python tool that finds live Twitch channels giving away computer hardware and peripherals, scores how legitimate each giveaway looks, and, once I approve a giveaway, watches the stream and redeems channel-point entries on a secondary Twitch account.

> **Status: in development.**

## Why I'm building it

Hardware giveaways on Twitch are easy to miss and full of scams. I wanted a tool that watches for them, filters out the junk, and enters the good ones for me with as little hands-on time as possible, without risking my main Twitch account.

## What it does

1. **Discover:** polls the Twitch Helix API for live streams in chosen categories and languages, then matches titles against hardware and giveaway keywords (whole words only, so "win" doesn't match "window").
2. **Verify:** briefly joins candidate channels in read-only chat over a raw IRC socket and looks for signs of a real giveaway (`!enter`, "winner", "drawing", mod or bot announcements).
3. **Score:** rates each candidate with a number rather than yes/no. Signals that raise it: title and chat agree, a specific model is named, an affiliate or partner channel. Signals that lower it: links in chat, "send your login" messages, a brand-new channel, high viewers with almost no chat.
4. **Remember:** stores flagged channels in SQLite so alerts aren't repeated, and raises trust in channels that have paid out before.
5. **Approve:** shows finds, scores and the reasons behind each score on my dashboard, where I approve or reject them. Auto-approval by score is planned for later.
6. **Watch and redeem:** for approved giveaways only, opens the stream in a dedicated Chromium profile logged into a secondary account, claims the bonus chest, and redeems the giveaway entry reward once points pass a threshold. At most two streams at once, with cooldowns and daily limits.

## Safety rules

- **The finder is read-only.** It uses the official Helix API with an app token, plus anonymous read-only chat. No scraping and no login.
- **Redeeming is opt-in.** It is off unless `AUTO_REDEEM=true`, only acts on giveaways I approved, and only ever uses a secondary account, never my main one. It never chats, follows, or spends points on anything but the giveaway entry.
- **No secrets in the repo.** API credentials live in a local `.env` file that is git-ignored.

## Tech stack

Python 3, `requests`, `python-dotenv`, SQLite, `csv`, a plain socket for chat, and Playwright (Python) driving Chromium for the redeemer. It runs on an Ubuntu thin client alongside my smart dashboard. I deliberately avoided async code and chat libraries to keep it simple and to learn how the protocols work. Google Sheets export via `gspread` is an optional last step.

## Setup

Requires Python 3 and a free Twitch developer application ([dev.twitch.tv/console](https://dev.twitch.tv/console)) to get a client ID and secret.

```
git clone https://github.com/ryansapp1206/Twitch-Giveaway-Finder.git
cd Twitch-Giveaway-Finder
python -m venv venv
venv\Scripts\activate
pip install requests python-dotenv
```

Create a `.env` file in the project root:

```
TWITCH_CLIENT_ID=your_client_id
TWITCH_CLIENT_SECRET=your_client_secret
```

Then run it from the project root with the venv active:

```
python main.py
```

*(Setup steps will be updated as the code lands.)*

## Roadmap

- [ ] 1. Authenticate, fetch filtered streams (categories, language, page cap), print title matches
- [ ] 2. Stage 1 scoring plus SQLite dedupe
- [ ] 3. Chat verification over a raw socket
- [ ] 4. Stage 2 scoring (channel age and type, streaming history), CSV log
- [ ] 5. Approve/reject on the dashboard
- [ ] 6. Always-on service on the Ubuntu thin client
- [ ] 7. Redeemer on a secondary account (bonus chest, entries above a point threshold)
- [ ] 8. Winner tracking, optional auto-approve, optional Google Sheets

## Main focuses for personal improvement

HTTP APIs and OAuth client-credentials auth, raw sockets and the IRC protocol, SQLite, rate limiting, browser automation, running a Linux service, and keeping secrets out of version control.

## Notes

`channel-log.md` is my hand-kept list of channels I've come across while testing.
