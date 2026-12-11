# gotham ai prompt

the exact prompt we gave 4 ai coding models to build gotham city, batman's home city (the downtown skyline and wayne tower, the rainy streets and crime alley, the gcpd rooftop with the bat-signal, ace chemicals on the river, and arkham asylum on its island) as a stylized voxel scene that builds itself.

![one frame from the four-model gotham compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 6 10 15 20 25 29.9
```

that drops stills into `shots/` at those seconds.

to record your own 30s strip the same way we did (needs ffmpeg):

```bash
python tools/record_strip.py . strip.mp4 900
```

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the scene's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 30 seconds (900 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads and, for claude, cache writes). time is wall clock from start to finish of the run that made the strip. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models, run on dec 11, 2026 (started 7:44 am america/new_york). top to bottom:

| strip | model | lab | cli | time | price |
|---|---|---|---|---|---|
| 1 | gemini-4-hydrogen-high | google | agy | 7m 41s | $1.12 |
| 2 | swe-2-high | cognition | devin | 50m 10s | $2.02 |
| 3 | claude-fable-5-2 (high) | anthropic | claude code | 64m 06s | $21.68 |
| 4 | gpt-6-luna (high) | openai | codex | 11m 02s | $0.04 |

prices are api-equivalent from each run's token log × each lab's published list rates (per 1M tokens: gemini 4 hydrogen $1.50 in / $0.08 cached / $7.50 out, thinking included in output; swe-2 $3 / $0.30 / $15 (devin list price; there is a lower promo price we did not use, and swe-2 is free in the devin cli on pro); claude fable 5.2 $8 / $0.20 cache read / $40 out, cache writes $10 (5m) and $16 (1h); gpt-6 luna $0.10 / $0.01 / $0.50). they are not a share of a monthly plan. most of every price is cache reads from the model re-reading its own file between screenshot checks.

honest notes: the first random lineup (nemotron 3.5 lightning, grok 4.6 and gemini 3.8 flash, all through devin) hit a weekly usage quota at the smoke test, so those never ran. swe-2 (devin), claude fable 5.2 (claude code) and gemini 4 hydrogen (agy) took their spots. every strip you see is a real, unedited recording.

## what's in this repo

- `PROMPT.md` — the prompt, unchanged
- `shot.py` — the checker the prompt tells the model to run
- `tools/record_strip.py` — the frame-by-frame recorder we used for each strip
- `assets/preview.jpg` — one frame from the compare

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your scene.
