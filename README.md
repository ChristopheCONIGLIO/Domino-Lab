# Domino Lab

**One push. Your message.** Turn a photo, an emoji or a few words into a 3D domino animation. Watch the chain reaction reveal your card, then save it as an MP4.

[**Open Domino Lab**](https://christopheconiglio.github.io/Domino-Lab/) · [Illustrated guide](https://christopheconiglio.github.io/Domino-Lab/about.html) · [Watch the 10-second demo](images/demo.mp4) · [Download the editor](https://github.com/ChristopheCONIGLIO/Domino-Lab/raw/refs/heads/main/index.html) · [Report an issue](https://github.com/ChristopheCONIGLIO/Domino-Lab/issues)

![Domino Lab editor with a red heart and the word LOVE](images/builder.jpg)

## Make your first card

1. **Write a message.** On a phone, tap **Edit**. Enter up to 150 characters and select **Done**.
2. **Add a picture.** Choose **Add photo**, **Add emoji** or **Try a preset**. You can leave the message blank.
3. **Choose a path.** Try Bridge, Spiral or Slalom. Pick a color palette and a reveal pattern.
4. **Press Play.** Scrub through the animation to check the timing. Pick 10, 15 or 25 seconds.
5. **Save your video.** Choose 9:16 or 16:9, select **Export MP4**, then **Create video**.

| Christmas tree | Spiral and star |
| --- | --- |
| ![JOY with a Christmas tree](images/tree.jpg) | ![SHINE with a star](images/spiral.jpg) |

## Video quality

| MP4 preset | Frame rate |
| --- | --- |
| HD · 720p | 30 fps |
| Full HD · 1080p | 60 fps |
| 4K UHD · 2160p | 30 fps |

Choose **40, 48 or 64 dominoes per row**. The board grows vertically to fit your message. Try 48 for everyday use or 64 for photos. Video resolution is a separate setting.

![Export settings](images/export.jpg)

## Run locally

Download [index.html](index.html) and open it in a WebGL 2 browser. The editor runs in one file. Photos are processed locally and the browser can remember your last design on this device.

MP4 export depends on WebCodecs and the available video encoder. Try a recent desktop version of Chrome or Edge and reduce the resolution if 4K fails.

Download the whole repository to include the [guide](about.html) and demo. Select the Domino Lab logo to open the guide.

Built by [Christophe Coniglio](https://github.com/ChristopheCONIGLIO) with Three.js.
