## Is Sequence free?

Yes. It's open source under the [AGPL-3.0](https://github.com/zlpds/Sequence/blob/main/LICENSE), with no accounts, subscriptions or watermarks.

## Does anything get uploaded?

No. Editing, rendering, speech to text and voice isolation all run on your computer. Sequence only goes online to check for updates, to download optional parts the first time you use them, and to send a crash report if you choose to send one.

## What do I need to run it?

Windows 10 or 11 on x64, and any graphics card with Direct3D 11. NVIDIA, Intel and AMD cards also get hardware decoding and encoding. The first time it opens, Sequence can test your computer and pick preview settings to match.

## Where are my projects?

New projects are saved in `Documents\Sequence Projects`. Sequence also autosaves every 30 seconds to a separate copy, so you can get your work back if it closes before you save. **File > Versions and backups** has older copies.

## How do I update?

Sequence checks for updates when it opens. **Help > Check for updates** (**Ctrl+U**) checks now. Updates keep your settings and the extras you chose.

## How do I learn the shortcuts?

Press **F1** for the shortcut sheet. **Ctrl+Shift+P** finds any command by name, and **Edit > Keyboard shortcuts** changes any key or switches to Premiere Pro's or DaVinci Resolve's layout.

## Can I keep Sequence small?

Yes. Untick the extras you don't need when you install, or remove them later in **Plugins > Manage plugins > Built in**. Speech to text is the biggest, at 69 MB.

## How do I get the quickest export?

Leave **Encoder** on Auto and pick the **Fastest** preset when most of the edit is plain cuts, since untouched footage is copied instead of re-encoded. For anything with effects, a graphics card encoder is usually quickest, and Sequence reads 1080p H.264 footage on the processor at the same time so the two don't queue behind each other. The render queue shows the speed as a multiple of real time. More in [[Exporting]].

## Can AI apps edit my projects?

Only if you connect one. Sequence has no AI built in, but the [[AI App Connector]] lets ChatGPT, Claude or Codex work in your open project when you ask them to.

## Something went wrong. What should I send?

Use **Help > Report a crash or problem**. It sends the error, what you did just before, and (if you leave it ticked) your hardware, without your name. For slow exports, a screenshot of the render queue helps too, because it shows the encoder used and how fast it went. More in [[Troubleshooting]].
