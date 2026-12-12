Select a clip and the inspector on the right has three tabs: the clip's own settings, **Effects** and **Animate**. Every effect is drawn by the same GPU compositor in the viewer and in the export.

## Effects

Click **Effects**, then add from the list. Effects stack top to bottom, and each one can be switched off or folded away.

- **Color:** lift, gamma and gain, curves, and LUTs
- **Detail:** blur, glow, sharpen and grain
- **Stylize:** vignette, distortion and chromatic aberration
- **Keying:** chroma key

**Stabilize** is under Frame on the clip tab and smooths out a shaky shot.

Plugins can add more effects. See [[Plugins]].

## Masks, blending and mattes

Masks are drawn right in the viewer and can follow a tracked point. Every clip has a blend mode for how it mixes with the tracks below, and the track above a clip can be used as an alpha or luma matte.

**Adjustment layers** apply their effects to everything underneath them.

## Scopes

**Ctrl+Shift+W** opens the scopes: waveform, RGB parade, vectorscope, histogram, and a spectrum for the sound.

## HDR

Projects can be graded and exported in Rec. 2020 with PQ or HLG at 10 bits. Pick the color space under Picture in the export settings.

## Keyframes

Anything with a number can be keyframed. Click the diamond next to a slider to add a key at the playhead, move the playhead, and change the value.

The graph editor (**Shift+F3**) shows the keys as curves. Pick Linear, Smooth, Bezier or Hold, and drag the handles to shape the easing.

![The graph editor](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/graph-editor.png)

## Motion

- **Parenting.** A layer can follow another layer, or a null, so moving the parent moves everything attached to it.
- **Expressions.** Type a small formula instead of a number. `wiggle(2, 0.05)` shakes a value twice a second.
- **Motion paths.** Position keys can follow a curve instead of a straight line.
- **Motion blur** for fast moves.

## Text and titles

**Ctrl+T** adds a text clip. Text has fonts, tracking, leading, gradient fills, a second stroke and shadows, and can reveal itself a character, word or line at a time. Shapes work the same way.

**Templates** are saved titles with editable text. Make one once and reuse it across projects.

## Captions

Caption tracks import and export SRT, VTT and ASS. At export time captions can be burned into the picture, saved next to the video as an `.srt`, or left out.
