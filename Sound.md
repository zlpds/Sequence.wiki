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

## Syncing cameras

Select clips of the same scene from different cameras or recorders and use **Sync selected clips by sound**. Sequence lines them up by matching their audio.
