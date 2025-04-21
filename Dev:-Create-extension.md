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
using Pixed.Core.Selection;
using Pixed.Core.Utils;
using SkiaSharp;

namespace Pixed.SimpleExtension;
public class SimpleTool(ApplicationData applicationData) : BaseTool(applicationData)
{
    public override string ImagePath => "avares://Pixed.SimpleExtension/Resources/tux.png";
    public override ToolTooltipProperties? ToolTipProperties => new ToolTooltipProperties("Simple Tool");

    public override string Name => "Simple Tool";

    public override string Id => "tool_simple";

    public override void ApplyTool(Point point, Frame frame, ref SKBitmap overlay, KeyState keyState, BaseSelection? selection)
    {
        base.ApplyTool(point, frame, ref overlay, keyState, selection);
        PaintUtils.PaintSimiliarConnected(frame.CurrentLayer, point, UniColor.CornflowerBlue, selection);
    }
}
```

### Available methods to override
- `ApplyTool`: Action for mouse click
- `MoveTool`: Action for mouse move
- `ReleaseTool`: Action for mouse release
- `Reset`: Action before changing from this tool to another
- `Initialize`: Action after changing to this tool
- `UpdateHighlightedPixel`: update mouse pixel on overlay
- `GetToolColor`: Used by pen tools to determine what color should use
- `GetToolProperties`: [See below](#defining-properties)

### Available properties to override
- `ToolTipProperties`: [See below](#tooltip)
- `AddToHistory`: Some tools, like colorpicker or selection don't need to be added to history list
- `SingleHighlightedPixel`: Is tool respecting tool size for overlay?

## Tool properties
Tools can use modifiers to do things in different way. For example: Pen tool use ctrl for drawing with vertical reflection, alt for horizontal reflection and shift for both of them. For touch screen purposes, there is also posibility to "emulate" this keyboard modifiers by tool properties.
### Defining properties
```cs
private const string PROP_VERTICAL = "Use vertical mirror";
private const string PROP_HORIZONTAL = "Use horizontal mirror";
private const string PROP_BOTH = "Use both vertical and horizontal mirror";

public override List<ToolProperty> GetToolProperties()
{
    return [
        new ToolProperty(PROP_VERTICAL),
        new ToolProperty(PROP_HORIZONTAL),
        new ToolProperty(PROP_BOTH)
    ];
}
```
All of property have only name to pass in constructor, which is used also as id. 
### Tooltip
```cs
public override ToolTooltipProperties? ToolTipProperties => new ToolTooltipProperties("Pen tool", "Ctrl", PROP_VERTICAL, "Alt", PROP_HORIZONTAL, "Shift", PROP_BOTH);
```
### Using properties

```cs
bool shiftPressed = keyState.IsShift || GetProperty(PROP_BOTH);
bool controlPressed = keyState.IsCtrl || GetProperty(PROP_VERTICAL) || shiftPressed;
bool altPressed = keyState.IsAlt || GetProperty(PROP_HORIZONTAL) || shiftPressed;
```

For checking if property is checked or not, You need to use `GetProperty(string name)`.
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

## Using extension
For using extension, copy dll file and dependencies (excluding Pixed dlls) to [Documents]\Pixed\Extensions
