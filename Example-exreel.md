# exreel

Renders simlib's own showcase video: scripted scenes drawn by simlib, captured frame by frame, with a cinematic soundtrack synthesised by `generate_audio()`. ffmpeg encodes the result as a 1080p, 60 fps H.264 file of about 190 seconds (the size and frame rate are settable).

There is no screenshot because the output is a video. Render it yourself:

```bash
tools/render_reel.sh                    # writes simlib-reel.mp4 using Vulkan
tools/render_reel.sh demo.mp4 --scene terrain
tools/render_reel.sh reel4k.mp4 --size 4k      # or 720p, 1440p, 1280x720 ...
tools/render_reel.sh reel30.mp4 --fps 30
./build/exreel --preview --vulkan       # watch in a window, nothing is written
```

## What it shows
The default reel runs: title, a lit `exxeno` shooter (pulse-rifle fire and splats synced to the action), a stormy sea with a battleship (rain, low cloud, bow wave and wake, running lights, a lantern, a fluttering pennant, "Heart of Oak" on brass and drum and a rippling broadside), a props town flyover (day to night, lamps and sun shadows), flight, a night courtyard with local point/spot lights and shadows, 2D control panels, a 3D cockpit and cabinet, orbit, and the credits. The other scenes are kept and render with `--all` or `--scene`.

Scenes in the full set:
- 2D lighting with shadows, particles and Box2D collisions
- Joints: a rope bridge, a pendulum and a car on wheel joints
- Particle fountains with bloom, vignette and chromatic aberration
- Tilemaps with animated tiles and 2D lighting, and imported OBJ/glTF models
- PBR materials, weather (rain turning to snow), streaming terrain with clouds and trees, a Minecraft-style voxel island where day fades to night and golden torches take over
- 2D and 3D cellular fluids and a 400,000-particle compute-shader swarm
- Flight dynamics (an autopilot takes off from an airfield built from props, with a control tower, hangars, a water tower and a village, then climbs and banks over streaming terrain with hills, trees, clouds and atmosphere) and orbital mechanics (RCS pulses and a burn, then time warp while the camera pulls back from a procedural planet with clouds and atmosphere)
- Multithreaded rendering: the same 10,000 draws on one thread, then on several (Vulkan and Direct3D 12 only)
- A video pipeline in about 200 lines of application code

## Options
| Option | Meaning |
|---|---|
| `--vulkan`, `--gl`, `--d3d12` | Backend. OpenGL skips the multithreaded scene |
| `--out FILE` | Output video (default `simlib-reel.mp4`) |
| `--png-dir DIR` | Write numbered PNG frames instead of encoding |
| `--preview` (or `--no-record`) | Real-time playback in the window, nothing recorded |
| `--all` | Play every scene (the older full reel) instead of the default edition |
| `--scene NAME` | One scene, including those outside the default reel: `title`, `sea`, `town`, `tilemap`, `lights3d`, `physics`, `materials`, `shooter`, `effects`, `fluid2d`, `models`, `voxel`, `panels`, `cockpit`, `lighting`, `weather`, `fluid3d`, `compute`, `terrain`, `parallel`, `flight`, `orbit`, `outro` |
| `--seconds N` | Cap every scene at N seconds (quick tests) |
| `--silent` | No soundtrack |
| `--size SIZE` | Output size: `480p`, `720p`, `1080p` (default), `1440p`, `4k`, or an even `WIDTHxHEIGHT` |
| `--fps N` | Frame rate, 24 to 120 (default 60) |

## How it works

Every scene is a function of its time in the scene, and that time comes from the frame counter (`frame / fps`), never the clock. Physics, particles and weather are stepped with a fixed `1/fps` s. A run therefore draws the same pictures each time, and frames can be rendered faster or slower than real time. Two renders of the same scene produce identical frames.

Each frame is drawn into a 1920x1080 render target, so the layout does not depend on the window. `--size` makes ffmpeg scale that picture (Lanczos) to the output size, so every scene keeps the same composition; `4k` is an upscale, which still earns a higher bitrate tier on YouTube. The target is read back and piped to ffmpeg:

```cpp
scene.prepare(t);                      // offscreen work: 3D surfaces, lighting, post-processing
sl::begin_render_target(canvas);
scene.render(t);                       // composite onto the canvas
draw_overlay(scene.caption(), t, length);
sl::end_render_target();

sl::download_bitmap(canvas);           // RGBA8 into canvas->pixels
std::fwrite(canvas->pixels.data(), 1, canvas->pixels.size(), pipe);
```

The terrain scene waits for its background chunk streaming to finish before each frame, so detail does not depend on machine speed.

## Making a video of your own program

Copy the capture loop from `src/examples/exreel/exreel.cpp`: render into a render target, `download_bitmap()` it, and write the pixels to `ffmpeg -f rawvideo -pix_fmt rgba -s WxH -framerate 60 -i -`. Take all time from your frame counter and pass a fixed dt to anything that simulates. The soundtrack generator in `audio.cpp` shows how to mix `generate_audio()` notes into a WAV for muxing.

Requires `ffmpeg` (with libx264 and AAC) on your `PATH`.

## Uploading to YouTube

The output is YouTube-ready and can be uploaded as is: H.264 High profile, `yuv420p`, BT.709 colour tags, 1080p at 60 fps by default (CRF 17), AAC stereo at 48 kHz, and `+faststart` so playback begins before the upload finishes processing.
