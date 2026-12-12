## Batch export

Sequence can export without opening a window, which is handy for scripts and scheduled jobs:

```powershell
Sequence.exe --export "D:\Projects" --out "D:\Renders" --preset Fastest
```

Point `--export` at one `.sequence` file or a whole folder of them. Each project is written as `<project name>.<format>` into `--out`, or next to the project if you leave it out.

| Option | Does |
|---|---|
| `--out <folder>` | Where to write the files |
| `--preset <name>` | `High quality`, `Balanced` (default), `Smaller file`, `Fast export` or `Fastest` |
| `--format <ext>` | `mp4`, `mov`, `webm`, `mp3`, `wav`, `flac` or `ogg` |
| `--range` | Only the marked range, when a project has one |
| `--wav` | Also write the mix as a WAV next to a video |

The exit code is 0 when everything exported, 1 when anything failed and 2 for bad arguments.

For an installed copy, `Sequence.exe` is in `%LOCALAPPDATA%\Programs\Sequence`.

## C# scripts

For anything more involved, write a C# script. Scripts use the same project and export code as the editor, with no plugin to build:

```powershell
Sequence.exe --script export-all.csx "D:\Projects"
```

```csharp
foreach (string ProjectPath in ProjectsIn(Args[0]))
{
    await ExportAsync(Open(ProjectPath), Path.ChangeExtension(ProjectPath, ".mp4"));
    Print($"Exported {Path.GetFileName(ProjectPath)}");
}
```

Scripts get `Args`, `Print`, `ProjectsIn(folder)`, `Open(path)`, `SaveAsync(project, path)`, `ExportAsync(project, path, preset)` and `Presets`.

**File > Run a C# script** runs one inside the editor, where `Editor` is the open project. Compile errors are printed with their line numbers.

## The project file

`.sequence` files are JSON. The format is described in [PROJECT_FORMAT.md](https://github.com/zlpds/Sequence/blob/main/docs/PROJECT_FORMAT.md).
