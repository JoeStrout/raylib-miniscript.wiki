Apply a custom square convolution kernel to image (in place).  kernel is either a list of numbers, row by row (e.g. 9 values for a 3x3 kernel), or a list of rows, like [[1,1,1], [1,0,1], [1,1,1]].  kernelSize is optional; if given, it must equal the total number of values

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|kernel |  | |
|kernelSize | null | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("photo.png")
// Apply a simple sharpen kernel (3x3)
kernel = [-1,-1,-1, -1,9,-1, -1,-1,-1]
raylib.ImageKernelConvolution img, kernel, 3
raylib.ExportImage img, "photo_sharp.png"
raylib.UnloadImage img
```
