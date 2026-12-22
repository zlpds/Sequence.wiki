Select a clip and the inspector on the right has tabs for the clip's own settings, **Effects** and **Animate**. Titles also get a **Style** tab for outline, fill, spacing, shadow, background and karaoke, and audio clips a **Mix** tab for EQ, cleanup, compression, limiting and room. Every effect is drawn by the same GPU compositor in the viewer and in the export.

## The effects library

The **Effects** tab next to **Media** lists every picture effect, transition, text animation and sound effect, grouped and searchable. Drag one onto a clip on the timeline, or select clips and double-click it. Dropping onto a selected clip adds it to the whole selection, and one **Ctrl+Z** takes it off again.

![The effects library](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/effects-library.png)

## Effects on a clip

Select a clip and click **Effects** in the inspector, then **Add effect**. Effects stack top to bottom, and each one can be switched off or folded away. Right-click a slider to reset it.

To reuse a stack of effects, save it as a preset from the same tab, then add the preset to every selected clip.

- **Color:** lift, gamma and gain, curves, and LUTs
- **Detail:** blur, glow, sharpen and grain
- **Stylize:** vignette, distortion and chromatic aberration
- **Keying:** chroma key
- **Repair:** denoise, which smooths grain and sensor noise but keeps edges sharp, and deflicker

**Stabilize** is under Frame on the clip tab and smooths out a shaky shot. **Deflicker**, next to it, measures how the brightness jumps from frame to frame (timelapses and footage under some LED lights do this) and adds a Deflicker effect that evens it out. Its correction is keyframed on every frame, so you can see and tweak it in the graph editor.

Plugins can add more effects. See [[Plugins]].

## Transitions

**Shift+D** puts a dissolve on the selected clips. For the others, drag one from the **Transitions** group in the effects library, or right-click a clip and pick one under **Transition in**. Drag the bright edge of a transition on the timeline to make it longer or shorter.

## Color matching

**Ctrl+Shift+G** grabs a still of the current frame and its grade into the **Gallery** in the Effects tab. From there you can give other clips the same grade, match a clip's colours to the still, or show the still beside the viewer with a wipe to compare.

## Masks, blending and mattes

The **Masks** section adds a **Rectangle**, **Ellipse** or **Object** mask. For an object mask, click the person or thing you want in the viewer. Drag a mask's points in the viewer to shape it, **Track** to make it follow the picture, and **Key shape** to keyframe its shape for rotoscoping. A mask can cut out the clip, or be marked so only certain effects stay inside it. Every clip has a blend mode for how it mixes with the tracks below, and the track above a clip can be used as an alpha or luma matte.

**Adjustment layers** apply their effects to everything underneath them.

## Scopes

**Ctrl+Shift+W** opens the scopes: waveform, RGB parade, vectorscope, histogram, and a spectrum for the sound.

## HDR

Projects can be graded and exported in Rec. 2020 with PQ or HLG at 10 bits. Pick the color space under Picture in the export settings.

## Keyframes

Anything with a number can be keyframed. Click the diamond next to a slider to add a key at the playhead, move the playhead, and change the value.

The graph editor (**Shift+F3**) shows the keys as curves. Pick Linear, Smooth, Bezier or Hold, and drag the handles to shape the easing. [[Keyframing]] and [[Graph Editor]] go through both step by step.

![The graph editor](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/graph-editor.png)

## Motion

- **Parenting.** A layer can follow another layer, or a null, so moving the parent moves everything attached to it.
- **Expressions.** Type a small formula instead of a number. `wiggle(2, 0.05)` shakes a value twice a second.
- **Motion paths.** Position keys can follow a curve instead of a straight line.
- **Motion blur** for fast moves.

## Moving, resizing and rotating in the viewer

Select a clip and drag a corner of its box in the viewer to resize it, or the round handle above it to rotate it (hold **Shift** for 15° steps). With position keyframes, the clip's path shows as a dotted line, and you can drag its keyframes right there.

## Text and titles

Styling, text animations, their timing, and editing a whole track of subtitles at once are on [[Titles and Captions]].

## Captions

Caption tracks import and export SRT, VTT and ASS. At export time captions can be burned into the picture, saved next to the video as an `.srt`, or left out.
