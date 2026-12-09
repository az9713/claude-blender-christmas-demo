
https://github.com/user-attachments/assets/42a62df0-003a-4398-a709-3cdd24d404ae
# Santa 2027 greeting


https://github.com/user-attachments/assets/8bb6d33a-a7a6-494c-9024-a38388716429


[![Santa 2027 greeting: click to watch with sound](docs/santa-2027-preview.gif)](https://az9713.github.io/claude-blender-christmas-demo/docs/)

**[Watch the video with sound](https://az9713.github.io/claude-blender-christmas-demo/docs/)** (the preview above is a silent 


Read the full write-up as a web page: **[how the greeting video was made](https://az9713.github.io/claude-blender-christmas-demo/docs/)** (also in [DEV_JOURNEY.md](DEV_JOURNEY.md)).

A 29-second animated Christmas and New Year greeting, 1920x1080 at 30 fps.
Santa's sleigh takes off from a lit-up snowy village, climbs past a rising
moon, traces "2027" across the sky in festive smoke with a firework after each
digit, gets comically dizzy, laughs "Ho ho ho!" and flies off as
"Merry Christmas & Happy New Year !" fades in, to a music-box "Jingle Bells".

## How it was made

1. **Prototype** in three.js, where every frame is a pure function of time, so
   timing could be reviewed and changed in a browser in minutes.
2. **Export** of the scene and all 871 frames of motion to JSON and binary data
   with Node.
3. **Rebuild in Blender 5.0** (the `bpy` Python module) with new hand-built
   characters and a soft animated-film look.
4. **Render** with Cycles on a rented Runpod RTX 3090 Ti, about four hours,
   about $1.50 in total.
5. **Finish** on the CPU: the greeting is composited onto each frame in 3D
   perspective, the soundtrack is synthesized with numpy, Santa's voice comes
   from Kokoro text-to-speech, and ffmpeg assembles the MP4.

The full story, with every tool, library, setting and cost, is in
[DEV_JOURNEY.md](DEV_JOURNEY.md).

## Layout

```
blender/        santa_bl.py, characters.py, style.py, render_hd.py,
                export.mjs, export_groups.mjs, preview and test scripts
blender/data/   exported scene and motion (~20 MB)
pod/run.sh      Runpod start script: install, render on GPU, encode, serve
finish/          overlay.py (greeting onto frames), music.py (soundtrack)
```

The three.js prototype source and the greeting-text script are not in this
repository; DEV_JOURNEY.md describes what they do.

## Requirements

- Node.js (with `canvas` for the greeting text)
- Python 3.11 with `bpy==5.0.1` for Blender work; numpy and Pillow for
  finishing
- ffmpeg
- An NVIDIA GPU for the full render (CPU works but takes 40+ hours)

## Credits

"Jingle Bells" by James Lord Pierpont (1857, public domain). Great Vibes font
(SIL Open Font License). Voice by Kokoro-82M (Apache-2.0). Built with
three.js, Blender, ffmpeg and Claude.
