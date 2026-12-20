Preview and export go through the same mixer, so what you hear while editing is what ends up in the file.

## The mixer

The mixer sits beside the timeline. Every audio track has a fader, pan, mute and solo. Double-click a fader to reset it to 0 dB, or the pan to center it.

Tracks can feed **buses** through sends. Click **+ Bus** to add one. The master has its own effects chain under **FX**.

## Effects on a clip

Select an audio clip and open **Effects** in the inspector. Built in:

- EQ and filters, plus a parametric EQ
- Gate, compressor and limiter
- Reverb
- De-esser and noise reduction

## VST3

VST3 effects show up in the same list. Sequence looks for them in the two standard folders:

- `C:\Program Files\Common Files\VST3`
- `%LOCALAPPDATA%\Programs\Common\VST3`

Each VST3 plugin runs in its own process, so if one crashes it doesn't take Sequence down with it.

## Cleaning up voices

Select an audio clip and open **Cleanup** in the inspector:

- **Isolate the voice** takes out music, wind, traffic and room noise and keeps the voice. It runs once in the background, then plays straight from the result.
- **Level the dialogue** brings quiet and loud lines to the same level, slowly enough that it doesn't pump.
- High-pass, low-pass and a noise gate are there too.

**Level** has **Level to -16 LUFS**, which measures the selected clips and sets their volume to match. **Timeline > Level selected clips to -16 LUFS** does the same.

If Isolate the voice says it isn't installed, add it from **Plugins > Manage plugins > Built in**.

## Ducking music under speech

Right-click a music track's name and tick **Duck under the other tracks**. The music turns down whenever another track has sound, by the amount under **Duck by**.

## Volume and fades

Volume can be drawn as an envelope right on the clip. **Ctrl**+click the line to add a point, drag a point to move it, and double-click a point to remove it. Each fade can pick its own curve.

Speed changes keep the pitch of the sound.

## Loudness

Export settings have **Loudness on export**. -14 LUFS suits YouTube and most streaming, -16 suits podcasts and -23 is the broadcast standard. A limiter keeps peaks under -1 dB.

## Voiceover

**Ctrl+Shift+R** records from your microphone onto a new track, starting at the playhead.

For ADR, mark the line with **I** and **O** and press **Ctrl+Alt+R**. Each take lands on an ADR track over the line, and earlier takes are kept in the **ADR takes** bin.

To flatten a track, right-click its name and choose **Bounce to a new track**.

## Removing silences

Select the clips and choose **Remove silences** from the right-click menu, or **Timeline > Remove silences from the selected clips**. Sequence listens for every gap longer than half a second and cuts it out, leaving a short breath on each side. The gaps close up, and everything on the other tracks moves with them so b-roll and captions stay in sync. Linked picture and sound stay linked.

It works out what counts as quiet from each clip's own sound, so room noise under a voice is still treated as silence. If several clips play at once, a stretch is only cut where all of them are quiet. **Ctrl+Z** puts everything back.

This doesn't need a transcript. If you've transcribed the clip, **Remove pauses** in the transcript window does the same job using the words.

## Beats

Select a music clip and choose **Find the beats** from the right-click menu. Small ticks appear along the bottom of the clip, one per beat, and Sequence tells you the tempo.

With snapping on, clips, trims and the playhead now snap to those beats, so cutting on the beat is a matter of dragging. The beats belong to the song, so every clip of it on the timeline has them, and they move with it when you slide it. **Clear the beats from the selected music** in the command palette (**Ctrl+Shift+P**) takes them off again.

Songs with a steady tempo work best. On a live recording that speeds up and slows down, check a few ticks against the waveform.

## Text to speech

![The text to speech window reading three captions aloud](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/text-to-speech.png)

Choose **Timeline > Text to speech…**, type what you want said, pick a voice and a speed, and press **Add to timeline**. The voice goes on a new audio track at the playhead. **Listen** plays the first line before you add it.

To have titles or captions read aloud, select them first, or right-click one and choose **Read aloud (text to speech)**. Each title gets its own voice clip starting where the title does. If one runs long, the next waits for it instead of overlapping.

The voices are the ones built into Windows, so it's free and works offline. To get more, open Windows **Settings > Time & language > Speech** and add a voice. The files are saved next to your project in a **Recordings** folder.

## Syncing cameras

Select clips of the same scene from different cameras or recorders and use **Sync selected clips by sound**. Sequence lines them up by matching their audio.
