## Requirements
- Pixed.Common.dll
- Avalonia installed
## Creating project
You need to create .NET Core library project. You need to add Pixed.Common project or dll (it depends if you create extension in Pixed solution or not).
## Extension definition
[SimpleExtensionDefinition.cs](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.SimpleExtension/SimpleExtensionDefinition.cs)
```cs
using Microsoft.Extensions.DependencyInjection;
using Pixed.Common.Extensions;
using Pixed.Common.Menu;

namespace Pixed.SimpleExtension;
public class SimpleExtensionDefinition : ExtensionDefinition
{
    public override void RegisterMenuItems(IMenuItemRegistry registry)
    {
        registry.Register(BaseMenuItem.Help, "Test", () => throw new Exception("It works"));
    }

    public override void RegisterTools(ref IServiceCollection collection)
    {
        RegisterTool<SimpleTool>(ref collection, "pixed_simple_tool");
    }
}
```

- **ExtensionDefinition**: Pixed extension system will try to find all of classes that extends ExtensionDefinition
- **RegisterMenuItems**: register entries to be visible in menu
- **RegisterTools**: register tools to be available by DI and visible in tool section (left side panel)

## Tool definition
[SimpleTool.cs](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.SimpleExtension/SimpleTool.cs)
```cs
﻿using Pixed.Common.Services.Keyboard;
using Pixed.Common.Tools;
using Pixed.Core;
using Pixed.Core.Models;
using Pixed.Core.Utils;
using SkiaSharp;

namespace Pixed.SimpleExtension;
public class SimpleTool(ApplicationData applicationData) : BaseTool(applicationData)
{
    public override string ImagePath => "avares://Pixed.SimpleExtension/Resources/tux.png";
    public override ToolTooltipProperties? ToolTipProperties => new ToolTooltipProperties("Simple Tool");

    public override string Name => "Simple Tool";

    public override string Id => "tool_simple";

    public override void ApplyTool(Point point, Frame frame, ref SKBitmap overlay, KeyState keyState)
    {
        base.ApplyTool(point, frame, ref overlay, keyState);
        PaintUtils.PaintSimiliarConnected(frame.CurrentLayer, point, UniColor.CornflowerBlue);
    }
}
```

- **BaseTool**: Base class for all of tools in Pixed
- **ImagePath**: Path in resources to tool image (supported SVG and PNG format)
- **ApplyTool**: Method executed when user click on image

## Adding icon to project
In **Pixed.Application** project, resources are added by
```xml
<ItemGroup>
    <AvaloniaResource Include="Resources\**" />
</ItemGroup>
```

added to project file. All of images were added to Resources folder. With this solution, there is no need to add all of resources manually.

## Icon URI
`avares://Pixed.SimpleExtension/Resources/tux.png`

- **avares://**: Avalonia resource prefix
- **Pixed.SimpleExtension**: Extension assembly name
- **Resources**: folder in project
- **tux.png**: icon file (SVG and PNG format supported)
