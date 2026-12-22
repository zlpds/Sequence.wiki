![The timeline](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/timeline.png)

## The timeline

Video tracks stack upward, with the top track drawn over the ones below. Audio tracks sit underneath. Each track can be locked, hidden or muted, and tracks can be grouped.

Video with sound lands as a linked pair. Moving or trimming one half moves the other. **Alt**-drag a clip to move one half on its own.

Scrolling over the track names on the left scrolls the tracks up and down. **Ctrl**+wheel zooms.

## Scrubbing

Drag along the ruler above the tracks to scrub. The time shows next to the playhead while you drag, and the playhead always lands on a whole frame.

- **Snapping:** with snapping on, the playhead snaps to cuts, clip edges, keyframes and markers. Hold **Alt** to scrub freely.
- **Sound:** you hear short bursts of sound as you go, like on tape. **Shift+S**, or **Audio > Hear sound while scrubbing**, turns that off.
- **Picture:** the viewer keeps up by showing the nearest frame it already has while it decodes the exact one, then sharpens to the exact frame. Scrubbing forwards through footage is the smoothest. Going backwards through video recorded with long gaps between keyframes, such as some phone and camera footage, can lag behind your hand until you stop. For big files, **Use proxies for large videos** in Project settings helps here too, because proxies have a keyframe every half second.

**Left** and **Right** step a frame at a time, and **J**, **K** and **L** shuttle backwards and forwards.

## Snapping and the magnetic timeline

**N** turns snapping on or off. With it on, clips, trims and the playhead snap to clip edges, keyframes, markers, the marked range, the playhead and the beats of any music you've run **Find the beats** on (see [Beats](Sound#beats)). A blue line shows what you've snapped to.

- **Edges on the same track pull hardest**, from about twice as far away as anything else, so lining clips up end to end is quick.
- **No accidental overwrites.** Drop a clip a frame or two over its neighbour and it lines up against it instead of cutting into it. Drag an edge a little past the next clip and it stops at that clip. Bigger overlaps still overwrite, as you'd expect.

**Alt+M** turns on the magnetic timeline, which closes gaps as you move clips around. Several clips dragged together land as a block, in their original order.

## Selecting

Select clips with a click, **Ctrl**+click, **Shift**+click, or drag across empty space. **Ctrl+A** selects everything, and right-clicking a track's name gives **Select every clip on this track** (or select one clip and press **Ctrl+Shift+A**). **Y**, **Alt+Y** and **Shift+Y** select everything from the playhead on, up to the playhead, or from the playhead on one track.

With several clips selected, the inspector changes all of them at once, and its number fields take sums such as `+10` or `*2`. **Paste attributes** (**Alt+V**) copies chosen settings from a copied clip onto the selection.

## Trimming

| Edit | How |
|---|---|
| Trim | Drag a clip's edge |
| Ripple trim (the rest moves along) | **Shift**-drag an edge |
| Roll a cut | **Ctrl**-drag an edge, or **E** to roll the nearest cut to the playhead |
| Slip (change what's inside a clip) | **Ctrl**-drag the clip, or **Ctrl+Alt+Left/Right** |
| Slide (move a clip between its neighbours) | **Ctrl+Shift**-drag the clip, or **Alt+Shift+Left/Right** |
| Trim the start or end to the playhead | **Q** or **W** |
| Ripple delete | **Shift+Del** |

## Source viewer edits

Select a clip in the media panel and press **Shift+2** to see it in the source viewer. (Double-clicking it instead adds it to the end of the timeline.) Mark an in and out with **I** and **O**, then press **,** to insert it at the playhead or **.** to overwrite. **Shift+3** goes back to the timeline.

The other source edits are **F11** replace, **Shift+F11** fit to fill, **F12** place on top, **Shift+F12** append to the end and **Shift+F10** ripple overwrite. **F** (match frame) opens the frame under the playhead in the source viewer. Right-click a track's name and choose **Send source edits here** to pick the target tracks.

On the timeline, **I** and **O** mark a range. **;** lifts it and leaves a gap, and **'** extracts it and closes the gap.

## Speed

**Ctrl+R** plays a clip backwards and **Shift+F** adds a freeze frame. Speed changes keep the pitch of the sound, and speed ramps can be drawn in the graph editor (**Shift+F3**) under Speed.

## Dynamic trim

**Alt+W** picks the nearest cut. **J** and **L** roll it backwards and forwards while it plays, and **K** sets it. **Alt+Shift+W** does the same as a ripple trim.

## Multicam

Select clips of the same scene from different cameras, line them up with **Audio > Sync selected clips by sound** if they need it, then use **Timeline > Make a multicam clip from the selection**. Press **Shift+4** to see every angle in the viewer, then press **1** to **9**, even while it plays, to cut to an angle. **Alt** and a number switches the current shot without cutting.

## Footage that's already been edited

- **Clip > Cut at scene changes** splits a flattened video back into its shots.
- **Clip > Render in place** renders a heavy clip, with its effects, into a new file so it plays smoothly. **Restore the original** brings the clip back.
- **View > Smart render cache** keeps heavy parts of the timeline rendered in the background.

## Bigger projects

- **Several timelines.** A project can hold more than one timeline. Switch between them with the menu in the timeline toolbar, and add one with the **+** next to it.
- **Compound clips.** **Alt+G** nests the selection into one clip, **Ctrl+Enter** opens it and **Ctrl+Alt+G** breaks it apart.
- **Adjustment layers** apply their effects and motion to everything underneath.
- **Search.** **Ctrl+F** steps through clips, text and markers that match, across every timeline.
- **Sync by sound.** Select a few angles of the same scene and use Sync selected clips by sound to line them up by their audio.
- **Import from another project** brings in its media and timelines.

## Quick trims without a project

Right-click a video in Explorer and pick **Edit in Sequence** (installer only), or press **Ctrl+Shift+O** inside Sequence. Mark an in and out, then save the trim without re-encoding, or start a project from it.

## Markers

**M** adds a marker at the playhead. **Shift+M** jumps to the next one and **Ctrl+Shift+M** to the previous one.
