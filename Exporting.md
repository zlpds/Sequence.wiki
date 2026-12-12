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

**Encoder** set to Auto keeps small renders on the CPU and tests your graphics card's encoder for bigger ones. Sequence supports NVIDIA NVENC, Intel Quick Sync and AMD AMF, and the CPU is always there as a fallback.

## Formats

Video goes to MP4, MOV or WebM. Sound-only exports go to MP3, WAV, FLAC or OGG. Tick **Also save the sound as a WAV file** to get the mix next to the video from the same render.

## The render queue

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
