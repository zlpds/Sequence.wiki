A keyframe says "at this moment, this setting has this value". Set two of them and Sequence fills in everything between. That's how you zoom in on a hit, slide a title in or fade a clip out.

## Your first animation

1. Select a clip and move the playhead to where the move should start.
2. Click the **◇** next to a setting in the inspector, such as **Zoom**. That adds the first keyframe.
3. Move the playhead to where the move should end.
4. Change the setting. The second keyframe is added for you.

Play it back and the clip zooms between the two.

![The ◇ buttons in the inspector](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/keyframe-buttons.png)

| Button | Meaning |
|---|---|
| Gray ◇ | Not animated. Click to add the first keyframe |
| Blue ◇ | Animated, but there's no keyframe at the playhead. Click to add one |
| Blue ◆ | The playhead is on a keyframe. Click to remove it |

While a setting is animated, every change to it adds a keyframe at the playhead, or updates the one already there. To change an existing keyframe, put the playhead on it first.

## What to animate

| To do this | Animate |
|---|---|
| Zoom in or out | **Zoom**, under Frame |
| Move the picture | **Across** and **Down**, under Transform |
| Spin or tilt | **Rotate** |
| Fade in or out | **Opacity** |
| Pan around inside a cropped clip | **Framing keys**, under Frame |
| Move or resize a title | The position and size settings of the title |
| Change the sound | **Volume**, **Pan** and the EQ settings of an audio clip |
| Ramp the speed | **Speed** |

Effect sliders have the ◇ too. Once a setting is animated, you can also change it by dragging, resizing or rotating the clip in the viewer. With position keyframes, the path shows as a dotted line, and you can drag its points.

The timeline and the graph editor use slightly different names: Zoom is **Scale**, Across is **Horizontal position** and Down is **Vertical position**.

## Keyframes on the timeline

Select a clip to see its keyframes as diamonds. If the clip has several animated settings, each gets its own row.

![Keyframe rows on a selected clip](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/keyframe-rows.png)

| Do this | To |
|---|---|
| Click a diamond | Select it |
| Ctrl-click | Add it to the selection, or take it out |
| Drag | Move it in time |
| Double-click a diamond | Move the playhead to it |
| Double-click an empty part of a row | Add a keyframe there |
| Right-click | Choose the easing, delete it, or open the graph editor |
| Del | Delete the selected keyframes |

## Landing on a keyframe

With **Snap** on (**N**), dragging along the ruler snaps the playhead to keyframes, as well as to cuts, markers and beats. Clips and other keyframes snap to them too, so it's easy to line things up. Hold **Alt** to move freely.

**[** and **]** jump to the previous and next keyframe on the selected clip.

Stabilize and Deflicker add a keyframe on every frame. Snapping skips those, so they don't get in the way of your cuts.

## Easing

Easing is how a value travels from one keyframe to the next. Right-click a diamond to choose it. It applies from that keyframe to the one after.

| Easing | What it does | Good for |
|---|---|---|
| Linear | Constant speed | Slow pans, steady spins |
| Smooth | Starts and stops gently | Most moves |
| Ease in | Starts slowly, ends fast | Things leaving the frame |
| Ease out | Starts fast, ends slowly | Punch-ins, things arriving |
| Bézier | You shape it with handles | Anything the others don't cover |
| Hold | Stays put, then jumps | Sudden changes |
| Overshoot | Goes a little too far and settles back | Titles popping in |
| Elastic | Springs back and forth before settling | Playful titles |
| Bounce | Bounces like a dropped ball | Things landing |

To see the easing as a curve and shape it yourself, open the [[Graph Editor]].

## Recipes

**Punch in on a hit.** Put a Zoom keyframe of 1.00 a few frames before the hit, set to **Ease out**. On the hit, set Zoom to about 1.40. To go back, add another 1.40 keyframe where the zoom should end and a 1.00 keyframe shortly after it. If the subject isn't in the middle, animate **Across** and **Down** at the same moments.

**Slow zoom over a whole shot.** Zoom 1.00 on the first frame and 1.10 on the last, with **Linear** easing.

**Pop a title in.** Animate the title's size from small to full over about a third of a second, with **Overshoot** on the first keyframe.

**Follow someone across a cropped shot.** Set the clip to **Fill**, then press **+** next to **Framing keys**. Move along the clip, dragging the picture in the viewer to keep them in shot. Each drag adds a framing key. The blue diamonds along the bottom of the clip are framing keys. Change or remove them from the inspector.

## Reusing an animation

The **Animate** tab lists every keyframe on the clip.

- **Copy** takes the selected keyframes, or all of them. **Paste** puts them on the selected clip.
- **Timing** reverses the selected keyframes, stretches them, or moves them by a frame.
- The save button keeps the animation as a preset. **Presets** adds it to another clip at the playhead.

To remove all the keyframes from one setting, right-click its row in the inspector and choose **Remove its keyframes**.

## If something looks wrong

- **The slider changes the wrong moment.** The playhead isn't quite on the keyframe. Check for a filled ◆, or use **[** and **]** to land on it.
- **I got keyframes I didn't want.** Changing an animated setting always adds one. **Ctrl+Z** takes it back.
- **I can't see the diamonds.** Select the clip. Zoom in on the timeline if they're bunched together.
- **Nothing moves.** You need at least two keyframes with different values.
