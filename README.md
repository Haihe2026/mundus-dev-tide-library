# The Tide Library

![A walk through illuminated bookshelves reveals two manta rays beyond an open book.](preview.gif)

[Watch the ten-second film](demo.mp4) · [中文](README.zh-CN.md) · [Try the scene prompts](prompts.md)

A field guide lies open at the window. There's a spotted manta on the page and one swimming outside. **Is it alone?**

### Try a still world first

[Download the ZIP](https://github.com/Haihe2026/mundus-dev-tide-library/archive/refs/heads/main.zip), extract it and open [index.html](index.html) in a WebGL 2 browser. No server, installation or model is needed. For browsers without WebGL 2, use the film and the stills.

1. From the door, drag across the scene to look around. Press **Face window** to aim back at the arch.
2. Tap **Near / far** twice. Both views hold the water at 2.4 seconds. The shelf blocks part of the window from the door. Move the slider forward and watch the right edge.
3. **Reset** and **Play tour** to see both animals move. **Freeze sea** holds the water while the camera travels. Pause to inspect the book, lamp and floor. With the picture focused, use the arrow keys to step or turn.
4. **Save view** exports a 1280 × 720 PNG. Try making your own matching pair from the same room.

| Door | Window |
| --- | --- |
| ![One manta visible from the aisle](before.png) | ![A second manta appears past the shelf](after.png) |

[Compare the two stills on Teruns](https://teruns.com/before-after-studio?utm_source=github&utm_medium=tide_library&utm_campaign=before-after-studio). Load the pictures in order, select **Side by side**, expand **Adjust individual images** and fit both frames. The online editor makes a comparison from your images. The offline viewer supplies the walk and the changing viewpoint.

[Browse more runnable motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

### How the room works

[Speridlabs Mundus Dev](https://huggingface.co/speridlabs/mundus-dev) distinguishes a view from a single position in Fast from a scene you can move through in Dev. This exercise isolates that distinction. Turning your head cannot reveal everything behind a shelf.

The room uses textured planes, a perspective camera, a mirrored floor and a hand-drawn animated aquarium. The desk is a cutout. Movement follows one aisle, with a full horizontal turn. The underwater scene is painted on the far wall. See `draw(walk, yaw, time)` and `film(seconds)` in the HTML.

This is an original WebGL illustration. Neither model was run or benchmarked. No weights, splats or third-party media are included. [MIT](LICENSE) covers the example and its media. The [upstream code](https://github.com/speridlabs/mundus-dev) and [weight terms](https://huggingface.co/speridlabs/mundus-dev/blob/main/LICENSE.md) are separate.
