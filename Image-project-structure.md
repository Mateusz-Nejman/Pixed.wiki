## Structure
![Diagram Pixed image project](https://github.com/user-attachments/assets/2e30d02c-acd9-413f-b6f9-1cec782c5ab1)

[PixedModel](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Models/PixedModel.cs) is for storing image frames. [Frames](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Models/Frame.cs) are used for tilesets and for animations(TODO). All frames contains layers, where most operations happens. [Layer](https://github.com/Mateusz-Nejman/Pixed/blob/master/Pixed.Common/Models/Layer.cs) contains image data in single dimensional **unsigned int arrays**, where each value is color for specified coordinates `(y * width + x)`.

Pixels can be set by `Frame::SetPixels` or deeper `Layer::SetPixels`.
Layers can be created using constructor or `Layer::FromColors` method

## Serialization
**PixedModel** data are serialized internally.