---
name: launch-video
description: Plans and directs Motionflare videos. Motionflare turns a public website URL or a short brief into an on-brand motion graphics video (kinetic type, the product's real UI, brand colors, an original score). Covers writing the brief, choosing length and aspect ratio for the channel, confirming the credit price before anything is spent, waiting for the cut, phrasing revisions so they land, and exporting the MP4. Use when the user wants a launch video, product demo, feature announcement, promo, teaser, explainer or social clip (Reels, Shorts, TikTok, LinkedIn, X, Product Hunt) for a site, app or product, or asks to check, change or download a Motionflare video, even if they never say "Motionflare". Not for editing or converting existing footage, avatar presenters, screen recordings, or writing animation code.
compatibility: Requires the Motionflare MCP server, connected with the user's Motionflare account.
metadata:
  version: "1.0"
---

# Launch videos with Motionflare

Motionflare's own pipeline plans, animates, scores and checks the video. Your part is the brief, the user's consent to the price, and relaying what comes back. Never build the video yourself: do not write animation code, and do not use Remotion, HyperFrames or other video skills for a video Motionflare is making. The one thing you may write is a live-action film's shot list (section 10); Motionflare still shoots it.

## The loop

1. Brief: get the URL and fill only the real gaps.
2. Pick the length and aspect ratio for where the video will be posted.
3. Price: get it from Motionflare and tell the user.
4. Make: once they agree, create the video at that price.
5. Wait about 5 to 10 minutes.
6. Deliver: the watch link and what came back.
7. Revise: one clear change at a time, price first.
8. Export the MP4, price first.

## 1. The brief

- A public URL is the best input. Motionflare reads the page and uses its real logo, colors, copy and screenshots. Pass it as `url`.
- To steer the story (one launch, one feature, one audience), write a `brief` and put the site's URL inside it; leave `url` out. The page still supplies the logo and screenshots, and the brief drives the video. When both `url` and `brief` are passed, the brief is ignored.
- A brief with no URL at all has no logo and no screenshots: the product is drawn as interface and type.
- Write the brief in five lines: who it is for, the promise in one sentence, the one moment to show (a result, not the steps to it), the proof (a real number, customer or feature), and the next action in exact words, with its URL.
- Ask only about gaps that change the truth or the delivery, at most 3 questions. State the rest as one line of assumptions ("15 s, 16:9 for X, no narration") and carry on.
- Never invent features, numbers, customers, quotes, prices or dates. Motionflare does not invent them either, so give it the real ones. Use the user's copy word for word.
- Keep the brief consistent with the parameters: a brief that asks for another shape or language overrides `aspect_ratio` and `language`. The length always follows `duration_sec`.

Read references/brief.md for a strong and a weak brief.

## 2. Length and aspect ratio

Pick from the channel; ask only when it is unclear.

| Where it plays | aspect_ratio | duration_sec |
|---|---|---|
| Launch post on X, LinkedIn or Product Hunt | 16:9 | 15 to 30 |
| Reels, TikTok, Shorts, Stories | 9:16 | 10 to 20 |
| Landing page hero or loop | 16:9 | 10 to 15 |
| Feature announcement or changelog | 16:9 | 10 to 20 |
| Slides, docs, email | 4:3 | 10 to 20 |
| A full launch film | 16:9 | 45 to 60 |

- The plan sets the longest video: read `max_duration_sec` from `quote_video`. Free accounts make 10-second videos; 15 seconds is the default.
- A vertical version is laid out again, not cropped. Both shapes means two videos and two prices.
- Words: one short line (six words or fewer) every 2 to 3 seconds, plus the end card. A 15-second video carries 4 or 5 lines, not a feature list.
- Narration is off unless the user asks. Feeds autoplay muted, so the words on screen must carry the message.

Read references/channels.md for more on channels, words, motion and sound.

## 3. The price, every time

- `create_video`, `revise_video`, `confirm_video_change`, `retry_video`, `reformat_video` and `export_video` spend the user's Motionflare credits.
- Call them without `max_credits` first: they answer with the price and do nothing. Some apps show the user a confirmation form instead, which the user answers directly.
- Tell the user the price (and the balance when given) together with the settings the answer lists: length, aspect ratio, on-screen language, voice-over (the language it speaks and its voice; `voices` lists the others), captions, music, style and model. Ask whether to change any; the on-screen language left out is the account's last one, which may not be the one they want. The voice-over speaks the on-screen language unless `voice_language` says otherwise. Wait for a yes, then call again with the settings they chose and exactly that price as `max_credits`. "Just make it" skips creative questions, never the price.
- Never pass a `max_credits` the user has not agreed to. If a call answers `price_changed`, give the user the new price and ask again.
- Short of credits, or a plan without export: say so and share `plans_url` as information. Never push a purchase.
- `quote_video` answers "what would it cost" without doing anything.

## 4. While it is made

- A video takes about 5 to 10 minutes, a change a few minutes, an export a minute or two.
- If the call came back as a task, the app tracks the job itself: its task line shows each step as it happens, and the finished video comes back when it is done. Tell the user that, and keep the link for the finished video.
- Otherwise, tell the user they do not have to wait in the chat (the watch link shows the progress), and check with `get_video` no more often than `poll_after_sec`.
- A video that failed or is paused (`failed`, `needs_attention`): tell the user why, and `retry_video` picks it up where it stopped, price first as above.

## 5. Delivering

- Share `watch_url`. Once exported, share the download link from `get_video`.
- If you run commands on the user's computer (Claude Code, Codex, Cursor), open `watch_url` in their default browser once, when the video is first ready: `open` on macOS, `xdg-open` on Linux, `start ""` on Windows. ChatGPT and Claude show it in the card instead.
- `frames_url` is a contact sheet: one row per section, four frames each. Use it to know what each part shows, and never claim to have watched the video.
- After a change, relay `last_reply` as written. It says what was done, what was only partly done, or that a change could not be made and its credits were returned.
- Offer a short post for the channel to go with the video.

## 6. Revising

- Say where: "the opening", "the product shot", "the end card", or a time ("around 0:06"). Words like "this" or "here" do not reach Motionflare from the chat.
- Say what changes and what stays: "Only the end card: change the line to 'Start free today'. Keep everything else."
- Give colors as hex codes and new words in quotes.
- Send a length change in a message of its own.
- Several small notes can share one message. A different concept, story or tempo, a new section or a new length comes back as an offer to remake the whole video, priced like a new one: `get_video` shows it as `video_change`. Read it to the user with its price; `confirm_video_change` makes it once they agree.
- A few words on screen (a typo, a name, a price, a button): `edit_text` swaps them free and at once. Take the words exactly as `on_screen_text` in `get_video` lists them.
- Back to an earlier cut: `get_video` lists `versions`; `restore_version` brings one back, free, as the newest version.
- A different product or topic is a new video: use `create_video`.

Read references/revisions.md for phrasings that work, what each does, and what costs more.

## 7. Exporting

- `export_video` makes the MP4 at 1080p or 4K, at 30 or 60 fps (the same price), price first as above. When it is done, `get_video` shows the download link and a public share page (`export.share_url`).
- If you run commands on the user's computer (Claude Code, Codex, Cursor), save the finished MP4 for them with `curl -fL -o "<name>.mp4" "<download_url>"`, in the current folder unless they said where, and tell them the path. Elsewhere, give the link.
- The free plan does not include export: say so and share `plans_url`.

## 8. Another shape, sharing, the account

- Another aspect ratio for a finished video (9:16 for Reels, Shorts and TikTok from a 16:9 one): `reformat_video`. It makes a new video with the same story, words and music laid out again for the new canvas, priced like a new video of that length; the original stays. A film is shot again in the new shape instead: it replaces the one on show, which stays as a version on the site, and its MP4 link (`previous_download_url`) keeps working. Price first, as above.
- Just watching: in ChatGPT and Claude, the video's card plays a finished video before any export (its Play preview button), on every plan. Do not export only so the user can watch.
- A link to share: `share_video` gives a public page that plays the exported MP4. Export first if there is no MP4 yet.
- Credits, plan, renewal date, or whether the plan exports: `get_account`. It is free, so it is also the way to check the connection works. `plans_url` is for information only.

## 9. The user's own images

- A logo, product screenshots or photos of theirs make a video look like the product. Get them in one of two ways:
  - `import_image` with a public link straight to the image file. Works in any app.
  - `create_upload` when you can send a file over HTTP yourself (a terminal): give each file's size in bytes in `sizes`, then PUT each file, unchanged, to its `upload_url` with the same Content-Type.
- Pass the `image_id`s in `images` to `create_video`, or to `revise_video` to add them to a finished video as shots.
- Their own music under a new video (paid plans): where you can send a file yourself, `upload_music` gives an upload URL; PUT the MP3, WAV or M4A to it, then pass its `music_id` to `create_video`. The video is cut to the track's beat instead of getting an original score.
- PNG, JPEG or WebP, up to 10 MB each and 10 per video. An SVG logo has to be saved as PNG first. Every image is checked before it is used, and one that fails the check is left out.
- In ChatGPT, an image the user attached goes to `import_image` as `file`. In Claude's apps, `upload_images` shows a card where the user picks files from their computer; their image_ids come back in the conversation. Anywhere else, ask for a public link to each image.

## 10. Live-action films

- For a live-action brand film or commercial (real-looking people, places and products) rather than motion graphics, use `create_film`. Price and settings first, as above: the length, resolution and video model change the price; the language, aspect ratio and voice do not.
- `video_model` picks the model that shoots it, when the user names one. Free accounts always film on the default.
- Motionflare plans the film from the URL or brief. When the user wants a say in the shots or the exact words, write it yourself instead: pass `shot_list` and it is shot as written. Read references/film-shot-list.md before you write one.
- A film takes about 1 to 3 minutes; a long Seedance film up to 10. It comes as its MP4: `export_video` hands a paid account the download at no charge; a free account watches a watermarked preview.
- Every change shoots the whole film again, priced like a new one, price first. Two ways:
  - Let Motionflare plan it: `revise_video` writes the change up first, free; `get_video` shows it as `film_change`. Read it to the user, then `confirm_film_change` makes it.
  - Change it yourself: `get_video` shows the film's `shot_list`. Change what the user asked for, keep the rest as it is, and send it to `reshoot_film` with the request in the user's words as `change`.

## 11. Saved brands

- Anyone making videos for several clients keeps each client's brand on Motionflare: logo, colors, fonts, house rules (what every video must or must not say or show) and their own pictures. `list_brands` shows them. A video made from a website saves that site's brand by itself.
- A video for one of them: pass its `brand_id` to `create_video` or `create_film`. With no url or brief, the video is about the brand's website. A link to a saved brand's website picks that brand by itself; `brand_id` "none" leaves it out. The price answer names the brand: read it to the user with the other settings.
- `save_brand` saves a new brand (paid plans) from its website or a name, or changes one: name, description, house rules, colors (all four), its website, its logo (`logo`, an image_id) or more of its own pictures (`pictures`). A new website is read again, and what the user set by hand stays. A change reaches the videos made after it, never finished ones.

## Do not promise

- A font that is not on Google Fonts, or a silent video: neither can be changed from the chat. A Google Fonts typeface can. The narrator's voice and the user's own track are chosen when the video is made (`voice`, `music_id`), not changed afterwards.
- Recoloring the logo or screenshots.
- Footage, avatars or screen recordings.
- Any number, customer, quote or claim the user did not give.
- Any price that did not come from Motionflare.
