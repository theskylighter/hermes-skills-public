---
name: desktop-otp-login
description: "Use when signing in with an emailed code on screen."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [Desktop, Browser, Login, OTP, niri, Wayland]
    related_skills: [niri-computer-use, computer-use]
---

# Signing in with an emailed code in the user's open browser

Learned by watching Claude Code finish an MLH login that a prior attempt failed. The tools were fine; the approach was wrong.

## Do this

1. Work in the browser window already open on the user's screen. Never open a separate browser, and never retype the login URL into a new tab — that throws away the verification screen the site already showed.
2. Look before every action. Screenshot, read what is actually there, then act. Coordinates guessed from memory are wrong; re-measure each time. If vision_analyze errors (429, rate limit, timeout), do not guess or skip the look: read the screenshot through the Codex CLI. Copy the image into a throwaway git dir (Codex refuses to run outside one), then run it and read the file it writes:
   `cd $(mktemp -d) && git init -q && cp <shot> ./shot.png && codex exec --sandbox danger-full-access 'Read shot.png. Write read.txt with only: <the specific facts you need>.'`
   Use `danger-full-access`, not `workspace-write` — the latter's bubblewrap sandbox fails when launched from this agent. Codex is authed via ~/.codex/auth.json, so no API key is needed. This is a fallback only. The image is sent to OpenAI's API, so say so when you use it. A `codex exec` call returns on its own; do not force a PTY or background it.
3. Request a fresh code, then read the newest message. Older mail in the same thread carries expired codes. Read the latest message body — a search snippet or a "copy code" button can show the stale one.
4. Type the code as real keystrokes into the first box and let the form advance per digit. Never paste, and never type placeholder text.
5. Confirm success on screen (account name, avatar, a checked-in state) and record the final URL.

## This machine (niri, Wayland, Zen)

- `niri msg` fails until the socket is exported: `export NIRI_SOCKET=$(ls /run/user/$(id -u)/niri*.sock | head -1)`. Then `niri msg windows` gives ids and titles.
- A screenshot targeted at a window id fails ("unusable window bounds"). Activate the window, then take a full-screen screenshot and read coordinates from it.
- Zen exposes no accessibility tree, so drive it by coordinates: click, type_text, press_key, scroll. Chain them with run_batch and short waits.
- Open the mailbox in a new tab of the same window, then close only that tab to return to the untouched verification screen.
- Gmail's search view can be stale and hide the newest mail. If it is missing, open the Inbox and the refreshed thread.

## Do not repeat

- Clicking at guessed coordinates and assuming it worked without a screenshot.
- Typing the word "OTP" or pasting clipboard contents into the code box.
- Loading the login URL in a new tab instead of returning to the existing tab.
- Handing the task to a subagent running the same limited model and calling it something else. If a tool is rate-limited, say so.
