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

## Video look (Akshita, 16 Dec 2026; now in the task prompt, step 5a)
- Burned-in captions ON, in the Shorts safe zone: `CAPLOOK` `y: 1250`, `maxW: 820`; 1-3 words per chunk, exactly one *gold word.
- No black first frame (end fade only). Frame 0 shows the danger at full brightness.

## Pacing + variety (Akshita, 17 Dec 2026; in the task prompt, steps 2e and 4)
Reason: retention data showed viewers stay through the hook, then most swipe away 5-11 s in, during the setup.
- Hook, ONE setup line, then the A/B choice starting by about 6 s (check data/lines.json: by 7 s at the latest).
- Total 30-40 s including the 3.3 s countdown, never over 42 s.
- Never two Shorts in a row with the same scene type (record "scene" in state.json; 5 of Shorts #7-#12 were car stories).

## Pinned topics (Akshita, 17 Dec 2026)
- A queue item with `"make_on": "<YYYY-MM-DD>"` is her pick for that day's run: make it that day, even if another topic has more proven views
  (it still counts as today's scene for the variety rule). Then remove `make_on` when it moves to pending.
- Christmas tree fire (home scene) is pinned to the 19 Dec run, so it goes live 20 Dec 05:30 IST (19 Dec 7 PM Eastern), before Christmas.
