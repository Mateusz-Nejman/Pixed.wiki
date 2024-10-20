## Prerequisites
- Some time
- Visual Studio with Avalonia extension will be helpful
- Pixed.Common.dll from source or application folder
## File structures
### Extension definition
[SimpleExtensionDefinition.cs](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.SimpleExtension/SimpleExtensionDefinition.cs)

At this moment, menu items can be registered only to pre-defined base menu items. In library with extension, should be class that extends `ExtensionDefinition` class. Without that, library will be not loaded. For your purposes, I created two methods for extending functionalities (later maybe will be more methods): `RegisterMenuItems` and `RegisterTools`. For registering tools, use RegisterTool, which register tool to dependency injection collection and put tool to `Tool Section`.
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

### Simple Tool
[SimpleTool.cs](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.SimpleExtension/SimpleTool.cs)

All tools in Pixed must extend [BaseTool](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Tools/BaseTool.cs) abstract class. `BaseTool` use constructor for load classes from dependency injection system. All informations about projects are stored in [ApplicationData](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Models/ApplicationData.cs) class.
```cs
using Pixed.Common;
using Pixed.Common.Models;
using Pixed.Common.Services.Keyboard;
using Pixed.Common.Tools;
using Pixed.Common.Utils;
using SkiaSharp;

namespace Pixed.SimpleExtension;
public class SimpleTool(ApplicationData applicationData) : BaseTool(applicationData)
{
    public override string ImagePath => "avares://Pixed.SimpleExtension/Resources/tux.png";
    public override ToolTooltipProperties? ToolTipProperties => new ToolTooltipProperties("Simple Tool");

    public override void ApplyTool(int x, int y, Frame frame, ref SKBitmap overlay, KeyState keyState)
    {
        base.ApplyTool(x, y, frame, ref overlay, keyState);
        PaintUtils.PaintSimiliarConnected(frame.CurrentLayer, x, y, UniColor.CornflowerBlue);
    }
}
```

### Where should I put my extension dll?
Extensions for Pixed are loaded from "My Documents/Pixed/Extensions" folder.