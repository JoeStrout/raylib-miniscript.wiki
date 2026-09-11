## RCore

|Name | Parameters | Purpose |
|-----|------------|---------|
|[BeginDrawing](raylib.BeginDrawing) | |Setup canvas (framebuffer) to start drawing |
|[EndDrawing](raylib.EndDrawing) | |End canvas drawing and swap buffers (double buffering) |
|[ClearBackground](raylib.ClearBackground) |**color**=BLACK |Set background color (framebuffer clear color) |
|[BeginMode3D](raylib.BeginMode3D) |**camera** |Initializes 3D mode with custom camera (3D) |
|[EndMode3D](raylib.EndMode3D) | |Ends 3D mode and returns to default 2D orthographic mode |
|[GetScreenToWorldRay](raylib.GetScreenToWorldRay) |**position**, **camera** |Get a ray trace from screen position (i.e mouse) |
|[GetScreenToWorldRayEx](raylib.GetScreenToWorldRayEx) |**position**, **camera**, **width**=0, **height**=0 |Get a ray trace from the screen position (i.e mouse) within a specific section of the screen |
|[GetWorldToScreen](raylib.GetWorldToScreen) |**position**, **camera** |Get the screen space position from a 3d world space position |
|[GetWorldToScreenEx](raylib.GetWorldToScreenEx) |**position**, **camera**, **width**=0, **height**=0 |Get size position for a 3d world space position (useful for texture drawing) |
|[GetCameraMatrix](raylib.GetCameraMatrix) |**camera** |Get transform matrix for camera |
|[UpdateCamera](raylib.UpdateCamera) |**camera**, **mode**=CAMERA_CUSTOM |Update camera position for selected mode Camera mode: CAMERA_FREE, CAMERA_FIRST_PERSON, CAMERA_THIRD_PERSON, CAMERA_ORBITAL or CUSTOM |
|[UpdateCameraPro](raylib.UpdateCameraPro) |**camera**, **movement**=[0, 0, 0], **rotation**=[0, 0, 0], **zoom**=0 |Update camera movement, movement/rotation values should be provided by user |
|[LoadShader](raylib.LoadShader) |**vsFileName**=String(), **fsFileName**=String() |Load shader from files and bind default locations NOTE: If shader filename is NULL, using default vertex/fragment shaders |
|[LoadShaderFromMemory](raylib.LoadShaderFromMemory) |**vsCode**=String(), **fsCode**=String() |Load shader from code strings and bind default locations |
|[IsShaderValid](raylib.IsShaderValid) |**shader** |Check if a shader is valid (loaded on GPU) |
|[BeginShaderMode](raylib.BeginShaderMode) |**shader** |Begin custom shader mode |
|[EndShaderMode](raylib.EndShaderMode) | |End custom shader mode (returns to default shader) |
|[GetShaderLocation](raylib.GetShaderLocation) |**shader**, **uniformName** |Get shader uniform location |
|[GetShaderLocationAttrib](raylib.GetShaderLocationAttrib) |**shader**, **attribName** |Get shader attribute location |
|[SetShaderValueMatrix](raylib.SetShaderValueMatrix) |**shader**, **locIndex**, **mat** |Set shader uniform value (matrix 4x4) |
|[SetShaderValueTexture](raylib.SetShaderValueTexture) |**shader**, **locIndex**, **texture** |Set shader uniform value for texture |
|[SetShaderValue](raylib.SetShaderValue) |**shader**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT |Set shader uniform value |
|[SetShaderValueV](raylib.SetShaderValueV) |**shader**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT, **count**=0 |Set shader uniform value vector |
|[UnloadShader](raylib.UnloadShader) |**shader** |Unload shader from GPU memory (VRAM) |
|[SetTargetFPS](raylib.SetTargetFPS) |**fps** |Set target FPS (maximum) |
|[GetFrameTime](raylib.GetFrameTime) | |Get time in seconds for last frame drawn (delta time) |
|[GetTime](raylib.GetTime) | |Get elapsed time measure in seconds since InitTimer() |
|[GetFPS](raylib.GetFPS) | |Get current FPS NOTE: Calculating an average framerate |
|[IsKeyPressed](raylib.IsKeyPressed) |**key** |Check if a key has been pressed once |
|[IsKeyPressedRepeat](raylib.IsKeyPressedRepeat) |**key** |Check if a key has been pressed again |
|[IsKeyDown](raylib.IsKeyDown) |**key** |Check if a key is being pressed (key held down) |
|[IsKeyReleased](raylib.IsKeyReleased) |**key** |Check if a key has been released once |
|[IsKeyUp](raylib.IsKeyUp) |**key** |Check if a key is NOT being pressed (key not held down) |
|[GetKeyPressed](raylib.GetKeyPressed) | |Get the last key pressed |
|[GetCharPressed](raylib.GetCharPressed) | |Get the last char pressed |
|[GetKeyName](raylib.GetKeyName) |**key** | |
|[SetExitKey](raylib.SetExitKey) |**key** |Set a custom key to exit program NOTE: default exitKey is set to ESCAPE |
|[IsGamepadAvailable](raylib.IsGamepadAvailable) |**gamepad**=0 |Check if a gamepad is available |
|[GetGamepadName](raylib.GetGamepadName) |**gamepad**=0 | |
|[IsGamepadButtonPressed](raylib.IsGamepadButtonPressed) |**gamepad**=0, **button** |Check if a gamepad button has been pressed once |
|[IsGamepadButtonDown](raylib.IsGamepadButtonDown) |**gamepad**=0, **button** |Check if a gamepad button is being pressed |
|[IsGamepadButtonReleased](raylib.IsGamepadButtonReleased) |**gamepad**=0, **button** |Check if a gamepad button has NOT been pressed once |
|[IsGamepadButtonUp](raylib.IsGamepadButtonUp) |**gamepad**=0, **button** |Check if a gamepad button is NOT being pressed |
|[GetGamepadButtonPressed](raylib.GetGamepadButtonPressed) | |Get the last gamepad button pressed NOTE: Returns last gamepad button down, down->up change not considered |
|[GetGamepadAxisCount](raylib.GetGamepadAxisCount) |**gamepad**=0 |Get gamepad axis count |
|[GetGamepadAxisMovement](raylib.GetGamepadAxisMovement) |**gamepad**=0, **axis** |Get axis movement vector for a gamepad |
|[SetGamepadMappings](raylib.SetGamepadMappings) |**mappings** |Set internal gamepad mappings |
|[SetGamepadVibration](raylib.SetGamepadVibration) |**gamepad**=0, **leftMotor**=0.0, **rightMotor**=0.0, **duration**=0.0 |Set gamepad vibration |
|[IsMouseButtonPressed](raylib.IsMouseButtonPressed) |**button** |Check if a mouse button has been pressed once |
|[IsMouseButtonDown](raylib.IsMouseButtonDown) |**button** |Check if a mouse button is being pressed |
|[IsMouseButtonReleased](raylib.IsMouseButtonReleased) |**button** |Check if a mouse button has been released once |
|[IsMouseButtonUp](raylib.IsMouseButtonUp) |**button** |Check if a mouse button is NOT being pressed |
|[GetMouseX](raylib.GetMouseX) | |Get mouse position X |
|[GetMouseY](raylib.GetMouseY) | |Get mouse position Y |
|[GetMousePosition](raylib.GetMousePosition) | |Get mouse position XY |
|[GetMouseDelta](raylib.GetMouseDelta) | |Get mouse delta between frames |
|[GetMouseWheelMove](raylib.GetMouseWheelMove) | |Get mouse wheel movement Y |
|[SetMouseCursor](raylib.SetMouseCursor) |**cursor** |Set mouse cursor |
|[ShowCursor](raylib.ShowCursor) | |Show mouse cursor |
|[HideCursor](raylib.HideCursor) | |Hides mouse cursor |
|[IsCursorHidden](raylib.IsCursorHidden) | |Check if cursor is not visible |
|[IsCursorOnScreen](raylib.IsCursorOnScreen) | |Check if cursor is on the current screen |
|[SetWindowTitle](raylib.SetWindowTitle) |**caption**="raylib-miniscript" |Set title for window |
|[SetWindowIcon](raylib.SetWindowIcon) |**image** |Set icon for window NOTE 1: Image must be in RGBA format, 8bit per channel NOTE 2: Image is scaled by the OS for all required sizes |
|[SetWindowIcons](raylib.SetWindowIcons) |**images**, **count**=0 |Set icon for window, multiple images NOTE 1: Images must be in RGBA format, 8bit per channel NOTE 2: The multiple images are used depending on provided sizes Standard Windows icon sizes: 256, 128, 96, 64, 48, 32, 24, 16 |
|[GetScreenWidth](raylib.GetScreenWidth) | |Get current screen width |
|[GetScreenHeight](raylib.GetScreenHeight) | |Get current screen height |
|[GetRenderWidth](raylib.GetRenderWidth) | |Get current render width which is equal to screen width*dpi scale |
|[GetRenderHeight](raylib.GetRenderHeight) | |Get current screen height which is equal to screen height*dpi scale |
|[InitWindow](raylib.InitWindow) |**width**=960, **height**=640, **title**="raylib-miniscript" |Initialize window and OpenGL context |
|[CloseWindow](raylib.CloseWindow) | |Close window and unload OpenGL context |
|[WindowShouldClose](raylib.WindowShouldClose) | |Check if application should close NOTE: By default, if KEY_ESCAPE pressed or window close icon clicked |
|[IsWindowFullscreen](raylib.IsWindowFullscreen) | |Check if window is currently fullscreen |
|[IsWindowHidden](raylib.IsWindowHidden) | |Check if window is currently hidden |
|[IsWindowMinimized](raylib.IsWindowMinimized) | |Check if window has been minimized |
|[IsWindowMaximized](raylib.IsWindowMaximized) | |Check if window has been maximized |
|[IsWindowResized](raylib.IsWindowResized) | |Check if window has been resizedLastFrame |
|[IsWindowState](raylib.IsWindowState) |**flags** |Check if one specific window flag is enabled |
|[SetWindowState](raylib.SetWindowState) |**flags** |Set window configuration state using flags |
|[ClearWindowState](raylib.ClearWindowState) |**flags** |Clear window configuration state flags |
|[ToggleFullscreen](raylib.ToggleFullscreen) | |Toggle fullscreen mode |
|[ToggleBorderlessWindowed](raylib.ToggleBorderlessWindowed) | |Toggle borderless windowed mode |
|[MaximizeWindow](raylib.MaximizeWindow) | |Set window state: maximized, if resizable |
|[MinimizeWindow](raylib.MinimizeWindow) | |Set window state: minimized |
|[RestoreWindow](raylib.RestoreWindow) | |Restore window from being minimized/maximized |
|[SetWindowPosition](raylib.SetWindowPosition) |**x**, **y** |Set window position on screen (windowed mode) |
|[SetWindowMonitor](raylib.SetWindowMonitor) |**monitor** |Set monitor for the current window |
|[SetWindowMinSize](raylib.SetWindowMinSize) |**width**, **height** |Set window minimum dimensions (FLAG_WINDOW_RESIZABLE) |
|[SetWindowMaxSize](raylib.SetWindowMaxSize) |**width**, **height** |Set window maximum dimensions (FLAG_WINDOW_RESIZABLE) |
|[SetWindowSize](raylib.SetWindowSize) |**width**, **height** |Set window dimensions |
|[SetWindowOpacity](raylib.SetWindowOpacity) |**opacity** |Set window opacity, value opacity is between 0.0 and 1.0 |
|[SetWindowFocused](raylib.SetWindowFocused) | |Set window focused |
|[GetWindowHandle](raylib.GetWindowHandle) | |Local storage for the window handle returned by glfwGetX11Window This is needed as X11 handles are integers and may not fit inside a pointer depending on platform Storing the handle locally and returning a pointer in GetWindowHandle allows the code to work regardless of pointer width Get native window handle |
|[GetMonitorCount](raylib.GetMonitorCount) | |Get number of monitors |
|[GetCurrentMonitor](raylib.GetCurrentMonitor) | |Get current monitor where window is placed |
|[GetMonitorPosition](raylib.GetMonitorPosition) |**monitor**=0 |Get selected monitor position |
|[GetMonitorWidth](raylib.GetMonitorWidth) |**monitor**=0 |Get selected monitor width (currently used by monitor) |
|[GetMonitorHeight](raylib.GetMonitorHeight) |**monitor**=0 |Get selected monitor height (currently used by monitor) |
|[GetMonitorPhysicalWidth](raylib.GetMonitorPhysicalWidth) |**monitor**=0 |Get selected monitor physical width in millimetres |
|[GetMonitorPhysicalHeight](raylib.GetMonitorPhysicalHeight) |**monitor**=0 |Get selected monitor physical height in millimetres |
|[GetMonitorRefreshRate](raylib.GetMonitorRefreshRate) |**monitor**=0 |Get selected monitor refresh rate |
|[GetMonitorName](raylib.GetMonitorName) |**monitor**=0 | |
|[GetWindowPosition](raylib.GetWindowPosition) | |Get window position XY on monitor |
|[GetWindowScaleDPI](raylib.GetWindowScaleDPI) | |Get window scale DPI factor for current monitor |
|[IsWindowFocused](raylib.IsWindowFocused) | |Check if window has the focus |
|[IsWindowReady](raylib.IsWindowReady) | |Check if window has been initialized successfully |
|[GetMouseWheelMoveV](raylib.GetMouseWheelMoveV) | |Get mouse wheel movement X/Y as a vector |
|[SetMousePosition](raylib.SetMousePosition) |**x**, **y** |Set mouse position XY |
|[SetMouseOffset](raylib.SetMouseOffset) |**offsetX**, **offsetY** |Set mouse offset NOTE: Useful when rendering to different size targets |
|[SetMouseScale](raylib.SetMouseScale) |**scaleX**, **scaleY** |Set mouse scaling NOTE: Useful when rendering to different size targets |
|[EnableCursor](raylib.EnableCursor) | |Enables cursor (unlock cursor) |
|[DisableCursor](raylib.DisableCursor) | |Disables cursor (lock cursor) |
|[GetTouchX](raylib.GetTouchX) | |Get touch position X for touch point 0 (relative to screen size) |
|[GetTouchY](raylib.GetTouchY) | |Get touch position Y for touch point 0 (relative to screen size) |
|[GetTouchPosition](raylib.GetTouchPosition) |**index**=0 |Get touch position XY for a touch point index (relative to screen size) |
|[GetTouchPointId](raylib.GetTouchPointId) |**index**=0 |Get touch point identifier for given index |
|[GetTouchPointCount](raylib.GetTouchPointCount) | |Get number of touch points |
|[SetGesturesEnabled](raylib.SetGesturesEnabled) |**flags** |Enable only desired gestures to be detected |
|[IsGestureDetected](raylib.IsGestureDetected) |**gesture** |Check if a gesture have been detected |
|[GetGestureDetected](raylib.GetGestureDetected) | |Get latest detected gesture |
|[GetGestureHoldDuration](raylib.GetGestureHoldDuration) | |Hold time measured in seconds |
|[GetGestureDragVector](raylib.GetGestureDragVector) | |Get drag vector (between initial touch point to current) |
|[GetGestureDragAngle](raylib.GetGestureDragAngle) | |Get drag angle NOTE: Angle in degrees, horizontal-right is 0, counterclockwise |
|[GetGesturePinchVector](raylib.GetGesturePinchVector) | |Get distance between two pinch points |
|[GetGesturePinchAngle](raylib.GetGesturePinchAngle) | |Get angle between two pinch points NOTE: Angle in degrees, horizontal-right is 0, counterclockwise |
|[BeginMode2D](raylib.BeginMode2D) |**camera** |Initialize 2D mode with custom camera (2D) |
|[EndMode2D](raylib.EndMode2D) | |Ends 2D mode with custom camera |
|[GetCameraMatrix2D](raylib.GetCameraMatrix2D) |**camera** |Get camera 2d transform matrix |
|[GetWorldToScreen2D](raylib.GetWorldToScreen2D) |**position**, **camera** |Get the screen space position for a 2d camera world space position |
|[GetScreenToWorld2D](raylib.GetScreenToWorld2D) |**position**, **camera** |Get the world space position for a 2d camera screen space position |
|[BeginBlendMode](raylib.BeginBlendMode) |**mode** |Begin blending mode (alpha, additive, multiplied, subtract, custom) NOTE: Blend modes supported are enumerated in BlendMode enum |
|[EndBlendMode](raylib.EndBlendMode) | |End blending mode (reset to default: alpha blending) |
|[rlSetBlendFactors](raylib.rlSetBlendFactors) |**glSrcFactor**, **glDstFactor**, **glEquation** |Set blending mode factor and equation |
|[rlSetBlendFactorsSeparate](raylib.rlSetBlendFactorsSeparate) |**glSrcRGB**, **glDstRGB**, **glSrcAlpha**, **glDstAlpha**, **glEqRGB**, **glEqAlpha** |Set blending mode factor and equation separately for RGB and alpha |
|[rlMatrixMode](raylib.rlMatrixMode) |**mode** |Choose the current matrix to be transformed |
|[rlPushMatrix](raylib.rlPushMatrix) | |Push the current matrix into RLGL.State.stack |
|[rlPopMatrix](raylib.rlPopMatrix) | |Pop latest inserted matrix from RLGL.State.stack |
|[rlLoadIdentity](raylib.rlLoadIdentity) | |Reset current matrix to identity matrix |
|[rlTranslatef](raylib.rlTranslatef) |**x**=0, **y**=0, **z**=0 |Multiply the current matrix by a translation matrix |
|[rlRotatef](raylib.rlRotatef) |**angle**=0, **x**=0, **y**=0, **z**=0 |Multiply the current matrix by a rotation matrix NOTE: The provided angle must be in degrees |
|[rlScalef](raylib.rlScalef) |**x**=1, **y**=1, **z**=1 |Multiply the current matrix by a scaling matrix |
|[rlMultMatrixf](raylib.rlMultMatrixf) |**matf** |Multiply the current matrix by another matrix |
|[rlFrustum](raylib.rlFrustum) |**left**, **right**, **bottom**, **top**, **znear**, **zfar** |Multiply the current matrix by a perspective matrix generated by parameters |
|[rlOrtho](raylib.rlOrtho) |**left**, **right**, **bottom**, **top**, **znear**, **zfar** |Multiply the current matrix by an orthographic matrix generated by parameters |
|[rlViewport](raylib.rlViewport) |**x**, **y**, **width**, **height** |Set the viewport area (transformation from normalized device coordinates to window coordinates) |
|[rlSetClipPlanes](raylib.rlSetClipPlanes) |**nearPlane**, **farPlane** |Set clip planes distances |
|[rlGetCullDistanceNear](raylib.rlGetCullDistanceNear) | |Get cull plane distance near |
|[rlGetCullDistanceFar](raylib.rlGetCullDistanceFar) | |Get cull plane distance far |
|[rlGetActiveFramebuffer](raylib.rlGetActiveFramebuffer) | |Get the currently active render texture (fbo); 0 for the default framebuffer |
|[rlEnableBackfaceCulling](raylib.rlEnableBackfaceCulling) | | |
|[rlDisableBackfaceCulling](raylib.rlDisableBackfaceCulling) | | |
|[rlEnableDepthTest](raylib.rlEnableDepthTest) | | |
|[rlDisableDepthTest](raylib.rlDisableDepthTest) | | |
|[rlEnableDepthMask](raylib.rlEnableDepthMask) | | |
|[rlDisableDepthMask](raylib.rlDisableDepthMask) | | |
|[rlEnableWireMode](raylib.rlEnableWireMode) | |Enable wire mode |
|[rlDisableWireMode](raylib.rlDisableWireMode) | |Disable wire mode |
|[rlEnableSmoothLines](raylib.rlEnableSmoothLines) | |Enable line aliasing |
|[rlDisableSmoothLines](raylib.rlDisableSmoothLines) | |Disable line aliasing |
|[rlSetLineWidth](raylib.rlSetLineWidth) |**width**=1 | |
|[rlGetLineWidth](raylib.rlGetLineWidth) | |Get the line drawing width |
|[rlDrawRenderBatchActive](raylib.rlDrawRenderBatchActive) | |Update and draw internal render batch |
|[rlGetMatrixModelview](raylib.rlGetMatrixModelview) | |Get internal modelview matrix |
|[rlGetMatrixProjection](raylib.rlGetMatrixProjection) | |Get internal projection matrix |
|[rlSetMatrixProjection](raylib.rlSetMatrixProjection) |**proj** |Set a custom projection matrix (replaces internal projection matrix) |
|[rlSetMatrixModelview](raylib.rlSetMatrixModelview) |**view** |Set a custom modelview matrix (replaces internal modelview matrix) |
|[BeginScissorMode](raylib.BeginScissorMode) |**x**, **y**, **width**, **height** |Begin scissor mode (define screen area for following drawing) NOTE: Scissor rec refers to bottom-left corner, changing it to upper-left |
|[EndScissorMode](raylib.EndScissorMode) | |End scissor mode |
|[BeginVrStereoMode](raylib.BeginVrStereoMode) |**config** |Begin VR drawing configuration |
|[EndVrStereoMode](raylib.EndVrStereoMode) | |End VR drawing process (and desktop mirror) |
|[LoadVrStereoConfig](raylib.LoadVrStereoConfig) |**device** |Load VR stereo config for VR simulator device parameters |
|[UnloadVrStereoConfig](raylib.UnloadVrStereoConfig) |**config** |Unload VR stereo config properties |
|[OpenURL](raylib.OpenURL) |**url** |Open URL with default system browser (if available) NOTE: This function is only safe to use if you control the URL given A user could craft a malicious string performing another action Only call this function yourself not with user input or make sure to check the string yourself REF: https://github.com/raysan5/raylib/issues/686 |
|[SetClipboardText](raylib.SetClipboardText) |**text** |Set clipboard text content |
|[GetClipboardText](raylib.GetClipboardText) | | |
|[EnableEventWaiting](raylib.EnableEventWaiting) | |Enable waiting for events on EndDrawing(), no automatic event polling |
|[DisableEventWaiting](raylib.DisableEventWaiting) | |Disable waiting for events on EndDrawing(), automatic events polling |
|[GetClipboardImage](raylib.GetClipboardImage) | |Get clipboard image |
|[IsFileExtension](raylib.IsFileExtension) |**fileName**, **ext** |Check file extension |
|[TakeScreenshot](raylib.TakeScreenshot) |**fileName** |Takes a screenshot of current screen NOTE: Provided fileName should not contain paths, saving to working directory |
|[SetConfigFlags](raylib.SetConfigFlags) |**flags** |Setup window configuration flags (view FLAGS) NOTE: This function is expected to be called before window creation, because it sets up some flags for the window creation process To configure window states after creation, use SetWindowState() |
|[EncodeDataBase64](raylib.EncodeDataBase64) |**data**, **dataSize** |Encode data to Base64 string NOTE: Returned string includes NULL terminator, considered on outputSize |
|[WaitTime](raylib.WaitTime) |**seconds**=1.0 |Wait for some time (stop program execution) NOTE: Sleep() granularity could be around 10 ms, it means, Sleep() could take longer than expected... for that reason a busy wait loop is used REF: http://stackoverflow.com/questions/43057578/c-programming-win32-games-sleep-taking-longer-than-expected REF: http://www.geisswerks.com/ryan/FAQS/timing.html --> All about timing on Win32! |
|[SwapScreenBuffer](raylib.SwapScreenBuffer) | |Swap back buffer with front buffer (screen drawing) |
|[PollInputEvents](raylib.PollInputEvents) | |Register all input events |
|[LoadFileText](raylib.LoadFileText) |**fileName** |Load text data from file, returns a '\0' terminated string NOTE: text chars array should be freed manually |
|[LoadFileData](raylib.LoadFileData) |**fileName** | |
|[UnloadFileData](raylib.UnloadFileData) |**data** |Unload file data allocated by LoadFileData() |
|[SaveFileData](raylib.SaveFileData) |**fileName**, **data**, **dataSize**=0 |Save data to file from buffer |
|[ExportDataAsCode](raylib.ExportDataAsCode) |**data**, **dataSize**, **fileName** |Export data to code (.h), returns true on success |
|[UnloadFileText](raylib.UnloadFileText) |**text** |Unload file text data allocated by LoadFileText() |
|[SaveFileText](raylib.SaveFileText) |**fileName**, **text** |Save text data to file (write), string must be '\0' terminated |
|[SetLoadFileDataCallback](raylib.SetLoadFileDataCallback) |**callback**=null |Set custom file binary data loader |
|[SetSaveFileDataCallback](raylib.SetSaveFileDataCallback) |**callback**=null |Set custom file binary data saver |
|[SetLoadFileTextCallback](raylib.SetLoadFileTextCallback) |**callback**=null |Set custom file text data loader |
|[SetSaveFileTextCallback](raylib.SetSaveFileTextCallback) |**callback**=null |Set custom file text data saver |
|[FileRename](raylib.FileRename) |**fileName**, **fileRename** |Rename file (if exists) NOTE: Only rename file name required, not full path |
|[FileRemove](raylib.FileRemove) |**fileName** |Remove file (if exists) |
|[FileCopy](raylib.FileCopy) |**srcPath**, **dstPath** |Copy file from one path to another NOTE: If destination path does not exist, it is created! |
|[FileMove](raylib.FileMove) |**srcPath**, **dstPath** |Move file from one directory to another NOTE: If dst directories do not exists they are created |
|[FileTextReplace](raylib.FileTextReplace) |**fileName**, **search**, **replacement** |Replace text in an existing file WARNING: DEPENDENCY: [rtext] module |
|[FileTextFindIndex](raylib.FileTextFindIndex) |**fileName**, **search** |Find text index position in existing file WARNING: DEPENDENCY: [rtext] module |
|[FileExists](raylib.FileExists) |**fileName** |Check if the file exists |
|[DirectoryExists](raylib.DirectoryExists) |**dirPath** |Check if a directory path exists |
|[GetFileLength](raylib.GetFileLength) |**fileName** |Get file length in bytes NOTE: GetFileSize() conflicts with windows.h |
|[GetFileModTime](raylib.GetFileModTime) |**fileName** |Get file modification time (last write time) |
|[GetFileExtension](raylib.GetFileExtension) |**fileName** | |
|[GetFileName](raylib.GetFileName) |**filePath** | |
|[GetFileNameWithoutExt](raylib.GetFileNameWithoutExt) |**filePath** | |
|[GetDirectoryPath](raylib.GetDirectoryPath) |**filePath** | |
|[GetPrevDirectoryPath](raylib.GetPrevDirectoryPath) |**dirPath** | |
|[GetWorkingDirectory](raylib.GetWorkingDirectory) | | |
|[GetApplicationDirectory](raylib.GetApplicationDirectory) | | |
|[MakeDirectory](raylib.MakeDirectory) |**dirPath** |Create directories (including full path requested), returns 0 on success |
|[ChangeDirectory](raylib.ChangeDirectory) |**dirPath** |Change working directory, returns true on success |
|[IsPathFile](raylib.IsPathFile) |**path** |Check if a given path point to a file |
|[IsFileNameValid](raylib.IsFileNameValid) |**fileName** |Check if fileName is valid for the platform/OS |
|[LoadDirectoryFiles](raylib.LoadDirectoryFiles) |**dirPath** |Load directory filepaths NOTE: Base path is prepended to the scanned filepaths WARNING: Directory is scanned twice, first time to get paths count Scanneed files and directories, no recursive/subdirs scanning |
|[LoadDirectoryFilesEx](raylib.LoadDirectoryFilesEx) |**basePath**, **filter**, **scanSubdirs**=0 |Load directory filepaths with extension filtering and recursive directory scan Use "*.*" to include all files and directories on scan Use "FILES*" to include only files on scan Use "DIRS*" to include only directories on scan WARNING: Directory is scanned twice, first time to get paths count |
|[UnloadDirectoryFiles](raylib.UnloadDirectoryFiles) |**files** |Unload directory filepaths WARNING: files.count is not reseted to 0 after unloading |
|[IsFileDropped](raylib.IsFileDropped) | |Check if a file has been dropped into window |
|[LoadDroppedFiles](raylib.LoadDroppedFiles) | |Load dropped filepaths |
|[UnloadDroppedFiles](raylib.UnloadDroppedFiles) |**files** |Unload dropped filepaths |
|[GetDirectoryFileCount](raylib.GetDirectoryFileCount) |**dirPath** | |
|[GetDirectoryFileCountEx](raylib.GetDirectoryFileCountEx) |**basePath**, **filter**, **scanSubdirs**=0 | |
|[CompressData](raylib.CompressData) |**data**, **dataSize**=0 | |
|[DecompressData](raylib.DecompressData) |**compData**, **compDataSize**=0 | |
|[DecodeDataBase64](raylib.DecodeDataBase64) |**text** | |
|[ComputeCRC32](raylib.ComputeCRC32) |**data**, **dataSize**=0 | |
|[ComputeMD5](raylib.ComputeMD5) |**data**, **dataSize**=0 | |
|[ComputeSHA1](raylib.ComputeSHA1) |**data**, **dataSize**=0 | |
|[ComputeSHA256](raylib.ComputeSHA256) |**data**, **dataSize**=0 | |
|[LoadAutomationEventList](raylib.LoadAutomationEventList) |**fileName**=String() |Load automation events list from file, NULL for empty list, capacity = MAX_AUTOMATION_EVENTS |
|[UnloadAutomationEventList](raylib.UnloadAutomationEventList) |**list** |Unload automation events list from file |
|[ExportAutomationEventList](raylib.ExportAutomationEventList) |**list**, **fileName** |Export automation events list as text file |
|[SetAutomationEventList](raylib.SetAutomationEventList) |**list**=null |Setup automation event list to record to |
|[SetAutomationEventBaseFrame](raylib.SetAutomationEventBaseFrame) |**frame** |Set automation event internal base frame to start recording |
|[StartAutomationEventRecording](raylib.StartAutomationEventRecording) | |Start recording automation events (AutomationEventList must be set) |
|[StopAutomationEventRecording](raylib.StopAutomationEventRecording) | |Stop recording automation events |
|[PlayAutomationEvent](raylib.PlayAutomationEvent) |**event** |Play a recorded automation event |
|[SetRandomSeed](raylib.SetRandomSeed) |**seed** |Set the seed for the random number generator |
|[GetRandomValue](raylib.GetRandomValue) |**min**, **max** |Get a random value between min and max included |
|[LoadRandomSequence](raylib.LoadRandomSequence) |**count**, **min**, **max** |Load random values sequence, no values repeated, min and max included |
|[UnloadRandomSequence](raylib.UnloadRandomSequence) |**sequence**=null |Unload random values sequence |
|[SetTraceLogLevel](raylib.SetTraceLogLevel) |**logLevel** |Logging and tracing |
|[SetTraceLogCallback](raylib.SetTraceLogCallback) |**callback**=null |Set custom trace log |
|[TraceLog](raylib.TraceLog) |**logLevel**, **text** |Show trace log messages (LOG_INFO, LOG_WARNING, LOG_ERROR, LOG_DEBUG) |

