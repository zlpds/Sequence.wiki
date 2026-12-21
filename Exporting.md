Press **Ctrl+M** or click **Export** at the top right. The export settings list everything the export will use, and the file size estimate updates as you change them. Click **Choose where to save** to start.

![Export settings](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/export-settings.png)

## Presets

| Preset | Use it for |
|---|---|
| **Fastest** | Getting a file out as quickly as possible. Untouched H.264 and HEVC is copied instead of re-encoded |
| **Fast export** | Quick drafts and previews |
| **Balanced** | Most uploads. The default |
| **High quality** | Masters and archiving |
| **Smaller file** | Sending over chat or email |

### How Fastest works

When a stretch of the timeline is just a source clip with nothing on top, Fastest copies its video straight into the new file. On a cuts-only edit from one camera, it copies every whole group of frames and only re-encodes the few frames around each cut. Titles, transitions, effects and speed changes still have to be rendered, so only those parts cost encoding time.

## Encoders

**Encoder** set to Auto picks the fastest option your computer has. It tests the graphics card encoders it finds (NVIDIA NVENC, Intel Quick Sync and AMD AMF) and uses the one on your strongest graphics card. On a desktop with both a graphics card and a processor with built-in graphics, that's the graphics card. Short, small renders (720p or less) stay on the processor when it has eight cores or more, because that's quicker to start.

The render queue shows which encoder each export is using and how fast it's going, as a multiple of real time. If it had to fall back to the processor, it says why. That's useful to include if you report slow exports.

Sequence also splits the work so neither half of your computer sits idle. When the graphics card is doing the encoding, ordinary H.264 footage up to 1080p is read on the processor, which is quicker than making the card do both jobs. On a laptop with an RTX 3070 Ti that took a 1080p test export from 6.7 seconds to 4.1. Heavier footage, such as 4K or HEVC, is still read on the graphics card, and so is everything when the processor is encoding or has fewer than eight cores.

Encoding on the processor leaves two cores free and runs at a lower priority, so the rest of your computer stays usable.

## Formats

Video goes to MP4, MOV, MKV or WebM, or to a numbered sequence of PNG, TIFF or JPEG images. The codec is set in **Project settings**: H.264, HEVC, AV1, VP9, ProRes 422, ProRes 4444 or DNxHR. ProRes and DNxHR are for handing off to another editor or a colourist and go in a MOV file. DNxHR exports as HQ, or HQX when the project is 10-bit. Tick **Keep transparency** to keep the alpha channel in ProRes 4444, VP9 WebM and PNG or TIFF sequences. Sound-only exports go to MP3, WAV, FLAC or OGG. Tick **Also save the sound as a WAV file** to get the mix next to the video from the same render.

## The render queue

While an export runs, the bottom of the window shows how far along it is, which encoder it's using and how fast it's going, and roughly how long is left:

![Export progress in the status bar](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/export-progress.png)

Every export goes into the render queue (File > Render queue). It keeps going while you edit, and even after you close the project. Exports can be paused or cancelled, and anything that was interrupted when Sequence closed starts again next time it opens.

## Exporting part of a project

- **File > Export marked range** exports between the **I** and **O** marks.
- **Export selected clip** exports one clip with its linked sound.

## Vertical shorts

1. Click the frame size above the viewer and pick **Vertical short**.
2. Choose crop to fill, fit over a blurred copy, or fit with black bars. Click **Apply**.
3. Drag any clip in the viewer to keep the subject in shot. Add framing keys to pan across a shot while it plays.

The safe zone overlay shades the parts of the frame that app buttons and captions usually cover. The export uses the same framing as the viewer.

## Moving a project to another computer

**File > Collect project and media** copies the project and everything it uses into a folder or a zip that opens anywhere.

## Exporting without opening Sequence

See [[Command Line and Scripts]].
