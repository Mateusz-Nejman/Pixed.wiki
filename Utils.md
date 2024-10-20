## [LayerUtils](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Utils/LayerUtils.cs)

### Resize

`Layer LayerUtils::Resize(Layer layer, int targetWidth, int targetHeight)`

Resize layer and return resized copy

`layer`: current layer

`targetWidth`: width of new layer

`targetHeight`: height of new layer

### GetRectangleColors

`uint[] LayerUtils::GetRectangleColors(this Layer layer, int x, int y, int width, int height)`

Return color array from part of layer.

`x`: x parameter of rectangle
`y`: y parameter of rectangle
`width`: width parameter of rectangle
`height`: height parameter of rectangle

## [MathUtils](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Utils/MathUtils.cs)

### FloodFill

`List<Point> MathUtils::FloodFill(Point startPosition, Point size, Func<Point, bool> predicate)`

Modified Scanline Flood Fill algorithm. Used for example in paint bucket tool. It work really fast (tested on 2000x2000 image with filling whole image in one color). Return points, where `predicate` parameter function return `true`

`startPosition`: position, where algorithm should start
`size`: size of data array (for example layer width & height)
`predicate`: function which return if point should be added to return list, or not

### GetUniformLinePixels

`List<Point> MathUtils::GetUniformLinePixels(int x0, int y0, int x1, int y1)`

Method for getting straight lines (or lines with 45 degrees).

`x0`: start x position
`y0`: start y position
`x1`: end x position
`y1`: end y position

### Distance
`double MathUtils::Distance(int x0, int y0, int x1, int y1)`

Pythagorean distance

`x0`: start x position
`y0`: start y position
`x1`: end x position
`y1`: end y position

### GetOrderedRectangle

`int[] MathUtils::GetOrderedRectangle(int x0, int y0, int x1, int y1)`

Return ordered rectangle coordinates in order:
1. Most left X
2. Most top Y
3. Most right X
4. Most bottom Y

`x0`: start x position
`y0`: start y position
`x1`: end x position
`y1`: end y position

### GetCircle

`List<Point> MathUtils::GetCircle(int x0, int y0, int x1, int y1)`

Return circle or ellipse fitted in rectange between two points

`x0`: start x position
`y0`: start y position
`x1`: end x position
`y1`: end y position

## [PaintUtils](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Utils/PaintUtils.cs)

### GetToolPoints

`List<Point> PaintUtils::GetToolPoints(int x, int y, int toolSize)`

Get points for specified tool size.

Tool with size 3:
![image](https://github.com/user-attachments/assets/d5a02c72-9181-49b8-80d1-3f21604b9a5b)

`x`: tool x position
`y`: tool y position
`toolSize`: width & height of tool

### GetSimiliarConnectedPixels

`List<Pixel> PaintUtils::GetSimiliarConnectedPixels(Layer layer/Frame frame, int x, int y)`

Return list of `Pixel` for the same color area of specified layer or for current layer from frame.

`frame`: Frame, when you want to get pixels from current layer
`layer`: Specified layer
`x`: start x position
`y`: start y position

## PaintSimiliarConnected
`void PaintUtils::PaintSimiliarConnected(Layer layer, int x, int y, uint replacementColor)`

Paint bucket code.

`layer`: Specified layer
`x`: start x position
`y`: start y position
`replacementColor`: uint value of color (can cast from UniColor)