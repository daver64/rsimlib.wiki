# simlib Tutorial

Short, hands-on lessons that teach simlib in order. They complement the [Example Gallery](Examples): the examples show finished features, the tutorial shows how to build them up from nothing.

[← Back to README](Home)

**Who it's for:** anyone new to simlib. You should know C++; no game programming experience is assumed, and terms are explained when they first appear.

## How the lessons work

- Every lesson is **independent** and ends with a complete program, from about 40 lines to about 180 for the larger 3D and simulation lessons. Copy it into one `.cpp` file, build, run, then try the exercises.
- Do [Lesson 0](Tutorial-00-first-window) first. It covers the window, the main loop and building, which every other lesson assumes.
- Lessons load assets such as `assets/textures/atlas_grid.png`, so **run from the repository root**.
- Every lesson links to the matching example and API section for going further.

## Setting up once

Add a target to your own `CMakeLists.txt` (see [Configure a Consumer](building#configure-a-consumer) for using an installed copy):

```cmake
add_executable(lesson src/lesson.cpp)
target_link_libraries(lesson PRIVATE simlib)
```

Build and run with `./lesson`. Add `--vulkan` (or `--gl`) to choose a graphics backend; every lesson passes its arguments to `configure_graphics_backend_from_args`.

## Lessons

**Start**
- [Lesson 0: Your first window](Tutorial-00-first-window): the window, the loop, events and frame pacing.

**Track 1: a 2D game**
1. [Drawing and moving things](Tutorial-2d-01-drawing-and-input): shapes, keyboard and mouse.
2. [Sprites and animation](Tutorial-2d-02-sprites-and-animation): images, atlases and animated sprites.
3. [Tile maps and collision](Tutorial-2d-03-tilemaps-and-collision): a scrolling tile world with solid walls, and click-to-stamp splat decals.
4. [Text and sound](Tutorial-2d-04-text-and-sound): on-screen text, sound effects and music.
5. [Control panels](Tutorial-2d-05-control-panels): dials, knobs, switches and glowing lamps operated with the mouse.
6. [Lighting and particles](Tutorial-2d-06-lighting-and-particles): 2D lights, polygon shadows, flames and bloom.

**Track 2: a 3D scene**
1. [Your first 3D scene](Tutorial-3d-01-first-scene): a surface, a camera and meshes.
2. [Materials, light and transparency](Tutorial-3d-02-materials-and-light): textures, fog and blending.
3. [Models and a HUD](Tutorial-3d-03-models-and-hud): loading models and drawing 2D over 3D.
4. [Many objects and threads](Tutorial-3d-04-many-objects-and-threads): thousands of draws and parallel recording.
5. [Local lights and shadows](Tutorial-3d-05-local-lights-and-shadows): point and spot lights, sun and light shadows.
6. [Building a scene from parts](Tutorial-3d-06-building-a-scene-from-parts): houses, fences, trees, cars, rockets and satellites from the props library.
7. [A clickable 3D panel](Tutorial-3d-07-a-clickable-3d-panel): a cockpit or machine panel in the scene, with picking and glow.
8. [Terrain and sky](Tutorial-3d-08-terrain-and-sky): chunked-LOD landscape, forests, volumetric clouds and a fly-over camera.
9. [Voxel worlds](Tutorial-3d-09-voxel-worlds): block worlds, emissive light, and breaking and placing blocks.

**Track 3: simulation**
1. [Physics bodies](Tutorial-sim-01-physics-bodies): gravity, collisions and contacts.
2. [Joints](Tutorial-sim-02-joints): hinges, springs and dragging with the mouse.
3. [Weather](Tutorial-sim-03-weather): rain, hail and snow that change over time.
4. [Flight](Tutorial-sim-04-flight): an aircraft with lift, drag, thrust and control surfaces.

**Track 4: shipping an app**
1. [Packaging and backends](Tutorial-app-01-packaging-and-backends): a redistributable zip, shaders and choosing OpenGL, Vulkan or Direct3D 12.

## Where next

[Showcase Guide](showcases) for bigger demos, the [API reference](api_reference) for everything else.
