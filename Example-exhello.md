# exhello

The smallest simlib program: open a window, draw centred text on a cleared background, and wait for a key press.

![exhello screenshot](https://raw.githubusercontent.com/daver64/rsimlib/main/docs/examples/img/exhello.png)

## What it shows
- Initialising a windowed display with `set_gfx_mode`
- Clearing the screen and drawing centred text with `gprintf_center`
- Querying the active graphics backend name
- Presenting a frame with `show_video_bitmap` and `end_frame`
- Clean shutdown with `wait_for_graphics` and `shutdown`

## Key code

In `exhello.cpp`, `set_gfx_mode` opens the windowed display; the program clears it, draws centered text, presents the frame and waits for input before shutdown.
```cpp
    sl::Font *font = sl::get_default_monospace_font();
    if (!sl::configure_graphics_backend_from_args(argc, argv) ||
        !sl::set_gfx_mode(sl::GFX_AUTODETECT_WINDOWED, 800, 600))
    {
        return -1;
    }
    const int fontheight = sl::text_height(font);
    sl::Colour text_colour{0, 255, 0};
    sl::clear_to_colour(sl::screen, sl::Colour{45, 48, 56});

    sl::gprintf_center(1 + fontheight, text_colour, "Hello, world!");
    sl::gprintf_center(3 + fontheight * 2, text_colour, "Backend = %s",sl::graphics_backend_name().c_str());
    sl::draw_renderer_label();
    sl::show_video_bitmap();
    sl::end_frame();
    process_input();
    sl::wait_for_graphics();
    sl::shutdown();
```

## Running
```bash
./build/exhello
```

Accepts `--gl`, `--vulkan` and `--d3d12` (Windows only) to choose the graphics backend; the default is OpenGL on Linux and Direct3D 12 on Windows.

## Controls
| Input | Action |
|-------|--------|
| Any key, or closing the window | Exit |

## Key APIs
- `set_gfx_mode`, `configure_graphics_backend_from_args`, `shutdown` — [Application Lifecycle](api_reference#application-lifecycle--display-includedisplayh) · [`display.h`](https://github.com/daver64/rsimlib/blob/main/include/display.h)
- `poll_event`, `Event` — [Events](api_reference#events-input--timing-includeeventh-includeinputh-includesystemh-includegamepadh) · [`event.h`](https://github.com/daver64/rsimlib/blob/main/include/event.h)
- `clear_to_colour`, `show_video_bitmap`, `end_frame` — [Bitmaps](api_reference#bitmaps-offscreen-render-targets--drawing-includedrawh) · [`draw.h`](https://github.com/daver64/rsimlib/blob/main/include/draw.h)
- `gprintf_center`, `get_default_monospace_font`, `text_height` — [Typography](api_reference#typography--text-rendering-includefonth) · [`font.h`](https://github.com/daver64/rsimlib/blob/main/include/font.h)

## Source
[src/examples/exhello/exhello.cpp](https://github.com/daver64/rsimlib/blob/main/src/examples/exhello/exhello.cpp)

## See also
- [exfont](Example-exfont)
- [extriangle](Example-extriangle)
