# Writing a film's shot list

A film's `shot_list` is the whole film as the video model will shoot it. Pass one to `create_film` to write a new film yourself, or take the one `get_video` shows for a finished film, change it, and send it to `reshoot_film`. It is shot as written: nobody rewrites it after you.

## The shape

- `voice`: one casting for the narrator (age, gender, accent, tone, pace), repeated into every clip so the voice holds across the cuts. `""` when nobody speaks.
- `clips`: each one is filmed on its own, as a separate take, with a hard cut to the next. A film of up to 15 seconds is one clip. A longer one is the fewest 15-second clips that hold it, or one more, each 5 to 15 whole seconds, adding up to the film's `duration_sec`. If the split is wrong the call says what it must be.
- In each clip, `shots` tile it from 0 to its `duration_sec`, timed from the clip's own start, each at least 2 seconds. Two to four shots in 10 seconds reads well; more than one shot every 2 seconds does not.
- `narration`: the exact words spoken over that clip. `soundscape`: the sound of the place.

## Each clip stands alone

The model never sees the other clips. Say again in every clip what must not change: the place, the time of day and the light, what the person looks like and wears, and what the product looks like. A clip that leaves these out gets new ones.

## Shots

- Name the shot size, the lens and one camera move. A camera cannot be locked off and orbiting at once; for energy, keep the camera still and let the subject move. Do not repeat the same move in consecutive shots.
- Concrete over abstract: "a baker's hands pressing dough flat on a floured steel bench" beats "craft and care". Show a feeling, never name it.
- Only the first shot introduces the place, the person or the product. Later shots carry on from it.
- Hands do one simple thing to the product per shot (pick it up, set it down, turn it to the light, press one button) while the other hand stays still. Never show a moving part being worked (a crank, a hinge, a lid, a zip) or anything soft being packed into something: the model invents mechanisms and melts cloth through bags. Show the product whole, at rest or carried.
- One time of day, one main light, one grade across the film. Put the brand colors in an object or a practical light, not over the whole frame.
- Compose for the aspect ratio. In 9:16, keep the subject centered with tight headroom.

## Words on screen

- At most two moments of text in the whole film, not per clip. Quote each exactly, six words or fewer, and say where in the frame it sits. Spell the brand exactly as the user does.
- In a film with no narration, one of those moments is a line beside the brand mark saying what the product does for the person using it.
- Never put a user interface, a browser window, a dashboard, another company's logo, subtitles, a split screen or a color code on screen.

## Narration

- An off-screen narrator, never someone in frame: nobody on camera speaks.
- In the film's language, about 2 words a second with a second of air at each end of a clip: 7 words in 5 seconds, 18 in 10, 29 in 15.
- Say the brand name once in the film. Never read out a URL.
- When the film has no narration, leave `narration` and `voice` as `""`.

## Sound

- `soundscape` is what the place sounds like: room tone, footsteps, materials, weather. Say what the loudest thing is.
- No music: the film's track is mixed in afterwards.

## The brand's pictures

- Motionflare gives the video model the brand's logo and product pictures as reference images, from the URL, the brief or the user's own images, and tells it what each one is, in every clip.
- For a finished film, `get_video` lists them in `reference_images`. "Image 2" in a direction means that picture, and `reshoot_film` keeps the same ones, so keep the numbers the shot list already uses.
- For a new film the list is not known yet: describe the product instead of numbering it.

## Changing a finished film

- Start from the `shot_list` in `get_video`. Change only what the user asked for and keep everything else word for word: a rewritten line or a changed light is a different film.
- Pass the user's request, in their words, as `change`. It labels the new version on the site.
- For another length, write the clips for it and pass the new `duration_sec` too; the length changes the price.
- It shoots the whole film again, priced like a new one: price first, as always.
