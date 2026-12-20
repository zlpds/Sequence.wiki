Plugins are .NET 10 class libraries written in C#. Plugins built for .NET 8 still load without a rebuild. They can add:

- **Commands** in the Plugins menu, which can read and edit the timeline
- **Exporters** for new file formats
- **Importers** for extra file types
- **Picture effects** written as HLSL shaders, drawn by the GPU compositor
- **Sound effects** that run inside the mixer

## Built-in extras

**Plugins > Manage plugins** has a **Built in** section for the parts of Sequence you can leave out to keep it light: the [[AI App Connector]], voice isolation and speech to text. Each shows its size and has an **Install** or **Remove** button. They're all installed unless you unticked them in the installer.

## Installing a plugin

1. Open **Plugins > Manage plugins** and click **Open plugins folder**.
2. Copy the plugin's DLL (and any files that came with it) into that folder.
3. Restart Sequence.

Manage plugins lists every plugin with its version, author and state, and turns them on or off. If a plugin crashes, Sequence turns it off and keeps running.

Plugins run inside Sequence with your permissions, just like any program you install. Only install plugins you trust.

The bottom of Manage plugins shows the plugin log, with anything plugins have written there and when each one was loaded, unloaded or turned off.

## Writing a plugin

You don't need the Sequence source, only the .NET 10 SDK. The SDK DLL ships with Sequence.

- **[Writing a plugin](https://github.com/zlpds/Sequence/blob/main/docs/PLUGINS.md)** builds a first plugin step by step.
- **[Plugin API reference](https://github.com/zlpds/Sequence/blob/main/docs/PLUGIN_API.md)** covers everything the SDK offers.
- **[samples/RoughCutPlugin](https://github.com/zlpds/Sequence/tree/main/samples/RoughCutPlugin)** builds a rough cut from your markers.
- **[samples/DuotonePlugin](https://github.com/zlpds/Sequence/tree/main/samples/DuotonePlugin)** is a shader effect.

Sequence is licensed under the [AGPL-3.0](https://github.com/zlpds/Sequence/blob/main/LICENSE). Plugins run in the same process, so a plugin you distribute has to be released under the AGPL-3.0 too.

Here's a complete picture effect, to give a sense of the size:

```csharp
using Sequence.PluginSdk;

public sealed class InvertPlugin : ISequencePlugin
{
    public string Name => "Invert";
    public Version Version => new(1, 0);
    public Version MinimumApiVersion => new(1, 4);

    public void Initialize(IPluginHost Host) => Host.RegisterEffect(new Invert());
}

public sealed class Invert : IShaderEffect
{
    public string Id => "example.invert";
    public string DisplayName => "Invert";
    public EffectTarget Target => EffectTarget.Video;
    public string Category => "Stylize";
    public IReadOnlyList<EffectParameter> Parameters { get; } = [new("Mix", "Mix", 0, 1, 1)];

    public string Shader => """
        float4 Effect(float2 Uv, float4 Color)
        {
            float3 Flipped = Color.a - Color.rgb;
            return float4(lerp(Color.rgb, Flipped, Parameter(0)), Color.a);
        }
        """;
}
```

The `Mix` parameter becomes a slider in the inspector, and like every slider it can be keyframed.
