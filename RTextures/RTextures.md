## RTextures

|Name | Parameters | Purpose |
|-----|------------|---------|
|[LoadImage](raylib.LoadImage) |**fileName** |Load image from file into CPU memory (RAM); returns null on failure |
|[GenImageGradientLinear](raylib.GenImageGradientLinear) |**width**=256, **height**=256, **direction**=0, **start**=BLACK, **end**=WHITE |Generate image: linear gradient. direction is in degrees: 0 is vertical (from top to bottom), 90 is horizontal (from left to right); the gradient rotates counter-clockwise by the specified amount |
|[UnloadImage](raylib.UnloadImage) |**image** |Unload image from CPU memory (RAM) |
|[LoadTexture](raylib.LoadTexture) |**fileName** |Load texture from file into GPU memory (VRAM); returns null on failure |
|[LoadTextureFromImage](raylib.LoadTextureFromImage) |**image** |Load a texture from image data. The image is not affected and remains usable |
|[UnloadTexture](raylib.UnloadTexture) |**texture** |Unload texture from GPU memory (VRAM) |
|[DrawTexture](raylib.DrawTexture) |**texture**, **posX**=0, **posY**=0, **tint**=WHITE |Draw a texture |
|[DrawTextureV](raylib.DrawTextureV) |**texture**, **position**=[0, 0], **tint**=WHITE |Draw a texture with position defined as a Vector2 |
|[DrawTextureEx](raylib.DrawTextureEx) |**texture**, **position**=[0, 0], **rotation**=0, **scale**=1.0, **tint**=WHITE |Draw a texture with rotation (degrees) and scale. NOTE: Rotation is around the top-left corner |
|[DrawTextureRec](raylib.DrawTextureRec) |**texture**, **rec**, **position**=[0, 0], **tint**=WHITE |Draw a part of a texture (defined by a rectangle) |
|[DrawTexturePro](raylib.DrawTexturePro) |**texture**, **source**, **dest**, **origin**=[0, 0], **rotation**=0, **tint**=WHITE |Draw a part of a texture (source rectangle) into a destination rectangle, with origin and rotation (degrees). NOTE: origin is relative to the destination rectangle |
|[GenImageColor](raylib.GenImageColor) |**width**=256, **height**=256, **color**=WHITE |Generate image: plain color |
|[GenImageGradientRadial](raylib.GenImageGradientRadial) |**width**=256, **height**=256, **density**=0.5, **inner**=WHITE, **outer**=BLACK |Generate image: radial gradient |
|[GenImageGradientSquare](raylib.GenImageGradientSquare) |**width**=256, **height**=256, **density**=0.5, **inner**=WHITE, **outer**=BLACK |Generate image: square gradient |
|[GenImageChecked](raylib.GenImageChecked) |**width**=256, **height**=256, **checksX**=8, **checksY**=8, **col1**=WHITE, **col2**=BLACK |Generate image: checkerboard |
|[GenImageWhiteNoise](raylib.GenImageWhiteNoise) |**width**=256, **height**=256, **factor**=0.5 |Generate image: white noise; factor (0-1) is the fraction of white pixels |
|[GenImageCellular](raylib.GenImageCellular) |**width**=256, **height**=256, **tileSize**=32 |Generate image: cellular algorithm. Bigger tileSize means bigger cells |
|[ImageCopy](raylib.ImageCopy) |**image** |Copy an image to a new image |
|[ImageCrop](raylib.ImageCrop) |**image**, **crop** |Crop an image (in place) to the area defined by a rectangle. The rectangle is clamped to the image bounds |
|[ImageResize](raylib.ImageResize) |**image**, **newWidth**, **newHeight** |Resize an image (in place) to a new size, using high-quality bicubic filtering |
|[ImageResizeNN](raylib.ImageResizeNN) |**image**, **newWidth**, **newHeight** |Resize an image (in place) to a new size using nearest-neighbor scaling |
|[ImageFlipVertical](raylib.ImageFlipVertical) |**image** |Flip image vertically |
|[ImageFlipHorizontal](raylib.ImageFlipHorizontal) |**image** |Flip image horizontally |
|[ImageRotateCW](raylib.ImageRotateCW) |**image** |Rotate image clockwise 90 degrees |
|[ImageRotateCCW](raylib.ImageRotateCCW) |**image** |Rotate image counter-clockwise 90 degrees |
|[ImageColorTint](raylib.ImageColorTint) |**image**, **color**=WHITE |Modify image color: tint |
|[ImageColorInvert](raylib.ImageColorInvert) |**image** |Modify image color: invert |
|[ImageColorGrayscale](raylib.ImageColorGrayscale) |**image** |Modify image color: grayscale |
|[ImageColorContrast](raylib.ImageColorContrast) |**image**, **contrast** |Modify image color: contrast (-100 to 100) |
|[ImageColorBrightness](raylib.ImageColorBrightness) |**image**, **brightness** |Modify image color: brightness (-255 to 255) |
|[ImageClearBackground](raylib.ImageClearBackground) |**dst**, **color**=WHITE |Clear image background with given color |
|[ImageDrawPixel](raylib.ImageDrawPixel) |**dst**, **x**=0, **y**=0, **color**=WHITE |Draw pixel within an image. NOTE: Compressed image formats not supported |
|[ImageDrawPixelV](raylib.ImageDrawPixelV) |**dst**, **position**=[0, 0], **color**=WHITE |Draw pixel within an image (Vector version) |
|[ImageDrawLine](raylib.ImageDrawLine) |**dst**, **startPosX**=0, **startPosY**=0, **endPosX**=0, **endPosY**=0, **color**=WHITE |Draw line within an image |
|[ImageDrawLineV](raylib.ImageDrawLineV) |**dst**, **start**=[0, 0], **end**=[0, 0], **color**=WHITE |Draw line within an image (Vector version) |
|[ImageDrawCircle](raylib.ImageDrawCircle) |**dst**, **centerX**=100, **centerY**=100, **radius**=32, **color**=WHITE |Draw circle within an image |
|[ImageDrawCircleV](raylib.ImageDrawCircleV) |**dst**, **center**=[100, 100], **radius**=32, **color**=WHITE |Draw circle within an image (Vector version) |
|[ImageDrawRectangle](raylib.ImageDrawRectangle) |**dst**, **posX**=0, **posY**=0, **width**=256, **height**=256, **color**=WHITE |Draw rectangle within an image |
|[ImageDrawRectangleRec](raylib.ImageDrawRectangleRec) |**dst**, **rec**, **color**=WHITE |Draw rectangle within an image |
|[ImageDrawRectangleLines](raylib.ImageDrawRectangleLines) |**dst**, **posX**=0, **posY**=0, **width**=256, **height**=256, **color**=WHITE |Draw rectangle lines within an image |
|[ImageDrawRectangleLinesEx](raylib.ImageDrawRectangleLinesEx) |**dst**, **rec**, **thick**=1, **color**=WHITE |Draw rectangle lines within an image with line thickness |
|[ImageDrawRectanglePro](raylib.ImageDrawRectanglePro) |**dst**, **rec**, **origin**=[0, 0], **rotation**=0, **color**=WHITE |Draw a color-filled rectangle with origin and rotation (degrees) within an image |
|[ImageDrawRectangleGradientEx](raylib.ImageDrawRectangleGradientEx) |**dst**, **rec**, **col1**, **col2**, **col3**, **col4** |Draw rectangle with gradient colors within an image, counter-clockwise color order |
|[ImageDrawImage](raylib.ImageDrawImage) |**dst**, **src**, **posX**=0, **posY**=0, **tint**=WHITE |Draw an image within an image |
|[ImageDrawImageEx](raylib.ImageDrawImageEx) |**dst**, **src**, **position**=[0, 0], **rotation**=0, **scale**=1.0, **tint**=WHITE |Draw an image with scaling and rotation (degrees) within an image. NOTE: Rotation is around the top-left corner |
|[ImageDrawImageRec](raylib.ImageDrawImageRec) |**dst**, **src**, **srcRec**, **position**=[0, 0], **tint**=WHITE |Draw a part of an image defined by a rectangle within an image |
|[ImageDrawImagePro](raylib.ImageDrawImagePro) |**dst**, **src**, **srcRec**, **dstRec**, **origin**=[0, 0], **rotation**=0, **tint**=WHITE |Draw a part of an image defined by a rectangle into destination rectangle, with scaling, within an image. NOTE: origin and rotation are currently ignored by raylib |
|[ImageDrawText](raylib.ImageDrawText) |**dst**, **text**, **posX**=0, **posY**=0, **fontSize**=20, **color**=BLACK |Draw text (default font) within an image |
|[SetTextureFilter](raylib.SetTextureFilter) |**texture**, **filter** |Set texture scaling filter mode (a TEXTURE_FILTER_* value) |
|[SetTextureWrap](raylib.SetTextureWrap) |**texture**, **wrap** |Set texture wrapping mode (a TEXTURE_WRAP_* value) |
|[GenTextureMipmaps](raylib.GenTextureMipmaps) |**texture** |Generate GPU mipmaps for a texture |
|[LoadRenderTexture](raylib.LoadRenderTexture) |**width**=960, **height**=640 |Load RGBA texture for rendering (framebuffer) |
|[LoadRenderTextureEx](raylib.LoadRenderTextureEx) |**width**=960, **height**=640, **format**=PIXELFORMAT_UNCOMPRESSED_R8G8B8A8 |Load texture for rendering (framebuffer), with specific pixel format (a PIXELFORMAT_* value) |
|[UnloadRenderTexture](raylib.UnloadRenderTexture) |**target** |Unload render texture from GPU memory (VRAM) |
|[BeginTextureMode](raylib.BeginTextureMode) |**target** |Begin drawing to render texture |
|[EndTextureMode](raylib.EndTextureMode) | |End drawing to render texture |
|[ColorAlpha](raylib.ColorAlpha) |**color**, **alpha** |Get color with alpha applied, alpha goes from 0.0 to 1.0 |
|[ColorAlphaBlend](raylib.ColorAlphaBlend) |**dst**, **src**, **tint** |Get src alpha-blended into dst color with tint |
|[ColorBrightness](raylib.ColorBrightness) |**color**, **factor** |Get color with brightness correction, brightness factor goes from -1.0 to 1.0 |
|[ColorContrast](raylib.ColorContrast) |**color**, **contrast** |Get color with contrast correction, contrast goes from -1.0 to 1.0 |
|[ColorFromHSV](raylib.ColorFromHSV) |**hue**, **saturation**, **value** |Get a color from HSV values. Hue is in degrees [0..360]; saturation and value are [0.0..1.0]. NOTE: Color->HSV->Color conversion may not yield exactly the same color due to rounding errors |
|[ColorFromNormalized](raylib.ColorFromNormalized) |**normalized** |Get color from a map of normalized values [0..1]: x=red, y=green, z=blue, w=alpha (w defaults to 1) |
|[ColorIsEqual](raylib.ColorIsEqual) |**col1**, **col2** |Check if two colors are equal |
|[ColorLerp](raylib.ColorLerp) |**color1**, **color2**, **amount** |Get color linearly interpolated between two colors, amount [0.0..1.0] |
|[ColorNormalize](raylib.ColorNormalize) |**color** |Get color normalized as a map of values [0..1]: x=red, y=green, z=blue, w=alpha |
|[ColorTint](raylib.ColorTint) |**color**, **tint** |Get color multiplied with another color |
|[ColorToHSV](raylib.ColorToHSV) |**color** |Get HSV values for a color, as a map: x=hue in degrees [0..360], y=saturation and z=value in [0..1] |
|[ColorToInt](raylib.ColorToInt) |**color** |Get a color as a 32-bit integer (0xRRGGBBAA); may be negative when red >= 128 |
|[Fade](raylib.Fade) |**color**, **alpha** |Get color with alpha applied, alpha goes from 0.0 to 1.0 |
|[GetColor](raylib.GetColor) |**hexValue** |Get a color from a 32-bit integer value (0xRRGGBBAA) |
|[GetPixelColor](raylib.GetPixelColor) |**srcPtr**, **format** |Get the color of the pixel at the start of a RawData, interpreted in the given pixel format (a PIXELFORMAT_* value) |
|[GetPixelDataSize](raylib.GetPixelDataSize) |**width**, **height**, **format** |Get pixel data size in bytes for the given width, height, and pixel format (works for image or texture data) |
|[SetPixelColor](raylib.SetPixelColor) |**dstPtr**, **color**, **format** |Write a color, in the given pixel format (a PIXELFORMAT_* value), to the start of a RawData |
|[GenImagePerlinNoise](raylib.GenImagePerlinNoise) |**width**, **height**, **offsetX**, **offsetY**, **scale** |Generate image: perlin noise |
|[GenImageText](raylib.GenImageText) |**text**, **fontSize**, **color** |Generate image: text drawn in the default font (same as ImageText) |
|[IsImageValid](raylib.IsImageValid) |**image** |Check if an image is valid (has data and a valid size and format) |
|[IsRenderTextureValid](raylib.IsRenderTextureValid) |**target** |Check if render texture is valid (loaded in GPU) |
|[IsTextureValid](raylib.IsTextureValid) |**texture** |Check if texture is valid (loaded in GPU) |
|[LoadImageAnim](raylib.LoadImageAnim) |**fileName**, **frames** |Load animated image data (e.g. GIF). Returns a map with 'image' and 'frames' (the frame count). The image's pixel data holds all frames back to back, in RGBA format; frame delays are discarded. The frames argument is ignored |
|[LoadImageAnimFromMemory](raylib.LoadImageAnimFromMemory) |**fileType**, **fileData**, **frames** |Load animated image data from a RawData; fileType is the extension, e.g. ".gif". Returns a map with 'image' and 'frames' (the frame count). The image's pixel data holds all frames back to back, in RGBA format; frame delays are discarded. The frames argument is ignored |
|[LoadImageColors](raylib.LoadImageColors) |**image** |Get the pixel colors of an image as a list of colors, row by row from the top-left |
|[LoadImageFromMemory](raylib.LoadImageFromMemory) |**fileType**, **fileData** |Load image from file data in a RawData; fileType is the extension, e.g. ".png" (must be lower-case). Returns null on failure |
|[LoadImageFromScreen](raylib.LoadImageFromScreen) | |Load image from screen buffer (screenshot) |
|[LoadImageFromTexture](raylib.LoadImageFromTexture) |**texture** |Load image from GPU texture data. NOTE: Compressed texture formats not supported |
|[ExportImage](raylib.ExportImage) |**image**, **fileName** |Export image data to file; the file format depends on the fileName extension. Returns true on success |
|[ExportImageToMemory](raylib.ExportImageToMemory) |**image**, **fileType** |Export an image to a RawData in the file format named by fileType (e.g. ".png"), or null on failure |
|[ExportImageAsCode](raylib.ExportImageAsCode) |**image**, **fileName** |Export image as a C code file (.h) defining an array of bytes. Returns true on success |
|[LoadImagePalette](raylib.LoadImagePalette) |**image**, **colorCount** |Get the distinct colors used in an image, as a list of up to colorCount colors |
|[LoadImageRaw](raylib.LoadImageRaw) |**fileName**, **width**, **height**, **format**, **headerSize** |Load an image from a raw pixel data file, with the given size, pixel format (a PIXELFORMAT_* value), and number of header bytes to skip. Returns null on failure |
|[UnloadImageColors](raylib.UnloadImageColors) |**colors** |Does nothing; provided for compatibility (LoadImageColors returns an ordinary list) |
|[UnloadImagePalette](raylib.UnloadImagePalette) |**palette** |Does nothing; provided for compatibility (LoadImagePalette returns an ordinary list) |
|[GetImageAlphaBorder](raylib.GetImageAlphaBorder) |**image**, **threshold** |Get the rectangle bounding the image's non-transparent pixels; threshold is an alpha level from 0.0 to 1.0 |
|[GetImageColor](raylib.GetImageColor) |**image**, **x**, **y** |Get image pixel color at (x, y) position |
|[ImageAlphaClear](raylib.ImageAlphaClear) |**image**, **color**, **threshold** |Replace pixels with alpha at or below threshold (0.0 to 1.0) with the given color |
|[ImageAlphaCrop](raylib.ImageAlphaCrop) |**image**, **threshold** |Crop image (in place) to its non-transparent area; threshold is an alpha level from 0.0 to 1.0 |
|[ImageAlphaMask](raylib.ImageAlphaMask) |**image**, **alphaMask** |Apply alpha mask to image (in place); the image becomes GRAY_ALPHA or RGBA format. alphaMask should be the same size as image |
|[ImageAlphaPremultiply](raylib.ImageAlphaPremultiply) |**image** |Premultiply alpha channel |
|[ImageColorReplace](raylib.ImageColorReplace) |**image**, **color**, **replace** |Modify image color: replace color |
|[ImageBlurGaussian](raylib.ImageBlurGaussian) |**image**, **blurSize** |Apply Gaussian blur (box blur approximation) to image |
|[ImageDither](raylib.ImageDither) |**image**, **rBpp**, **gBpp**, **bBpp**, **aBpp** |Dither image data to 16bpp or lower (Floyd-Steinberg dithering), given bits per channel for r, g, b, a |
|[ImageFormat](raylib.ImageFormat) |**image**, **newFormat** |Convert image data (in place) to desired pixel format (a PIXELFORMAT_* value) |
|[ImageFromChannel](raylib.ImageFromChannel) |**image**, **channel** |Create a grayscale image from a selected channel (0-3 for R, G, B, A) of another image |
|[ImageFromImage](raylib.ImageFromImage) |**image**, **rec** |Create an image from a rectangular piece of another image |
|[ImageKernelConvolution](raylib.ImageKernelConvolution) |**image**, **kernel**, **kernelSize**=null |Apply a custom square convolution kernel to image (in place).  kernel is either a list of numbers, row by row (e.g. 9 values for a 3x3 kernel), or a list of rows, like [[1,1,1], [1,0,1], [1,1,1]].  kernelSize is optional; if given, it must equal the total number of values |
|[ImageMipmaps](raylib.ImageMipmaps) |**image** |Generate all mipmap levels for an image (in place); the image's pixel data grows to include them. Works with power-of-two and other sizes |
|[ImageResizeCanvas](raylib.ImageResizeCanvas) |**image**, **newWidth**, **newHeight**, **offsetX**, **offsetY**, **fill** |Resize canvas (in place) and fill new area with color. NOTE: offset is relative to the top-left corner of the original image |
|[ImageRotate](raylib.ImageRotate) |**image**, **degrees** |Rotate image (in place) by the given degrees |
|[ImageToPOT](raylib.ImageToPOT) |**image**, **fill** |Convert image (in place) to power-of-two size, padding with fill color. Can be useful on OpenGL ES 2.0 (web) |
|[ImageDrawCircleLines](raylib.ImageDrawCircleLines) |**dst**, **centerX**, **centerY**, **radius**, **color** |Draw circle outline within an image |
|[ImageDrawCircleLinesV](raylib.ImageDrawCircleLinesV) |**dst**, **center**, **radius**, **color** |Draw circle outline within an image (Vector version) |
|[ImageDrawCircleGradient](raylib.ImageDrawCircleGradient) |**dst**, **center**, **radius**, **inner**=WHITE, **outer**=BLACK |Draw a gradient-filled circle within an image |
|[ImageDrawLineEx](raylib.ImageDrawLineEx) |**dst**, **start**, **end**, **thick**, **color** |Draw a line with given thickness within an image |
|[ImageDrawLineStrip](raylib.ImageDrawLineStrip) |**dst**, **points**, **color**=WHITE |Draw a sequence of connected lines within an image, given a list of at least 2 points |
|[ImageDrawRectangleV](raylib.ImageDrawRectangleV) |**dst**, **position**, **size**, **color** |Draw rectangle within an image, given its top-left position and its size (x = width, y = height) as Vector2s |
|[ImageDrawTextEx](raylib.ImageDrawTextEx) |**dst**, **font**, **text**, **position**, **fontSize**, **spacing**, **tint** |Draw text (custom font) within an image |
|[ImageDrawTriangle](raylib.ImageDrawTriangle) |**dst**, **v1**, **v2**, **v3**, **color** |Draw triangle within an image |
|[ImageDrawTriangleGradient](raylib.ImageDrawTriangleGradient) |**dst**, **v1**, **v2**, **v3**, **c1**, **c2**, **c3** |Draw triangle with interpolated colors within an image |
|[ImageDrawTriangleFan](raylib.ImageDrawTriangleFan) |**dst**, **points**, **color** |Draw a triangle fan defined by a list of at least 3 points within an image (first point is the center) |
|[ImageDrawTriangleLines](raylib.ImageDrawTriangleLines) |**dst**, **v1**, **v2**, **v3**, **color** |Draw triangle outline within an image |
|[ImageDrawTriangleStrip](raylib.ImageDrawTriangleStrip) |**dst**, **points**, **color** |Draw a triangle strip defined by a list of at least 3 points within an image |
|[ImageText](raylib.ImageText) |**text**, **fontSize**, **color** |Create an image from text (default font) |
|[ImageTextEx](raylib.ImageTextEx) |**font**, **text**, **fontSize**, **spacing**, **tint** |Create an image from text (custom font) |
|[DrawTextureNPatch](raylib.DrawTextureNPatch) |**texture**, **nPatchInfo**, **dest**, **origin**=[0, 0], **rotation**=0, **tint**=WHITE |Draw a texture (or part of it) that stretches or shrinks nicely using n-patch info: a map with source (rectangle), left, top, right, bottom, and layout |
|[UpdateTexture](raylib.UpdateTexture) |**texture**, **pixels** |Update GPU texture with new pixel data from a RawData. NOTE: pixels must match the texture's format and contain at least as many pixels as the texture |
|[UpdateTextureRec](raylib.UpdateTextureRec) |**texture**, **rec**, **pixels** |Update GPU texture rectangle with new pixel data from a RawData. NOTE: pixels must match the texture's format and contain as many pixels as rec; rec must fit completely within the texture |
|[LoadTextureCubemap](raylib.LoadTextureCubemap) |**image**, **layout** |Load cubemap from image; layout is a CUBEMAP_LAYOUT_* value |

