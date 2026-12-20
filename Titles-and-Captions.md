## Adding a title

Press **Ctrl+T**, or use **Timeline > Add text**. The title goes in at the playhead, on the first video track with room for it. Type the words in the **Text** box at the top of the inspector.

**Timeline > Insert a template** adds a saved title, and **Save selection as a template** turns your own titles into templates you can reuse in any project.

## Moving, resizing and rotating

Select the title and work right in the viewer:

- **Move:** drag the text.
- **Resize:** drag a corner of its box. This changes the text size, so the letters stay sharp.
- **Rotate:** drag the round handle above the box. Hold **Shift** to turn in 15° steps.

The same values are in the inspector as **Size**, **Rotate** and **Position** (**Across** and **Down**, with **Top**, **Middle** and **Bottom** buttons for quick placement).

## Styling

![A title's settings in the inspector](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/inspector-text.png)

The look lives on the title's **Style** tab in the inspector, one section for each part. Sections with a switch in their heading can be turned on and off without losing their settings.

| Section | What it does |
|---|---|
| **Text** | Font, bold, italic, size, rotation, alignment and color |
| **Outline** | An outline around the letters, plus a second stroke outside it |
| **Gradient fill** | Fades the letters from one color to another at any angle |
| **Spacing** | Tracking (space between all letters), leading (space between lines) and kerning |
| **Shadow** | Color, opacity, blur, distance and direction |
| **Background box** | A box behind the text, with its own color, opacity and padding |

## Animating titles

Titles can animate in at the start of the clip and out at the end, a character, word or line at a time.

The easiest way is the **Effects** tab next to **Media**: open **Text animations** and drag one onto a title, or select titles and double-click it.

![The effects library](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/effects-library.png)

| Animation | Looks like |
|---|---|
| Typewriter | Types the title out one letter at a time |
| Pop | Each word pops up with a little overshoot |
| Rise | Letters float up into place |
| Fade | Words fade in one after another |
| Drop | Letters fall into place from above |
| Slide | Words slide in from the left |
| Bounce | Letters drop in and bounce |
| Stamp | Words slam down from large to normal size |
| Flicker | Letters flicker on like a faulty sign |
| Wave | Letters bob up and down for as long as the title is on screen |

Every animation except Wave also comes as an **out** version, which plays backwards as the title leaves. A title can have both, like typing in and fading out.

### Changing the timing

Open **Animate text** in the title's inspector:

- **In** and **Out** pick the animations.
- The box beside **In** picks whether it moves each **character**, **word** or **line**.
- **Over** sets how long the animation takes, from 0.1 to 5 seconds. The time is shared between the pieces, so a 1-second typewriter on 20 letters shows a new letter every 0.05 seconds. For Wave it's the length of one bob.

The in animation starts when the clip starts, and the out animation finishes when the clip ends, both over the same **Over** time. To start later, move or trim the clip.

For anything else, every number on a title can be keyframed. See [[Effects and Motion]].

## Editing lots of titles at once

This is the fastest way to restyle subtitles or a run of lower thirds:

1. Select them all. Right-click the track's name and choose **Select every clip on this track**, or select one title and press **Ctrl+Shift+A**. **Ctrl+A** selects every clip in the timeline.
2. Change anything in the inspector. Font, size, color, outline, gradient, spacing, shadow, background box and the animations all change on every selected title. Number fields also take sums such as `+10` or `*2`, which adjust each title from its own value.
3. Drag an effect or text animation from the **Effects** tab onto any of the selected titles, or double-click it, and it goes on all of them.

Other ways to copy a look:

- **Paste attributes:** copy a title you like (**Ctrl+C**), select the others and press **Alt+V**. Pick the groups to paste, such as its text style or effects.
- **Effect presets:** in a clip's **Effects** tab, save its effects as a preset, then add the preset to every selected clip.

## Captions

A caption track is an ordinary video track whose titles also export as caption files. Right-click a track's name and tick **Caption track**.

- **From speech:** the transcript window makes a caption track timed to the words. See [[Speech to Text]].
- **From a file:** **File > Import captions** reads SRT, VTT and ASS.
- **Out to a file:** **File > Export captions** writes SRT, VTT or ASS.

Caption titles style and animate like any other title, so the tips under *Editing lots of titles at once* work on them too.

### Karaoke captions

![A caption with the word being said lit up in yellow](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/karaoke.png)

Karaoke captions light up each word as it's said. Tick **Highlight each word** in the transcript window before you add the captions, or turn on **Karaoke** on any title's **Style** tab. Pick the highlight colour there too.

Captions made from speech know when each word is said, so the highlight follows the voice. Other titles, and captions whose words you've edited, step through their words evenly over the length of the title. To switch it on for a whole caption track at once, select every clip on the track first (see *Editing lots of titles at once*).
