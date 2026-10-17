## RTextures

|Name | Parameters | Purpose |
|-----|------------|---------|
|[LoadImage](raylib.LoadImage) |**fileName** |Load image from file into CPU memory (RAM) |
|[GenImageGradientLinear](raylib.GenImageGradientLinear) |**width**=256, **height**=256, **direction**=0, **start**=BLACK, **end**=WHITE |Generate image: linear gradient The direction value specifies the direction of the gradient (in degrees) with 0 being vertical (from top to bottom), 90 being horizontal (from left to right) The gradient effectively rotates counter-clockwise by the specified amount |
|[UnloadImage](raylib.UnloadImage) |**image** |Unload image from CPU memory (RAM) |
|[LoadTexture](raylib.LoadTexture) |**fileName** |Load texture from file into GPU memory (VRAM) |
|[LoadTextureFromImage](raylib.LoadTextureFromImage) |**image** |Load a texture from image data NOTE: image is not unloaded, it must be done manually |
|[UnloadTexture](raylib.UnloadTexture) |**texture** |Unload texture from GPU memory (VRAM) |
|[DrawTexture](raylib.DrawTexture) |**texture**, **posX**=0, **posY**=0, **tint**=WHITE |Draw a texture |
|[DrawTextureV](raylib.DrawTextureV) |**texture**, **position**=[0, 0], **tint**=WHITE |Draw a texture with position defined as Vector2 |
|[DrawTextureEx](raylib.DrawTextureEx) |**texture**, **position**=[0, 0], **rotation**=0, **scale**=1.0, **tint**=WHITE |Draw a texture with rotation and scale NOTE: Rotation applied from top-left corner origin |
|[DrawTextureRec](raylib.DrawTextureRec) |**texture**, **rec**, **position**=[0, 0], **tint**=WHITE |Draw a part of a texture (defined by a rectangle) |
|[DrawTexturePro](raylib.DrawTexturePro) |**texture**, **source**, **dest**, **origin**=[0, 0], **rotation**=0, **tint**=WHITE |Draw a part of a texture (defined by a rectangle) with 'pro' parameters NOTE: origin is relative to destination rectangle size |
|[GenImageColor](raylib.GenImageColor) |**width**=256, **height**=256, **color**=WHITE |Generate image: plain color |
|[GenImageGradientRadial](raylib.GenImageGradientRadial) |**width**=256, **height**=256, **density**=0.5, **inner**=WHITE, **outer**=BLACK |Generate image: radial gradient |
|[GenImageGradientSquare](raylib.GenImageGradientSquare) |**width**=256, **height**=256, **density**=0.5, **inner**=WHITE, **outer**=BLACK |Generate image: square gradient |
|[GenImageChecked](raylib.GenImageChecked) |**width**=256, **height**=256, **checksX**=8, **checksY**=8, **col1**=WHITE, **col2**=BLACK |Generate image: checked |
|[GenImageWhiteNoise](raylib.GenImageWhiteNoise) |**width**=256, **height**=256, **factor**=0.5 |Generate image: white noise NOTE: It requires GetRandomValue(), defined in [rcore] |
|[GenImageCellular](raylib.GenImageCellular) |**width**=256, **height**=256, **tileSize**=32 |Generate image: cellular algorithm. Bigger tileSize means bigger cells |
|[ImageCopy](raylib.ImageCopy) |**image** |Copy an image to a new image |
|[ImageCrop](raylib.ImageCrop) |**image**, **crop** |Crop an image to area defined by a rectangle NOTE: Security checks are performed in case rectangle goes out of bounds |
|[ImageResize](raylib.ImageResize) |**image**, **newWidth**, **newHeight** |Resize and image to new size NOTE: Uses stb default scaling filters (both bicubic): STBIR_DEFAULT_FILTER_UPSAMPLE    STBIR_FILTER_CATMULLROM STBIR_DEFAULT_FILTER_DOWNSAMPLE  STBIR_FILTER_MITCHELL   (high-quality Catmull-Rom) |
|[ImageResizeNN](raylib.ImageResizeNN) |**image**, **newWidth**, **newHeight** |Resize and image to new size using Nearest-Neighbor scaling algorithm |
|[ImageFlipVertical](raylib.ImageFlipVertical) |**image** |Flip image vertically |
|[ImageFlipHorizontal](raylib.ImageFlipHorizontal) |**image** |Flip image horizontally |
|[ImageRotateCW](raylib.ImageRotateCW) |**image** |Rotate image clockwise 90deg |
|[ImageRotateCCW](raylib.ImageRotateCCW) |**image** |Rotate image counter-clockwise 90deg |
|[ImageColorTint](raylib.ImageColorTint) |**image**, **color**=WHITE |Modify image color: tint |
|[ImageColorInvert](raylib.ImageColorInvert) |**image** |Modify image color: invert |
|[ImageColorGrayscale](raylib.ImageColorGrayscale) |**image** |Modify image color: grayscale |
|[ImageColorContrast](raylib.ImageColorContrast) |**image**, **contrast** |Modify image color: contrast NOTE: Contrast values between -100 and 100 |
|[ImageColorBrightness](raylib.ImageColorBrightness) |**image**, **brightness** |Modify image color: brightness NOTE: Brightness values between -255 and 255 |
|[ImageClearBackground](raylib.ImageClearBackground) |**dst**, **color**=WHITE |Clear image background with given color |
|[ImageDrawPixel](raylib.ImageDrawPixel) |**dst**, **x**=0, **y**=0, **color**=WHITE |Draw pixel within an image NOTE: Compressed image formats not supported |
|[ImageDrawPixelV](raylib.ImageDrawPixelV) |**dst**, **position**=[0, 0], **color**=WHITE |Draw pixel within an image (Vector version) |
|[ImageDrawLine](raylib.ImageDrawLine) |**dst**, **startPosX**=0, **startPosY**=0, **endPosX**=0, **endPosY**=0, **color**=WHITE |Draw line within an image |
|[ImageDrawLineV](raylib.ImageDrawLineV) |**dst**, **start**=[0, 0], **end**=[0, 0], **color**=WHITE |Draw line within an image (Vector version) |
|[ImageDrawCircle](raylib.ImageDrawCircle) |**dst**, **centerX**=100, **centerY**=100, **radius**=32, **color**=WHITE |Draw circle within an image |
|[ImageDrawCircleV](raylib.ImageDrawCircleV) |**dst**, **center**=[100, 100], **radius**=32, **color**=WHITE |Draw circle within an image (Vector version) |
|[ImageDrawRectangle](raylib.ImageDrawRectangle) |**dst**, **posX**=0, **posY**=0, **width**=256, **height**=256, **color**=WHITE |Draw rectangle within an image |
|[ImageDrawRectangleRec](raylib.ImageDrawRectangleRec) |**dst**, **rec**, **color**=WHITE |Draw rectangle within an image |
|[ImageDrawRectangleLines](raylib.ImageDrawRectangleLines) |**dst**, **posX**=0, **posY**=0, **width**=256, **height**=256, **color**=WHITE |Draw rectangle lines within an image |
|[ImageDrawRectangleLinesEx](raylib.ImageDrawRectangleLinesEx) |**dst**, **rec**, **thick**=1, **color**=WHITE |Draw rectangle lines within an image with line thickness |
|[ImageDrawRectanglePro](raylib.ImageDrawRectanglePro) |**dst**, **rec**, **origin**=[0, 0], **rotation**=0, **color**=WHITE |Draw a color-filled rectangle with pro parameters within and image |
|[ImageDrawRectangleGradientEx](raylib.ImageDrawRectangleGradientEx) |**dst**, **rec**, **col1**, **col2**, **col3**, **col4** |Draw rectangle with gradient colors within an image, counter-clockwise color order |
|[ImageDrawImage](raylib.ImageDrawImage) |**dst**, **src**, **posX**=0, **posY**=0, **tint**=WHITE |Draw an image within an image |
|[ImageDrawImageEx](raylib.ImageDrawImageEx) |**dst**, **src**, **position**=[0, 0], **rotation**=0, **scale**=1.0, **tint**=WHITE |Draw an image with scaling and rotation within an image NOTE: Rotation applied from top-left corner origin |
|[ImageDrawImageRec](raylib.ImageDrawImageRec) |**dst**, **src**, **srcRec**, **position**=[0, 0], **tint**=WHITE |Draw a part of an image defined by a rectangle within an image |
|[ImageDrawImagePro](raylib.ImageDrawImagePro) |**dst**, **src**, **srcRec**, **dstRec**, **origin**=[0, 0], **rotation**=0, **tint**=WHITE |Draw a part of an image defined by a rectangle into destination rectangle, with scaling, within an image NOTE: origin and rotation are currently ignored by raylib |
|[ImageDrawText](raylib.ImageDrawText) |**dst**, **text**, **posX**=0, **posY**=0, **fontSize**=20, **color**=BLACK |Draw text (default font) within an image (destination) |
|[SetTextureFilter](raylib.SetTextureFilter) |**texture**, **filter** |Set texture scaling filter mode |
|[SetTextureWrap](raylib.SetTextureWrap) |**texture**, **wrap** |Set texture wrapping mode |
|[GenTextureMipmaps](raylib.GenTextureMipmaps) |**texture** |Generate GPU mipmaps for a texture |
|[LoadRenderTexture](raylib.LoadRenderTexture) |**width**=960, **height**=640 |Load RGBA texture for rendering (framebuffer) |
|[LoadRenderTextureEx](raylib.LoadRenderTextureEx) |**width**=960, **height**=640, **format**=PIXELFORMAT_UNCOMPRESSED_R8G8B8A8 |Load texture for rendering (framebuffer), with specific pixel format |
|[UnloadRenderTexture](raylib.UnloadRenderTexture) |**target** |Unload render texture from GPU memory (VRAM) |
|[BeginTextureMode](raylib.BeginTextureMode) |**target** |Initializes render texture for drawing |
|[EndTextureMode](raylib.EndTextureMode) | |End drawing to render texture |
|[ColorAlpha](raylib.ColorAlpha) |**color**, **alpha** |Get color with alpha applied, alpha goes from 0.0f to 1.0f |
|[ColorAlphaBlend](raylib.ColorAlphaBlend) |**dst**, **src**, **tint** |Get src alpha-blended into dst color with tint |
|[ColorBrightness](raylib.ColorBrightness) |**color**, **factor** |Get color with brightness correction, brightness factor goes from -1.0f to 1.0f |
|[ColorContrast](raylib.ColorContrast) |**color**, **contrast** |Get color with contrast correction NOTE: Contrast values between -1.0f and 1.0f |
|[ColorFromHSV](raylib.ColorFromHSV) |**hue**, **saturation**, **value** |Get a Color from HSV values Implementation reference: https://en.wikipedia.org/wiki/HSL_and_HSV#Alternative_HSV_conversion NOTE: Color->HSV->Color conversion will not yield exactly the same color due to rounding errors Hue is provided in degrees: [0..360] Saturation/Value are provided normalized: [0.0f..1.0f] |
|[ColorFromNormalized](raylib.ColorFromNormalized) |**normalized** |Get color from normalized values [0..1] |
|[ColorIsEqual](raylib.ColorIsEqual) |**col1**, **col2** |Check if two colors are equal |
|[ColorLerp](raylib.ColorLerp) |**color1**, **color2**, **amount** |Get color lerp interpolation between two colors, factor [0.0f..1.0f] |
|[ColorNormalize](raylib.ColorNormalize) |**color** |Get color normalized as float [0..1] |
|[ColorTint](raylib.ColorTint) |**color**, **tint** |Get color multiplied with another color |
|[ColorToHSV](raylib.ColorToHSV) |**color** |Get HSV values for a Color NOTE: Hue is returned as degrees [0..360] |
|[ColorToInt](raylib.ColorToInt) |**color** |Get hexadecimal value for a Color |
|[Fade](raylib.Fade) |**color**, **alpha** |Get color with alpha applied, alpha goes from 0.0f to 1.0f |
|[GetColor](raylib.GetColor) |**hexValue** |Get a Color struct from hexadecimal value |
|[GetPixelColor](raylib.GetPixelColor) |**srcPtr**, **format** |Get color from a pixel from certain format |
|[GetPixelDataSize](raylib.GetPixelDataSize) |**width**, **height**, **format** |Get pixel data size in bytes for certain format NOTE: Size can be requested for Image or Texture data |
|[SetPixelColor](raylib.SetPixelColor) |**dstPtr**, **color**, **format** |Set pixel color formatted into destination pointer |
|[GenImagePerlinNoise](raylib.GenImagePerlinNoise) |**width**, **height**, **offsetX**, **offsetY**, **scale** |Generate image: perlin noise |
|[GenImageText](raylib.GenImageText) |**text**, **fontSize**, **color** |Generate image: grayscale image from text data |
|[IsImageValid](raylib.IsImageValid) |**image** |Check if an image is ready |
|[IsRenderTextureValid](raylib.IsRenderTextureValid) |**target** |Check if render texture is valid (loaded in GPU) |
|[IsTextureValid](raylib.IsTextureValid) |**texture** |Check if texture is valid (loaded in GPU) |
|[LoadImageAnim](raylib.LoadImageAnim) |**fileName**, **frames** |Load animated image data  - Image.data buffer includes all frames: [image#0][image#1][image#2][...]  - Number of frames is returned through 'frames' parameter  - All frames are returned in RGBA format  - Frames delay data is discarded |
|[LoadImageAnimFromMemory](raylib.LoadImageAnimFromMemory) |**fileType**, **fileData**, **frames** |Load animated image data from memory  - Image.data buffer includes all frames: [image#0][image#1][image#2][...]  - Number of frames is returned through 'frames' parameter  - All frames are returned in RGBA format  - Frames delay data is discarded |
|[LoadImageColors](raylib.LoadImageColors) |**image** |Load color data from image as a Color array (RGBA - 32bit) NOTE: Memory allocated should be freed using UnloadImageColors(); |
|[LoadImageFromMemory](raylib.LoadImageFromMemory) |**fileType**, **fileData** |Load image from memory buffer, fileType refers to extension: i.e. ".png" WARNING: File extension must be provided in lower-case |
|[LoadImageFromScreen](raylib.LoadImageFromScreen) | |Load image from screen buffer (screenshot) |
|[LoadImageFromTexture](raylib.LoadImageFromTexture) |**texture** |Load image from GPU texture data NOTE: Compressed texture formats not supported |
|[ExportImage](raylib.ExportImage) |**image**, **fileName** |Export image data to file NOTE: File format depends on fileName extension |
|[ExportImageToMemory](raylib.ExportImageToMemory) |**image**, **fileType** | |
|[ExportImageAsCode](raylib.ExportImageAsCode) |**image**, **fileName** |Export image as code file (.h) defining an array of bytes |
|[LoadImagePalette](raylib.LoadImagePalette) |**image**, **colorCount** |Load colors palette from image as a Color array (RGBA - 32bit) NOTE: Memory allocated should be freed using UnloadImagePalette() |
|[LoadImageRaw](raylib.LoadImageRaw) |**fileName**, **width**, **height**, **format**, **headerSize** |Load an image from RAW file data |
|[UnloadImageColors](raylib.UnloadImageColors) |**colors** |Unload color data loaded with LoadImageColors() |
|[UnloadImagePalette](raylib.UnloadImagePalette) |**palette** |Unload colors palette loaded with LoadImagePalette() |
|[GetImageAlphaBorder](raylib.GetImageAlphaBorder) |**image**, **threshold** |Get image alpha border rectangle NOTE: Threshold is defined as a percentage: 0.0f -> 1.0f |
|[GetImageColor](raylib.GetImageColor) |**image**, **x**, **y** |Get image pixel color at (x, y) position |
|[ImageAlphaClear](raylib.ImageAlphaClear) |**image**, **color**, **threshold** |Clear alpha channel to desired color NOTE: Threshold defines the alpha limit, 0.0f to 1.0f |
|[ImageAlphaCrop](raylib.ImageAlphaCrop) |**image**, **threshold** |Crop image depending on alpha value NOTE: Threshold is defined as a percentage: 0.0f -> 1.0f |
|[ImageAlphaMask](raylib.ImageAlphaMask) |**image**, **alphaMask** |Apply alpha mask to image NOTE 1: Returned image is GRAY_ALPHA (16bit) or RGBA (32bit) NOTE 2: alphaMask should be same size as image |
|[ImageAlphaPremultiply](raylib.ImageAlphaPremultiply) |**image** |Premultiply alpha channel |
|[ImageColorReplace](raylib.ImageColorReplace) |**image**, **color**, **replace** |Modify image color: replace color |
|[ImageBlurGaussian](raylib.ImageBlurGaussian) |**image**, **blurSize** |Apply box blur to image |
|[ImageDither](raylib.ImageDither) |**image**, **rBpp**, **gBpp**, **bBpp**, **aBpp** |Dither image data to 16bpp or lower (Floyd-Steinberg dithering) NOTE: In case selected bpp do not represent a known 16bit format, dithered data is stored in the LSB part of the unsigned short |
|[ImageFormat](raylib.ImageFormat) |**image**, **newFormat** |Convert image data to desired format |
|[ImageFromChannel](raylib.ImageFromChannel) |**image**, **channel** |Create an image from a selected channel of another image |
|[ImageFromImage](raylib.ImageFromImage) |**image**, **rec** |Create an image from another image piece |
|[ImageKernelConvolution](raylib.ImageKernelConvolution) |**image**, **kernel**, **kernelSize** |Apply custom square convolution kernel to image NOTE: The convolution kernel matrix is expected to be square |
|[ImageMipmaps](raylib.ImageMipmaps) |**image** |Generate all mipmap levels for a provided image NOTE 1: Supports POT and NPOT images NOTE 2: image.data is scaled to include mipmap levels NOTE 3: Mipmaps format is the same as base image |
|[ImageResizeCanvas](raylib.ImageResizeCanvas) |**image**, **offsetX**, **offsetY**, **newWidth**, **newHeight**, **fill** |Resize canvas and fill with color NOTE: Resize offset is relative to the top-left corner of the original image |
|[ImageRotate](raylib.ImageRotate) |**image**, **degrees** |Rotate image in degrees |
|[ImageToPOT](raylib.ImageToPOT) |**image** |Convert image to POT (power-of-two) NOTE: It could be useful on OpenGL ES 2.0 (RPI, HTML5) |
|[ImageDrawCircleLines](raylib.ImageDrawCircleLines) |**dst**, **centerX**, **centerY**, **radius**, **color** |Draw circle outline within an image |
|[ImageDrawCircleLinesV](raylib.ImageDrawCircleLinesV) |**dst**, **center**, **radius**, **color** |Draw circle outline within an image (Vector version) |
|[ImageDrawCircleGradient](raylib.ImageDrawCircleGradient) |**dst**, **center**, **radius**, **inner**=WHITE, **outer**=BLACK |Draw a gradient-filled circle within an image |
|[ImageDrawLineEx](raylib.ImageDrawLineEx) |**dst**, **start**, **end**, **thick**, **color** |Draw a line defining thickness within an image |
|[ImageDrawLineStrip](raylib.ImageDrawLineStrip) |**dst**, **points**, **color**=WHITE |Draw a lines sequence within an image |
|[ImageDrawRectangleV](raylib.ImageDrawRectangleV) |**dst**, **rec**, **color** |Draw rectangle within an image (Vector version) |
|[ImageDrawTextEx](raylib.ImageDrawTextEx) |**dst**, **font**, **text**, **position**, **fontSize**, **spacing**, **tint** |Draw text (custom sprite font) within an image (destination) |
|[ImageDrawTriangle](raylib.ImageDrawTriangle) |**dst**, **v1**, **v2**, **v3**, **color** |Draw triangle within an image |
|[ImageDrawTriangleGradient](raylib.ImageDrawTriangleGradient) |**dst**, **v1**, **v2**, **v3**, **c1**, **c2**, **c3** |Draw triangle with interpolated colors within an image |
|[ImageDrawTriangleFan](raylib.ImageDrawTriangleFan) |**dst**, **points**, **color** |Draw a triangle fan defined by points within an image (first vertex is the center) |
|[ImageDrawTriangleLines](raylib.ImageDrawTriangleLines) |**dst**, **v1**, **v2**, **v3**, **color** |Draw triangle outline within an image |
|[ImageDrawTriangleStrip](raylib.ImageDrawTriangleStrip) |**dst**, **points**, **color** |Draw a triangle strip defined by points within an image |
|[ImageText](raylib.ImageText) |**text**, **fontSize**, **color** |Create an image from text (default font) |
|[ImageTextEx](raylib.ImageTextEx) |**font**, **text**, **fontSize**, **spacing**, **tint** |Create an image from text (custom sprite font) WARNING: Module required: rtext |
|[DrawTextureNPatch](raylib.DrawTextureNPatch) |**texture**, **nPatchInfo**, **dest**, **origin**=[0, 0], **rotation**=0, **tint**=WHITE |Draw a texture (or part of it) that stretches or shrinks nicely using n-patch info |
|[UpdateTexture](raylib.UpdateTexture) |**texture**, **pixels** |Update GPU texture with new data NOTE 1: pixels data must match texture.format NOTE 2: pixels data must contain at least as many pixels as texture |
|[UpdateTextureRec](raylib.UpdateTextureRec) |**texture**, **rec**, **pixels** |Update GPU texture rectangle with new data NOTE 1: pixels data must match texture.format NOTE 2: pixels data must contain as many pixels as rec contains NOTE 3: rec must fit completely within texture's width and height |
|[LoadTextureCubemap](raylib.LoadTextureCubemap) |**image**, **layout** |Load cubemap from image, multiple image cubemap layouts supported |

