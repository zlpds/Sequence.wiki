The graph editor draws your keyframes as curves, so you can see and shape how a move speeds up and slows down. If you haven't added keyframes before, start with [[Keyframing]].

Select a clip and press **Shift+F3** to open it. You can also right-click a keyframe on the timeline, or click **Graph…** on the inspector's **Animate** tab.

![The graph editor with a punch-in](https://raw.githubusercontent.com/zlpds/Sequence/main/docs/images/graph-punch-in.png)

## Reading a curve

Time runs left to right, and the value runs bottom to top. Each diamond is a keyframe.

- **Steep** means the value is changing fast.
- **Flat** means it's holding still.
- **A curve that levels off** means the move slows down gently.
- **A sharp corner** means it stops or changes direction suddenly.

In the picture above, the clip zooms and slides quickly just after 2 seconds, then drifts back by 6.

The list on the left holds every setting you can animate, with the animated ones first. Ctrl-click to show several curves at once. Each curve is scaled to fit, so compare their shapes and timing, not their heights. The numbers on the left belong to the thicker curve and share its color. Click a key to switch curves.

**Speed**, next to **Value**, shows how fast the setting changes instead. A smooth hill is a smooth move, and a jump is a jolt. This view is for looking only, so switch back to **Value** to edit.

## Adding and moving keyframes

| Do this | To |
|---|---|
| Double-click empty space | Add a keyframe |
| **Key at playhead** | Add a keyframe on every curve shown |
| Drag a key | Change its time and value together |
| Shift-drag | Change only the time or only the value |
| Drag empty space | Select several keys |
| Arrow keys | Nudge the selected keys. Shift nudges ten times as far |
| Double-click a key | Move the playhead to it |
| Del | Delete the selected keys |

For exact numbers, select a key and type into **Time** or **Value** at the bottom.

Keys snap to frames, to the playhead, and to keys on the other curves you're showing, so it's easy to make two settings move together. Dragging along the ruler snaps the playhead to keys. Hold **Alt** while dragging to turn snapping off.

## Shaping the curve

Select a key and pick an easing from the bar. It shapes the curve from that key to the next. **More** has Overshoot, Elastic and Bounce. [Keyframing](Keyframing#easing) says what each one is good for.

For full control, choose **Bézier** and drag the round handles:

- **A flat handle** makes the move start or stop gently, and the longer it is, the longer the value lingers. Right-click the key and choose **Flatten handles** to get this in one step.
- **A handle pulled past the next key's value** makes the move go too far and come back.
- **Alt-drag a handle** to bend one side of a key without the other.

### Try it: a snappy punch-in

1. Add two Zoom keyframes about half a second apart, 1.00 and then 1.40.
2. Open the graph editor, select **Scale** and choose **Bézier** for the first key.
3. Drag the first key's handle up, so the curve leaves steeply.
4. Drag the second key's handle out to the left and keep it flat, so the curve levels off.

The zoom now hits hard and settles softly. **Speed** should show a tall spike at the start that tails off.

## Getting around

| Do this | To |
|---|---|
| Wheel | Scroll in time |
| Ctrl+wheel | Zoom in time |
| Shift+wheel | Scroll up and down |
| Alt+wheel | Zoom the values |
| Middle-drag | Pan |
| **F** or **Fit** | Fit everything, or just the selected keys |

Space, Ctrl+Z, **[** and **]** work here as they do in the main window. The full list is on [[Keyboard Shortcuts]].
