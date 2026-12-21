## Windows says it "protected your PC"

The installer isn't code-signed yet, so SmartScreen warns about it. Click **More info**, then **Run anyway**. Every release is built by GitHub Actions straight from the source, and Sequence checks each update's SHA-256 digest before running it.

## Sequence crashed or showed an error

If Sequence hits an error it keeps running when it can, saves a recovery copy of your project and offers to send a crash report. If it closes outright, it offers the report the next time it opens.

The report holds the error, the last few things you did and, if you leave the box ticked, your Windows version, processor, memory and graphics card. Click **See exactly what gets sent** to read it first. It goes to Sequence's GitHub issues without your name and without signing in.

**Help > Report a crash or problem** sends one at any time. The logs are in `%LOCALAPPDATA%\Sequence\Crashes`.

## The viewer is black or video won't show

Open Settings (**Ctrl+,** or the gear at the top left) and turn on **compatibility mode**. It draws on the processor instead of the graphics card. It's slower, but it works on any machine.

If the video engine crashes while starting, Sequence switches to compatibility mode by itself and tells you next time it opens. Once you've updated your graphics driver, turn it off again in Settings.

## Playback stutters

- Run **Help > Set up playback and shortcuts** and tick the playback test. It times your computer and picks preview settings for new projects.
- In Project settings, lower **Preview quality**. Auto already steps down when the computer falls behind.
- Turn on **Use proxies for large videos**. Sequence makes small copies of tall videos in the background for the viewer, and the export still uses the originals.
- Give the frame cache more memory under Settings.

## Sequence closed before I saved

Open the project again. Its card on the projects screen says "Unsaved changes", and opening it asks whether to restore the autosave or go back to the last save. The undo history comes back too.

Older copies are under **File > Versions and backups**. Every save keeps the previous file as a backup, and **Ctrl+Alt+S** saves a numbered version you can go back to.

## Media is missing

If you moved or renamed files, the clips show as missing. Relink them from the media panel or the File menu and point Sequence at the new location.

## Exports are slow

- Check that **Encoder** is on Auto, so your graphics card's encoder is used when it helps.
- Try the **Fastest** preset. On edits that leave most of the footage untouched it copies instead of re-encoding.
- Look at the encoder named in the render queue. If it says no graphics card encoder worked, update your graphics driver. The reason is shown next to it.
- 4K and HEVC sources take longer than 1080p H.264, because they're read on the graphics card while it's also encoding. Proxies don't change this, since exports always use the original files.
- Exports run in the render queue, so you can keep editing while they finish.

## Laptops with two graphics cards

Most gaming laptops have a small graphics chip built into the processor and a faster separate card. Sequence asks Windows for the fast one. To change that, open Settings and set **Graphics card** to **Power saving** (longer battery life, slower playback and exports) or **Let Windows decide** (follows Windows' own Graphics settings page). The line under the box names the card Sequence is using now. The change applies the next time Sequence starts.

## A VST3 plugin doesn't show up

Sequence looks in `C:\Program Files\Common Files\VST3` and `%LOCALAPPDATA%\Programs\Common\VST3`. Make sure the `.vst3` is in one of those, then restart Sequence. Only VST3 is supported, not VST2.

## A Sequence plugin was turned off

A plugin that crashes is turned off so it can't take the editor down. You can turn it back on in **Plugins > Manage plugins**. If it keeps happening, let the plugin's author know.

## My Discord status

Sequence shows what you're doing in Discord, such as "Editing a project". Project names stay out of it unless you tick **Include the project name** under **Settings > Discord**, and the first box there turns the status off.

## Updates

Installed copies check GitHub Releases when they open. You can also check from **Help > Check for updates** (**Ctrl+U**). Click **Update now**, and Sequence downloads the installer, checks it, closes, updates, and opens the new version.

## Where Sequence keeps things

| What | Where |
|---|---|
| The app (installer) | `%LOCALAPPDATA%\Programs\Sequence` |
| New projects | `Documents\Sequence Projects` |
| Settings, autosaves, backups, templates | `%LOCALAPPDATA%\Sequence` |
| Plugins | The `plugins` folder next to `Sequence.exe` |

## Still stuck?

[Open an issue](https://github.com/zlpds/Sequence/issues/new). Include your Sequence version (shown next to the update button at the top left), your Windows version, your graphics card, and what you were doing when it went wrong.
