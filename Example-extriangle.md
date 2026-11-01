# extriangle

Immediate-mode 2D primitives: outlined and filled triangles drawn over a loaded bitmap.

![extriangle screenshot](https://raw.githubusercontent.com/daver64/rsimlib/main/docs/examples/img/extriangle.png)

## What it shows
- Drawing outlined triangles with `triangle`
- Drawing filled triangles with `trianglefill`
- Loading a bitmap with `load_bitmap`
- Centred text labels and the renderer label overlay

## Key code

In `extriangle.cpp`, `triangle` outlines and `trianglefill` fills triangles; the same primitives can use a loaded bitmap as their texture.
```cpp
    sl::triangle(
        sl::screen, 100.0f, 210.0f, 220.0f, 80.0f, 340.0f, 210.0f,
        sl::Colour{255, 210, 60});
    sl::trianglefill(
        sl::screen, 460.0f, 210.0f, 580.0f, 80.0f, 700.0f, 210.0f,
        sl::Colour{60, 180, 255});

    sl::Bitmap *texture = sl::load_bitmap("assets/textures/balloon_red.png");
    if (texture)
    {
        sl::triangle(
            sl::screen, 100.0f, 480.0f, 220.0f, 350.0f, 340.0f, 480.0f,
            texture);
        sl::trianglefill(
            sl::screen, 460.0f, 480.0f, 580.0f, 350.0f, 700.0f, 480.0f,
            texture);
    }
```

## Running
```bash
./build/extriangle
```

Accepts `--gl`, `--vulkan` and `--d3d12` (Windows only) to choose the graphics backend; the default is OpenGL on Linux and Direct3D 12 on Windows.

## Controls
| Input | Action |
|-------|--------|
| Any key, or closing the window | Exit |

## Key APIs
- `triangle`, `trianglefill`, `clear_to_colour` — [Bitmaps](api_reference#bitmaps-offscreen-render-targets--drawing-includedrawh) · [`draw.h`](https://github.com/daver64/rsimlib/blob/main/include/draw.h)
- `load_bitmap`, `destroy_bitmap` — [Bitmaps](api_reference#bitmaps-offscreen-render-targets--drawing-includedrawh) · [`draw.h`](https://github.com/daver64/rsimlib/blob/main/include/draw.h)
- `gprintf_center` — [Typography](api_reference#typography--text-rendering-includefonth) · [`font.h`](https://github.com/daver64/rsimlib/blob/main/include/font.h)

## Source
[src/examples/extriangle/extriangle.cpp](https://github.com/daver64/rsimlib/blob/main/src/examples/extriangle/extriangle.cpp)

## See also
- [exhello](Example-exhello)
- [exbitmap](Example-exbitmap)
- [exrotatesprite](Example-exrotatesprite)
