Set icon for window from a list of images (count limits how many are used; 0 means all). Images must be in RGBA format, 8 bits per channel; the OS picks among them by size. Standard Windows icon sizes: 256, 128, 96, 64, 48, 32, 24, 16. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|images |  | |
|count | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
img16 = raylib.LoadImage("icon16.png")
img32 = raylib.LoadImage("icon32.png")
raylib.SetWindowIcons [img16, img32]
raylib.UnloadImage img16
raylib.UnloadImage img32
```
