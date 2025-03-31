# Structure
![PixedModel](https://github.com/user-attachments/assets/f47ba95b-0076-4847-9c6f-4e587e4e1b7d)

# Serialization
PixedModel data is compressed using LZMA algorithm. For informations about LZMA: see [https://www.7-zip.org/7z.html](https://www.7-zip.org/7z.html)

## PixedModel

| Range | Name | Type | Size |
|-------|------|------|------|
| 0 - 3 | Current frame Index | **int** | 4 bytes |
| 4 - 7 | Frames count | **int** | 4 bytes |
| 8 - n | Frames data | **frames** | x |

## Frame
| Range | Name | Type | Size |
|-------|------|------|------|
| 0 -> 3 | Current layer Index | **int** | 4 bytes |
| 4 -> 7 | Layers count | **int** | 4 bytes |
| 8 -> n | Layers data | **layers** | x |

## Layer
| Range | Name | Type | Size |
|-------|------|------|------|
| 0 -> 7 | Opacity | **double** | 8 bytes |
| 8 -> 11 | Width | **int** | 4 bytes |
| 12 -> 15 | Height | **int** | 4 bytes |
| 16 -> 19 | Name length | **int** | 4 bytes |
| 20 -> n | Name | **byte[]** | n bytes |
| n + 1 -> n + 5 | Pixels length | **int** | 4 bytes |
| n + 6 -> m | Pixels | **uint** | 4 bytes |