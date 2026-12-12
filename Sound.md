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

## Volume and fades

Volume can be drawn as an envelope right on the clip. **Ctrl**+click the line to add a point, drag a point to move it, and double-click a point to remove it. Each fade can pick its own curve.

Speed changes keep the pitch of the sound.

## Loudness

Export settings have **Loudness on export**. -14 LUFS suits YouTube and most streaming, -16 suits podcasts and -23 is the broadcast standard. A limiter keeps peaks under -1 dB.

## Voiceover

**Ctrl+Shift+R** records from your microphone onto a new track, starting at the playhead.

## Syncing cameras

Select clips of the same scene from different cameras or recorders and use **Sync selected clips by sound**. Sequence lines them up by matching their audio.
