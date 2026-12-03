# Changes that land

A change message costs a small fee to read, plus the seconds of video it rewrites. A change aimed at one part costs less than "make it better". A change that needs a whole new video comes back as an offer, priced like a new video, which the user confirms at `watch_url`.

## The user says, you send

| The user says | Send to `revise_video` | What Motionflare does |
|---|---|---|
| "The opening is too fast" | "Slow the opening section to half speed" | Plays that section slower; it may not reach its last frame. For a calmer opening that still lands, send "Make the opening calmer and let the headline land." |
| "The product part drags" | "Speed up the product section to 1.5x" | Plays it faster; it finishes early and holds. |
| "The ending is too abrupt" | "Hold the end card longer" | The end card moves faster and rests longer; the video keeps its length. |
| "Make it 20 seconds" | "Make the video 20 seconds long", on its own | Stretches the video to the new length. |
| "Use our green" | "Use #1DB954 as the main accent and keep the background #FFFFFF" | Recolors the whole video. Ask for the hex code. |
| "Change the button text" | "Change 'Start free' to 'Try it free'" | Swaps the words in place. |
| "The hook is weak" | "Rewrite the opening line to say: '<the user's words>'" | Rewrites that section. |
| "We need it in Spanish" | "Put the on-screen text in Spanish" | Translates the words on screen. |
| "Bigger logo at the end" | "Make the logo bigger on the end card" | Rewrites the end card. |
| "The headline should pop" | "Make the opening headline larger and in the accent color" | Size, case, spacing and color can change; the font cannot. |
| "The music is too happy" | "Make the music darker" | New chords, same rhythm. |
| "Lose the drums" | "Take the drums out" or "Swap the drums for brushes" | Changes the instruments, keeps the notes. |
| "The cut into the end is boring" | "Make the cut into the end card an iris in #FF5A1F" | Restyles that transition: cut, split, iris, strips, whiteout, dive or curtain. |
| "Drop the pricing part" | "Remove the pricing section" | Removes it; nothing else is rewritten. |
| "Features before the logos" | "Move the logo section after the features" | Reorders the sections. |
| "Don't use that screenshot" | "Stop using the homepage screenshot" | Leaves it out from now on and rewrites where it appeared. |
| "The features part feels static" | "Add movement to the features section" | Rewrites that section. |
| "Something glitches at 6 seconds" | "Fix the glitch around 0:06" | Rewrites the section at that time. |
| "Undo that" | "Undo the last change" | Reverses it from the change history. |

## Comes back as an offer to remake

"More cinematic overall", "a faster tempo overall", "add a section about X", "a different concept or story", "start over". On a narrated video, changing the spoken words, the voice or the length is also a remake. The offer names the price; nothing is charged until the user confirms it at `watch_url`.

## Not a chat change, but another tool does it

- Another aspect ratio: `reformat_video` makes a new video with the same story laid out for the new shape (not a crop), priced like a new video.
- The user's own images, logos or screenshots: add them with `create_upload`, `import_image` or `upload_images`, then pass their ids in `images` to `revise_video` (or `create_video`).
- A Film (live-action) video: `revise_video` asks for the change, then `confirm_film_change` shoots it, priced like a new film. Or change its `shot_list` from `get_video` yourself and send it to `reshoot_film` (references/film-shot-list.md).

## Cannot be done from the chat

- Fonts, a narrator voice, a silent video, the user's own music track.
- Recoloring the logo or screenshots.

## Diagnose before you send

- "Too slow" usually means waiting with nothing happening, not slow motion. Name the part that waits.
- "Too fast" usually means too little time to read. Hold that line longer, or cut words.
- "Feels like slides": ask for movement that carries from one section into the next, in the part that feels static.
- "Looks cheap" or "looks like a template": name the fault (everything fading and sliding up the same way, bounce on the interface, floating loops, glow everywhere) and ask for the opposite in that part.
- One technique is the hero once per video; repeating it dilutes it.

## Writing the message

Name the part, say what changes and what stays, and why when it helps:

"Only the end card: change the line to 'Start free today' and hold it longer. Keep the colors and the music."
