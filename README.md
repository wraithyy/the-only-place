# The Only Place

A short interactive film of everything, rendered live in the browser: the same 200,000 points of light
become the Big Bang, the cosmic web, a spiral galaxy, a young star system, a living planet and a DNA helix,
then pull back to a pale dot. Generative score in Web Audio, no media files.

- Hold to begin, let go to start the universe.
- Drag to turn it, hold still to hurry time, press to bend light.
- At the end, stay with the pale dot or lose it.

`after/` holds the sequel, **After** (about three minutes). It starts at the pale dot and runs forward: a Dyson swarm,
a galaxy wired into one mind, two minds merging, the last stars going out, a black hole, its evaporation, and a
last spark that the viewer holds and releases. That spark becomes the Big Bang of the first film. The two films
link to each other at their ends. `after/index.html?t=SECONDS` jumps there too.

The two films are bound into one loop:
- The Only Place now ends on "It is the first sentence. I should know." Its end card says
  "Someone is calling you from very far ahead" and links to `after/index.html?from=only`.
- After's score repeats one four-note motif, its voice. When After ends, the film fades out and opens
  `../index.html?from=after`. There the start screen reads "Hold it. It is yours now." and the first line
  becomes "…came out of that thought."
- In After, the pointer joins the merge of the two minds (T 62-80). The film waits at T 157 until the viewer
  holds and releases the last spark, or until 14 s pass.

## What is in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole piece: HTML, CSS, WebGL2 shaders and audio in one file. |
| `og.jpg` | 1200x630 preview image for link sharing. |

The only external request is Google Fonts (Instrument Serif, Inter). Everything else is inline.
Requires WebGL2 (all current desktop and mobile browsers).

## Run locally

```sh
npx serve site
```

Opening `index.html` directly from disk also works.

## Deploy (static hosting, no build step)

Pick one. Each serves the folder as-is.

- **Netlify Drop:** drag the `site` folder onto https://app.netlify.com/drop
- **Cloudflare Pages:** `npx wrangler pages deploy site --project-name the-only-place`
- **Vercel:** `npx vercel deploy site --prod`
- **GitHub Pages:** put the two files in a repository (root or `/docs`) and enable Pages for that branch.

After deploying, change `og:image` in `index.html` to the absolute URL of `og.jpg`
(for example `https://your-domain/og.jpg`). Some link-preview services ignore relative image URLs.

## Developer notes

- `index.html?t=SECONDS` jumps straight to a moment of the film (no click, no sound). Handy for screenshots.
- `index.html?t=SECONDS&clean` also hides the interface; `og.jpg` was rendered this way at `t=44`.
- Quality adapts to the device: render scale drops first, then particle count, based on measured frame time.
  Desktops with more than 4 cores start at 200k particles and climb to 400k and then 800k while frames hold 60 fps.
  Brightness is energy-conserving above 200k, so the extra particles make finer grain, not a brighter image.
  Phones stay at 90k. Append `?q=0`..`?q=6` to pin a tier when testing.

## How it was verified

- Every act rendered headless (SwiftShader) and inspected as contact sheets at 1280x800 and 390x780.
- Real-GPU frame rate measured in headless Chrome on Metal (Apple M2 Pro) at 2880x1800: 60 fps through
  the whole film, worst frame 33 ms. A CSS blur animation and an oversized text shadow on the big lines
  were found this way and removed (they halved the frame rate on retina).
- The score was rendered offline through an OfflineAudioContext and measured: peak about -1 dBFS,
  no clipping, no DC, a near-silent black cut (about -35 dB) with two heartbeats.
- Several independent code reviews (correctness, accessibility) with fixes applied.

## Accessibility

Begin button as an alternative to holding, Pause, Mute, arrow keys to turn, a "Keep it" button for the
ending, narration in an aria-live region, and reduced-motion support (no shake, no white flash, no grain).

## Credits

Made in one afternoon by Claude (Anthropic) with a team of Claude subagents: graphics, sound, narration,
interaction, performance, film-editing and code-review passes, integrated and tested by the lead session.
All narration is original. Facts: the universe is about 13.8 billion years old; the observable universe
has a radius of about 46 billion light-years; Earth formed about 4.54 billion years ago.

## Your star

During the galaxy in The Only Place (T 37-54), the film asks you to tap a star. The tapped point is found
by casting a ray onto the galaxy plane. A gold ring marks it and turns with the galaxy, using the same
differential rotation as the shader. The Answer link then carries `star=1` to After. There, your star is
the last one to go out at T 99. The last spark wears the same ring, and the narrator says
"One spark left. The star you chose." The Big Bang is made from your star.

## Draw in the dark

After "You are matter that woke up", The Only Place cuts to black for about five seconds and says "Draw in the dark."
Whatever the viewer draws becomes a small constellation: soft stars joined by faint lines. It then hangs in the
sky of the long view for the rest of the film. The Answer link carries it to After as `c=`: strokes are joined
by `-`, and each point is two base36 characters for its x and y within the drawing's own bounding box.
In After, the constellation appears in gold while the stars die ("We had memorised them"). At the last thought
it flares, and the new universe bursts out in its shape. After validates `c` and never puts it into the DOM as HTML.

## Narration voice

Both films are narrated by one voice, so the narrator of the first film turns out to be the one who speaks in After.
The clips in `vo/` (37 MP3s, about 1.7 MB) were rendered offline on this machine with Kokoro-82M (Apache 2.0)
through `kokoro-onnx`, using the voice `am_onyx` at speed .88. ffmpeg then lowered the pitch by about 10 %
and added a bass shelf, compression, a short echo and loudness normalisation to -18 LUFS.

The voice plays with each caption and the music dips under it. It stops while time is hurried and follows
Pause and Mute. The Voice button turns it off. No voice belonging to a real person was imitated.
