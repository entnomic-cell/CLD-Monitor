# CLD Monitor

CLD Monitor is a Windows session-monitoring application for reviewing your PC for signs of cheats, bypasses, and attempts to interfere with the review. 

## How it works

1. Start CLD Monitor and enter your session key.
2. The app runs its checks and shows the results.
3. During the session, it sends check results and related activity to the website so JD members (only Justice Management+) can review them later.

Some checks need the app to run as administrator. If a check can't run, it should show as unavailable or needing review—not as a clean result.

## A few things to know

- A flagged result isn't automatic proof of cheating.
- CLD Monitor can't guarantee that a PC is cheat-free or catch everything.
- The app does not record your screen or collect any personal information.
- Session information is sent to the configured CLD Monitor website and can be reviewed by authorized JD members.

## For developers

The app is built with Electron, and its Windows check engine is written in Rust. The website and server code are in `hosting/` and `server/`. 

Keep server passwords, admin tokens, and other private credentials out of the app and source files.

Also yes, I used a bit of AI on this, so don't slander it bums.
