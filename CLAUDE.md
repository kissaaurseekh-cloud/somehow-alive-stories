# Somehow Alive Stories – repo notes

This repo belongs ONLY to the YouTube channel **Somehow Alive Stories** (@somehowalive.stories,
channel id UCHhMvL4i6QdY7BLQ7MJ1aSg). Owner: Akshita. Nothing from Kissa Aur Seekh goes here.
The full daily workflow lives in the scheduled task's prompt ("Somehow Alive Stories daily Short").

## Layout
- `state.json` – `{"done": [...], "queue": [...], "pending": [...]}`: stories made, upcoming ideas,
  and videos waiting for review / approved / uploaded.
- `videos/` – approved finals only: `<YYYY-MM-DD>-<slug>.mp4`, `.jpg` (thumbnail), `_en.srt`.

## Video hosting for the Zapier YouTube "Upload Video" action
The repo is public, so a pushed file is reachable at
`https://raw.githubusercontent.com/kissaaurseekh-cloud/somehow-alive-stories/main/videos/<file>`.
After pushing, check it returns 200 (`curl -sI <url>`) before passing it to Upload Video
(`video` field), the thumbnail field, or the caption action (`srt_url`).

## Keeping the repo small
After an upload is confirmed, `git rm` MP4s older than the 5 newest. Push with
`git -c push.negotiate=true push`.

## Rules
- Never upload anything Akshita hasn't approved.
- Her approval phrase (since 11 Dec 2026) is "Upload it" (earlier "Upload it!" also counts). A plain "OK"/"Okay" is not approval; ask her to reply "Upload it".
  The review message ends with that request and contains no other question.
- Upload only in the same turn as her "Upload it" reply (never from a reminder or unattended run): private + publish_at = next 05:30 IST, so YouTube publishes it.
- Every YouTube call uses the Somehow Alive Zapier connection
  (connection_id `02896c4a-cb04-8384-a205-723558ff5f39`), never the default (Kissa Aur Seekh) one.

## Video look: Akshita's decision of 16 Dec 2026 (overrides step 5a of the task prompt until the prompt is updated)
Reason: 95% of views come from the Shorts feed, where most people watch muted.
- Burned-in captions are ON again. Do NOT add `NO_BURNED_CAPTIONS`. Keep the skill's word-synced captions,
  moved into the Shorts safe zone: in `src/core/kit.js` set `CAPLOOK` `y: 1250` and `maxW: 820`.
  `caps` must be exact: 1-3 words per chunk, exactly one *gold word per chunk.
- No black first frame: in `src/main.js` make only the end fade, `const fade = clamp((T.dur - t) / 0.35);`.
  Frame 0 shows the danger at full brightness.
- Still add `await document.fonts.load('800 92px Inter');` after the first font load in `src/main.js`.
- QA also checks that captions are readable and never cover a card or the key action.
