Sequence turns speech into text on your own computer. Nothing is uploaded.

## Transcribing

1. Select the clips with speech on the timeline. Video with sound and audio clips both work.
2. Press **Alt+T**, or choose **Timeline > Transcript and captions from speech**. The window tells you what it's about to transcribe.
3. Pick a **Model** and a **Language** if you want to, then press **Transcribe selected clips**.

Only the parts of the clips that are on the timeline are transcribed, not the whole source file. To do just part of a clip, mark a range with **I** and **O** first, and only that stretch is transcribed.

A progress bar shows each step: downloading the model the first time, reading the sound, then listening, with a rough time left. When it's done it tells you how many words and lines it heard. **Stop** cancels without changing anything.

The **Fast** model is a 69 MB download the first time, and after that it works offline. If you ticked speech to text when you installed Sequence, it's already there. Larger models are more accurate and ask before they download. If Sequence says speech to text isn't installed, add it from **Plugins > Manage plugins > Built in**.

Transcribing the same clip again replaces its old text.

## Checking and editing the lines

![The transcript as timed lines](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/transcript.png)

The **Lines** tab lists the transcript as caption lines, each with its start and end time.

- **Click a time** to jump the playhead there.
- **Edit a line's words** right in the list. Clear a line to leave it out of the captions.
- **The scissors** cut that line out of the video and close the gap.
- **Show** switches between **These clips** (the clips you transcribed last) and **Whole timeline**.

When the lines look right, press **Add to video as captions**. They go on a caption track, timed to the speech. If there are already captions in that stretch, they're replaced instead of doubled up, so you can fix a line and add them again.

## Cutting by text

The **Edit by text** tab shows the whole transcript as text, for cutting:

| To | Do |
|---|---|
| Jump to a word | Click it |
| Cut words out of the edit | Select them and press **Delete**, or click **Cut the selected words**. They're removed from every track and the gap closes |
| Take out silences | **Remove pauses longer than** a time you choose. A short breath is left on each side of each cut |
| Undo | **Ctrl+Z**, like any other edit |

To style the captions, see [[Titles and Captions]].
