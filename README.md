# Paper Boat

Steer a folded paper boat down a rain-swollen street at night: one HTML file, no assets, every pixel and every sound made by code.

![Paper Boat gameplay](media/demo.gif)

**Play: https://heybono.github.io/paper-boat/**

## Controls

| | |
|---|---|
| Keyboard | `←` `→` or `A` `D` |
| Mouse | move the pointer left / right |
| Touch | drag anywhere |
| Sound | `M` or the button in the corner (audio starts on your first input) |

Collect floating lanterns and fireflies for points (lanterns in a row build a combo).
Leaves, bottle caps, drain grates and whirlpools soak the boat. Three hits and it sinks.
The current gets faster the longer you last. Your best score stays in your browser.

## How it works

- **One file, ~36 kB.** `index.html` holds the HTML, CSS, a GLSL fragment shader and the game in plain JavaScript. No libraries, no images, no audio files, no network requests.
- **The water is one fragment shader.** A domain-warped value-noise height field flows down the stream; its slope gives a surface normal, and that normal bends where the shader looks up reflections, so neon and lantern light breaks up on the ripples.
- **Rain rings are a cellular trick.** The surface is cut into grid cells; each cell restarts a ring at a hashed position on its own clock and adds the ring's slope to the normal. Two cell sizes, no particles, unlimited rings.
- **Neon signs are signed-distance shapes** (rings, bars, zigzags, chevrons) on the sidewalk, placed and colored by hash per street block, with a few that flicker. Their reflections are streaks across the water and in sidewalk puddles.
- **Lanterns are real lights.** Up to 16 lanterns, fireflies and pickup bursts are sent to the shader as uniforms; each lights the water around it and leaves a sharp reflection.
- **Whirlpools twist the water itself.** The shader rotates the noise lookup around each whirlpool center and draws log-spiral foam arms; in the game the whirlpool pulls the boat in.
- **Sound is synthesized with WebAudio:** looping filtered noise for rain, random tiny plinks for drops, pentatonic chimes that climb with your combo, a thump for hits and bubbles when you sink.
- **Deterministic capture mode.** `?demo=1` plays itself with a small autopilot that scores every lane for lanterns ahead and debris to avoid. Add `&capture=1` and the game stops using real time: a script calls `__frame(1/30)` per video frame, so recordings are smooth on any machine.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/        (play)
#        or http://localhost:8000/?demo=1 (autoplay)
```

## Made with an AI coding agent

This game was written by Claude (Anthropic's AI model) working as a coding agent: it wrote the code, played it in a headless browser, looked at the screenshots and changed what looked wrong. A person chose the idea and reviewed the result.

## License

MIT. See [LICENSE](LICENSE).
