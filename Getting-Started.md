This takes you from a fresh install to an exported video in about ten minutes.

## Install

Download [SequenceSetup.exe](https://github.com/zlpds/Sequence/releases/latest/download/SequenceSetup.exe) from the latest release and run it. It installs to `%LOCALAPPDATA%\Programs\Sequence` for your user only, so it doesn't ask for admin rights. It adds a Start menu entry and asks what else to install: the AI app connector, voice isolation, speech to text (a 69 MB download) and a desktop shortcut. Everything starts ticked, and **Plugins > Manage plugins** adds or removes any of them later. Updates keep whatever you chose.

The installer isn't code-signed yet, so Windows SmartScreen may say it "protected your PC". Click **More info**, then **Run anyway**.

If you'd rather not install anything, the release also has a portable ZIP. Unzip it anywhere and run `Sequence.exe`.

![The welcome window](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/welcome.png)

The first time Sequence opens it asks two things. It can run a ten-second playback test that picks preview settings to suit your computer, and it can switch the keyboard shortcuts to Premiere Pro's or DaVinci Resolve's. **Help > Set up playback and shortcuts** brings it back.

Sequence needs Windows 10 or 11 on x64. Any graphics card with Direct3D 11 works, and NVIDIA, Intel and AMD cards also get hardware decoding and encoding.

## Make a project

Sequence opens on the projects screen. Click **New project**, give it a name and pick a frame shape: widescreen 1080p, vertical short, portrait 4:5, square, 4K or cinema. Click **Create project** and it's saved right away in `Documents\Sequence Projects`.

You can change the frame shape later from the viewer, and the frame rate and everything else from the sliders next to the project name in the title bar.

## Find your way around

![A tour of the editor](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/editor-tour.png)

1. **Media and Effects.** Your clips, and every effect, transition and text animation, ready to drag onto the timeline.
2. **Viewer.** Plays the timeline. Select something and drag it to move it, a corner to resize it, or the round handle to rotate it.
3. **Inspector.** Every setting for whatever you've selected, with ◇ buttons to animate them.
4. **Timeline.** Your tracks, clips, captions and markers. Drag the ruler at the top to scrub.
5. **Mixer.** A fader, pan, mute and solo for each audio track.
6. **Export.** Opens the export settings.
7. **Status bar.** What just happened, and while an export runs, how far along it is and about how long is left.

Press **F1** at any time for the keyboard shortcut sheet.

## Bring in footage

Drag video, audio and image files onto the media panel on the left, or press **Ctrl+I**. Thumbnails and waveforms fill in on their own.

Drag a clip from the media panel onto the timeline. Video with sound lands as a linked pair: the picture on a video track, the sound on an audio track below.

## Cut it together

| To | Do |
|---|---|
| Play and pause | **Space**, or **J** / **K** / **L** for back, stop, forward |
| Step a frame | **Left** / **Right** |
| Split at the playhead | **Ctrl+B** |
| Trim | Drag either edge of a clip |
| Delete and close the gap | **Shift+Del** |
| Trim to the playhead and close the gap | **Q** for the start, **W** for the end |
| Add a title | **Ctrl+T** |
| Undo | **Ctrl+Z** |

Select a clip and the inspector on the right shows its settings in tabs: the clip itself, its **Effects**, and **Animate** for keyframes. Titles add a **Style** tab and audio clips a **Mix** tab. Click the diamond next to any slider to keyframe it.

The **Effects** tab next to **Media** lists every effect, transition and text animation. Drag one onto a clip, or select clips and double-click it.

Press **Ctrl+Shift+P** to find any command by name, and **Ctrl+Alt+K** to change the keys. If you're coming from Premiere Pro or DaVinci Resolve, the shortcuts window can switch to their layout. The full default list is on [[Keyboard Shortcuts]].

## Save

Press **Ctrl+S**. Sequence also autosaves every 30 seconds to a separate copy, so if it ever closes before you save, the project's card says "Unsaved changes" and you can restore it. **Ctrl+Alt+S** saves a numbered version alongside the original.

The **X** in the corner takes you from the editor back to your projects, asking about unsaved changes first. Click it again there, or use **File > Exit**, to quit.

## Export

Press **Ctrl+M** or click **Export** at the top right.

![Export settings](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/export-settings.png)

**Quality** is the main choice:

- **Fastest** copies untouched H.264 and HEVC straight into the file instead of re-encoding it. On a plain cuts-only edit from one camera this is close to instant.
- **Balanced** is the default and suits most uploads.
- **High quality** and **Smaller file** trade size for quality one way or the other.

Everything else is optional. **Loudness on export** set to -14 LUFS suits YouTube and most streaming sites. Click **Choose where to save** and the export goes into the render queue (File > Render queue). You can keep editing, or even close the project, while it renders.

To export only part of the timeline, mark it with **I** and **O** and use File > Export marked range.

## Make a vertical short

1. Click the frame size above the viewer and pick **Vertical short**.
2. Choose what happens to clips that don't fit: crop to fill, fit over a blurred copy, or fit with black bars. Click **Apply**.
3. Drag any clip in the viewer to keep the subject in shot. Add keyframes to pan while it plays.

The safe zone overlay shades the areas that app buttons and captions usually cover.

## Next

- [[Editing]] covers the timeline in more depth.
- [[Effects and Motion]], [[Sound]] and [[Exporting]] go through the rest of the editor.
- If something doesn't work, try [[Troubleshooting]].
