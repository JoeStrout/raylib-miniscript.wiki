## RCore

|Name | Parameters | Purpose |
|-----|------------|---------|
|[BeginDrawing](raylib.BeginDrawing) | |Begin canvas (framebuffer) drawing |
|[EndDrawing](raylib.EndDrawing) | |End canvas (framebuffer) drawing and swap buffers (double buffering) |
|[ClearBackground](raylib.ClearBackground) |**color**=BLACK |Clear background (framebuffer) to color (default BLACK) |
|[BeginMode3D](raylib.BeginMode3D) |**camera** |Begin 3D mode with a custom camera (Camera3D map) |
|[EndMode3D](raylib.EndMode3D) | |End 3D mode and return to default 2D orthographic mode |
|[GetScreenToWorldRay](raylib.GetScreenToWorldRay) |**position**, **camera** |Get a ray trace from a screen position (e.g. mouse) |
|[GetScreenToWorldRayEx](raylib.GetScreenToWorldRayEx) |**position**, **camera**, **width**=0, **height**=0 |Get a ray trace from a screen position (e.g. mouse) within a viewport of the given width and height (0 means the screen width/height) |
|[GetWorldToScreen](raylib.GetWorldToScreen) |**position**, **camera** |Get screen space position from a 3D world space position |
|[GetWorldToScreenEx](raylib.GetWorldToScreenEx) |**position**, **camera**, **width**=0, **height**=0 |Get screen space position for a 3D world space position, within a viewport of the given width and height (0 means the screen width/height); useful for texture drawing |
|[GetCameraMatrix](raylib.GetCameraMatrix) |**camera** |Get transform matrix for camera |
|[UpdateCamera](raylib.UpdateCamera) |**camera**, **mode**=CAMERA_CUSTOM |Update camera position for the selected mode: CAMERA_FREE, CAMERA_FIRST_PERSON, CAMERA_THIRD_PERSON, CAMERA_ORBITAL or CAMERA_CUSTOM (default). Updates the camera map in place |
|[UpdateCameraPro](raylib.UpdateCameraPro) |**camera**, **movement**=[0, 0, 0], **rotation**=[0, 0, 0], **zoom**=0 |Update camera by the given movement and rotation (Vector3s) and zoom, all provided by the caller. Updates the camera map in place |
|[GetCameraForward](raylib.GetCameraForward) |**camera** |Returns the camera's forward vector (normalized) |
|[GetCameraUp](raylib.GetCameraUp) |**camera** |Returns the camera's up vector (normalized). Note: the up vector might not be perpendicular to the forward vector |
|[GetCameraRight](raylib.GetCameraRight) |**camera** |Returns the camera's right vector (normalized) |
|[CameraMoveForward](raylib.CameraMoveForward) |**camera**, **distance**, **moveInWorldPlane**=1 |Moves the camera in its forward direction (in the world plane if moveInWorldPlane is true). Updates the camera map in place |
|[CameraMoveUp](raylib.CameraMoveUp) |**camera**, **distance** |Moves the camera in its up direction. Updates the camera map in place |
|[CameraMoveRight](raylib.CameraMoveRight) |**camera**, **distance**, **moveInWorldPlane**=1 |Moves the camera in its current right direction (in the world plane if moveInWorldPlane is true). Updates the camera map in place |
|[CameraMoveToTarget](raylib.CameraMoveToTarget) |**camera**, **delta** |Moves the camera position closer to/farther from the camera target. Updates the camera map in place |
|[CameraYaw](raylib.CameraYaw) |**camera**, **angle**, **rotateAroundTarget**=0 |Rotates the camera around its up vector. Yaw is "looking left and right". If rotateAroundTarget is false, the camera rotates around its position. Angle is in radians. Updates the camera map in place |
|[CameraPitch](raylib.CameraPitch) |**camera**, **angle**, **lockView**=1, **rotateAroundTarget**=0, **rotateUp**=0 |Rotates the camera around its right vector; pitch is "looking up and down". lockView prevents camera overrotation (aka "somersaults"); rotateAroundTarget defines if rotation is around target or around its position; rotateUp rotates the up direction as well (typically only useful in CAMERA_FREE). Angle is in radians. Updates the camera map in place |
|[CameraRoll](raylib.CameraRoll) |**camera**, **angle** |Rotates the camera around its forward vector. Roll is "turning your head sideways to the left or right". Angle is in radians. Updates the camera map in place |
|[GetCameraViewMatrix](raylib.GetCameraViewMatrix) |**camera** |Returns the camera view matrix |
|[GetCameraProjectionMatrix](raylib.GetCameraProjectionMatrix) |**camera**, **aspect**=0 |Returns the camera projection matrix for the given aspect ratio (0 means the screen's aspect ratio) |
|[LoadShader](raylib.LoadShader) |**vsFileName**="", **fsFileName**="" |Load shader from files and bind default locations. If a filename is empty, the default vertex/fragment shader is used. Returns null on failure |
|[LoadShaderFromMemory](raylib.LoadShaderFromMemory) |**vsCode**="", **fsCode**="" |Load shader from code strings and bind default locations. If a code string is empty, the default vertex/fragment shader is used. Returns null on failure |
|[IsShaderValid](raylib.IsShaderValid) |**shader** |Check if shader is valid (loaded on GPU) |
|[BeginShaderMode](raylib.BeginShaderMode) |**shader** |Begin custom shader mode |
|[EndShaderMode](raylib.EndShaderMode) | |End custom shader mode (returns to default shader) |
|[GetShaderLocation](raylib.GetShaderLocation) |**shader**, **uniformName** |Get shader uniform location |
|[GetShaderLocationAttrib](raylib.GetShaderLocationAttrib) |**shader**, **attribName** |Get shader attribute location |
|[GetShaderLoc](raylib.GetShaderLoc) |**shader**, **locIndex** |Get one entry of a shader's location table (SHADER_LOC_MATRIX_MODEL, SHADER_LOC_VECTOR_VIEW...): the uniform or attribute location raylib uses for it, or -1 if none |
|[SetShaderLoc](raylib.SetShaderLoc) |**shader**, **locIndex**, **location** |Set one entry of a shader's location table (SHADER_LOC_MATRIX_MODEL, SHADER_LOC_VECTOR_VIEW...), usually to a location from GetShaderLocation, so raylib feeds that uniform or attribute when drawing. Every copy of the shader shares the table |
|[SetShaderValueMatrix](raylib.SetShaderValueMatrix) |**shader**, **locIndex**, **mat** |Set shader uniform value (matrix 4x4) |
|[SetShaderValueTexture](raylib.SetShaderValueTexture) |**shader**, **locIndex**, **texture** |Set shader uniform value for texture |
|[SetShaderValue](raylib.SetShaderValue) |**shader**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT |Set shader uniform value. value may be a number, a list of numbers, a vector/color map, or RawData; uniformType is a SHADER_UNIFORM_* constant (default SHADER_UNIFORM_FLOAT) |
|[SetShaderValueV](raylib.SetShaderValueV) |**shader**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT, **count**=0 |Set shader uniform array value: value is a list of numbers, a list of vectors/colors, or RawData. count is the number of elements (0 means infer from the list) |
|[UnloadShader](raylib.UnloadShader) |**shader** |Unload shader from GPU memory (VRAM) |
|[SetTargetFPS](raylib.SetTargetFPS) |**fps** |Set target FPS (maximum) |
|[GetFrameTime](raylib.GetFrameTime) | |Get time in seconds for last frame drawn (delta time) |
|[GetTime](raylib.GetTime) | |Get elapsed time in seconds since InitWindow() |
|[GetFPS](raylib.GetFPS) | |Get current FPS (averaged over recent frames) |
|[IsKeyPressed](raylib.IsKeyPressed) |**key** |Check if key has been pressed once |
|[IsKeyPressedRepeat](raylib.IsKeyPressedRepeat) |**key** |Check if key has been pressed again (key repeat while held down) |
|[IsKeyDown](raylib.IsKeyDown) |**key** |Check if key is being pressed (key held down) |
|[IsKeyReleased](raylib.IsKeyReleased) |**key** |Check if key has been released once |
|[IsKeyUp](raylib.IsKeyUp) |**key** |Check if key is NOT being pressed (key not held down) |
|[GetKeyPressed](raylib.GetKeyPressed) | |Get key pressed (keycode); call it multiple times for keys queued. Returns 0 when the queue is empty |
|[GetCharPressed](raylib.GetCharPressed) | |Get char pressed (Unicode codepoint); call it multiple times for chars queued. Returns 0 when the queue is empty |
|[GetKeyName](raylib.GetKeyName) |**key** |Get the character a key types on the current keyboard layout (e.g. "q" for KEY_A on an AZERTY keyboard), or "" if none |
|[SetExitKey](raylib.SetExitKey) |**key** |Set a custom key to exit program (default is KEY_ESCAPE; KEY_NULL disables it) |
|[IsGamepadAvailable](raylib.IsGamepadAvailable) |**gamepad**=0 |Check if gamepad is available |
|[GetGamepadName](raylib.GetGamepadName) |**gamepad**=0 |Get the internal name of a gamepad, or "" if there is none |
|[IsGamepadButtonPressed](raylib.IsGamepadButtonPressed) |**gamepad**=0, **button** |Check if gamepad button has been pressed once |
|[IsGamepadButtonDown](raylib.IsGamepadButtonDown) |**gamepad**=0, **button** |Check if gamepad button is being pressed |
|[IsGamepadButtonReleased](raylib.IsGamepadButtonReleased) |**gamepad**=0, **button** |Check if gamepad button has been released once |
|[IsGamepadButtonUp](raylib.IsGamepadButtonUp) |**gamepad**=0, **button** |Check if gamepad button is NOT being pressed |
|[GetGamepadButtonPressed](raylib.GetGamepadButtonPressed) | |Get the last gamepad button pressed. Note: returns the last button that went down; releases are not considered |
|[GetGamepadAxisCount](raylib.GetGamepadAxisCount) |**gamepad**=0 |Get gamepad axis count |
|[GetGamepadAxisMovement](raylib.GetGamepadAxisMovement) |**gamepad**=0, **axis** |Get movement value (-1 to 1) for a gamepad axis |
|[SetGamepadMappings](raylib.SetGamepadMappings) |**mappings** |Set internal gamepad mappings from a string in SDL_GameControllerDB format |
|[SetGamepadVibration](raylib.SetGamepadVibration) |**gamepad**=0, **leftMotor**=0.0, **rightMotor**=0.0, **duration**=0.0 |Set gamepad vibration: motor strengths (0 to 1) for the given duration in seconds |
|[IsMouseButtonPressed](raylib.IsMouseButtonPressed) |**button** |Check if mouse button has been pressed once |
|[IsMouseButtonDown](raylib.IsMouseButtonDown) |**button** |Check if mouse button is being pressed |
|[IsMouseButtonReleased](raylib.IsMouseButtonReleased) |**button** |Check if mouse button has been released once |
|[IsMouseButtonUp](raylib.IsMouseButtonUp) |**button** |Check if mouse button is NOT being pressed |
|[GetMouseX](raylib.GetMouseX) | |Get mouse position X |
|[GetMouseY](raylib.GetMouseY) | |Get mouse position Y |
|[GetMousePosition](raylib.GetMousePosition) | |Get mouse position as a map with x and y |
|[GetMouseDelta](raylib.GetMouseDelta) | |Get mouse delta between frames, as a map with x and y |
|[GetMouseWheelMove](raylib.GetMouseWheelMove) | |Get mouse wheel movement for X or Y, whichever is larger |
|[SetMouseCursor](raylib.SetMouseCursor) |**cursor** |Set mouse cursor shape (a MOUSE_CURSOR_* constant) |
|[ShowCursor](raylib.ShowCursor) | |Show mouse cursor |
|[HideCursor](raylib.HideCursor) | |Hide mouse cursor |
|[IsCursorHidden](raylib.IsCursorHidden) | |Check if cursor is not visible |
|[IsCursorOnScreen](raylib.IsCursorOnScreen) | |Check if cursor is on the current screen |
|[SetWindowTitle](raylib.SetWindowTitle) |**caption**="raylib-miniscript" |Set title for window |
|[SetWindowIcon](raylib.SetWindowIcon) |**image** |Set icon for window. Image must be in RGBA format, 8 bits per channel; it is scaled by the OS for all required sizes |
|[SetWindowIcons](raylib.SetWindowIcons) |**images**, **count**=0 |Set icon for window from a list of images (count limits how many are used; 0 means all). Images must be in RGBA format, 8 bits per channel; the OS picks among them by size. Standard Windows icon sizes: 256, 128, 96, 64, 48, 32, 24, 16. Not supported on web |
|[GetScreenWidth](raylib.GetScreenWidth) | |Get current screen width |
|[GetScreenHeight](raylib.GetScreenHeight) | |Get current screen height |
|[GetRenderWidth](raylib.GetRenderWidth) | |Get current render width, which is equal to screen width * DPI scale |
|[GetRenderHeight](raylib.GetRenderHeight) | |Get current render height, which is equal to screen height * DPI scale |
|[InitWindow](raylib.InitWindow) |**width**=960, **height**=640, **title**="raylib-miniscript" |Initialize window and OpenGL context |
|[CloseWindow](raylib.CloseWindow) | |Close window and unload OpenGL context |
|[WindowShouldClose](raylib.WindowShouldClose) | |Check if application should close (by default, KEY_ESCAPE pressed or window close icon clicked). Always false on web |
|[IsWindowFullscreen](raylib.IsWindowFullscreen) | |Check if window is currently fullscreen |
|[IsWindowHidden](raylib.IsWindowHidden) | |Check if window is currently hidden. Not supported on web |
|[IsWindowMinimized](raylib.IsWindowMinimized) | |Check if window has been minimized. Not supported on web |
|[IsWindowMaximized](raylib.IsWindowMaximized) | |Check if window has been maximized. Not supported on web |
|[IsWindowResized](raylib.IsWindowResized) | |Check if window has been resized last frame. Not supported on web |
|[IsWindowState](raylib.IsWindowState) |**flags** |Check if one specific window flag (FLAG_*) is enabled. Not supported on web |
|[SetWindowState](raylib.SetWindowState) |**flags** |Set window configuration state using flags (FLAG_*). Not supported on web |
|[ClearWindowState](raylib.ClearWindowState) |**flags** |Clear window configuration state flags (FLAG_*). Not supported on web |
|[ToggleFullscreen](raylib.ToggleFullscreen) | |Toggle fullscreen mode |
|[ToggleBorderlessWindowed](raylib.ToggleBorderlessWindowed) | |Toggle borderless windowed mode. Not supported on web |
|[MaximizeWindow](raylib.MaximizeWindow) | |Set window state: maximized, if resizable. Not supported on web |
|[MinimizeWindow](raylib.MinimizeWindow) | |Set window state: minimized. Not supported on web |
|[RestoreWindow](raylib.RestoreWindow) | |Restore window from being minimized/maximized. Not supported on web |
|[SetWindowPosition](raylib.SetWindowPosition) |**x**, **y** |Set window position on screen (windowed mode). Not supported on web |
|[SetWindowMonitor](raylib.SetWindowMonitor) |**monitor** |Set monitor for the current window. Not supported on web |
|[SetWindowMinSize](raylib.SetWindowMinSize) |**width**, **height** |Set window minimum dimensions (for FLAG_WINDOW_RESIZABLE). Not supported on web |
|[SetWindowMaxSize](raylib.SetWindowMaxSize) |**width**, **height** |Set window maximum dimensions (for FLAG_WINDOW_RESIZABLE). Not supported on web |
|[SetWindowSize](raylib.SetWindowSize) |**width**, **height** |Set window dimensions. Not supported on web |
|[SetWindowOpacity](raylib.SetWindowOpacity) |**opacity** |Set window opacity, from 0.0 to 1.0. Not supported on web |
|[SetWindowFocused](raylib.SetWindowFocused) | |Set window focused. Not supported on web |
|[GetWindowHandle](raylib.GetWindowHandle) | |Get native window handle, as a number (for display/identification only). Not supported on web |
|[GetMonitorCount](raylib.GetMonitorCount) | |Get number of monitors. Not supported on web |
|[GetCurrentMonitor](raylib.GetCurrentMonitor) | |Get current monitor where window is placed. Not supported on web |
|[GetMonitorPosition](raylib.GetMonitorPosition) |**monitor**=0 |Get selected monitor position, as a map with x and y. Not supported on web |
|[GetMonitorWidth](raylib.GetMonitorWidth) |**monitor**=0 |Get selected monitor's current video mode width. Not supported on web |
|[GetMonitorHeight](raylib.GetMonitorHeight) |**monitor**=0 |Get selected monitor's current video mode height. Not supported on web |
|[GetMonitorPhysicalWidth](raylib.GetMonitorPhysicalWidth) |**monitor**=0 |Get selected monitor physical width in millimetres. Not supported on web |
|[GetMonitorPhysicalHeight](raylib.GetMonitorPhysicalHeight) |**monitor**=0 |Get selected monitor physical height in millimetres. Not supported on web |
|[GetMonitorRefreshRate](raylib.GetMonitorRefreshRate) |**monitor**=0 |Get selected monitor refresh rate. Not supported on web |
|[GetMonitorName](raylib.GetMonitorName) |**monitor**=0 |Get the human-readable name of a monitor ("" on web) |
|[GetWindowPosition](raylib.GetWindowPosition) | |Get window position on monitor, as a map with x and y. Not supported on web |
|[GetWindowScaleDPI](raylib.GetWindowScaleDPI) | |Get window scale DPI factor for current monitor, as a map with x and y. Not supported on web |
|[IsWindowFocused](raylib.IsWindowFocused) | |Check if window has the focus |
|[IsWindowReady](raylib.IsWindowReady) | |Check if window has been initialized successfully |
|[GetMouseWheelMoveV](raylib.GetMouseWheelMoveV) | |Get mouse wheel movement X/Y, as a map with x and y |
|[SetMousePosition](raylib.SetMousePosition) |**x**, **y** |Set mouse position XY |
|[SetMouseOffset](raylib.SetMouseOffset) |**offsetX**, **offsetY** |Set mouse offset (useful when rendering to different size targets) |
|[SetMouseScale](raylib.SetMouseScale) |**scaleX**, **scaleY** |Set mouse scaling (useful when rendering to different size targets) |
|[EnableCursor](raylib.EnableCursor) | |Enable cursor (unlock cursor) |
|[DisableCursor](raylib.DisableCursor) | |Disable cursor (lock cursor) |
|[GetTouchX](raylib.GetTouchX) | |Get touch position X for touch point 0 (relative to screen size) |
|[GetTouchY](raylib.GetTouchY) | |Get touch position Y for touch point 0 (relative to screen size) |
|[GetTouchPosition](raylib.GetTouchPosition) |**index**=0 |Get touch position for a touch point index (relative to screen size), as a map with x and y |
|[GetTouchPointId](raylib.GetTouchPointId) |**index**=0 |Get touch point identifier for provided index |
|[GetTouchPointCount](raylib.GetTouchPointCount) | |Get number of touch points |
|[SetGesturesEnabled](raylib.SetGesturesEnabled) |**flags** |Enable only desired gestures to be detected |
|[IsGestureDetected](raylib.IsGestureDetected) |**gesture** |Check if a gesture (GESTURE_* constant) has been detected |
|[GetGestureDetected](raylib.GetGestureDetected) | |Get latest detected gesture (a GESTURE_* constant) |
|[GetGestureHoldDuration](raylib.GetGestureHoldDuration) | |Get gesture hold time in seconds |
|[GetGestureDragVector](raylib.GetGestureDragVector) | |Get drag vector (from initial touch point to current), as a map with x and y |
|[GetGestureDragAngle](raylib.GetGestureDragAngle) | |Get drag angle in degrees (horizontal-right is 0, counterclockwise) |
|[GetGesturePinchVector](raylib.GetGesturePinchVector) | |Get the vector between two pinch points, as a map with x and y |
|[GetGesturePinchAngle](raylib.GetGesturePinchAngle) | |Get angle between two pinch points, in degrees (horizontal-right is 0, counterclockwise) |
|[BeginMode2D](raylib.BeginMode2D) |**camera** |Begin 2D mode with a custom camera: a map with offsetX, offsetY, targetX, targetY, rotation (default 0) and zoom (default 1) |
|[EndMode2D](raylib.EndMode2D) | |End 2D mode with custom camera |
|[GetCameraMatrix2D](raylib.GetCameraMatrix2D) |**camera** |Get 2D camera transform matrix (camera map as for BeginMode2D) |
|[GetWorldToScreen2D](raylib.GetWorldToScreen2D) |**position**, **camera** |Get screen space position for a 2D camera world space position, as a map with x and y |
|[GetScreenToWorld2D](raylib.GetScreenToWorld2D) |**position**, **camera** |Get world space position for a 2D camera screen space position, as a map with x and y |
|[BeginBlendMode](raylib.BeginBlendMode) |**mode** |Begin blending mode (a BLEND_* constant: alpha, additive, multiplied, subtract, custom...) |
|[EndBlendMode](raylib.EndBlendMode) | |End blending mode (reset to default: alpha blending) |
|[BeginScissorMode](raylib.BeginScissorMode) |**x**, **y**, **width**, **height** |Begin scissor mode (define screen area for following drawing); x and y are the upper-left corner |
|[EndScissorMode](raylib.EndScissorMode) | |End scissor mode |
|[BeginVrStereoMode](raylib.BeginVrStereoMode) |**config** |Begin VR drawing configuration. Not supported on web |
|[EndVrStereoMode](raylib.EndVrStereoMode) | |End VR drawing process (and desktop mirror). Not supported on web |
|[LoadVrStereoConfig](raylib.LoadVrStereoConfig) |**device** |Load VR stereo config for VR simulator device parameters (a VrDeviceInfo map). Not supported on web |
|[UnloadVrStereoConfig](raylib.UnloadVrStereoConfig) |**config** |Unload VR stereo config properties. Not supported on web |
|[OpenURL](raylib.OpenURL) |**url** |Open a URL in the default browser. Refused (does nothing) once sandboxed |
|[SetClipboardText](raylib.SetClipboardText) |**text** |Set clipboard text content |
|[GetClipboardText](raylib.GetClipboardText) | |Get the clipboard's text content, or null if it holds no text |
|[EnableEventWaiting](raylib.EnableEventWaiting) | |Enable waiting for events on EndDrawing(), no automatic event polling. Not supported on web |
|[DisableEventWaiting](raylib.DisableEventWaiting) | |Disable waiting for events on EndDrawing(), automatic events polling. Not supported on web |
|[GetClipboardImage](raylib.GetClipboardImage) | |Get clipboard image (desktop only) |
|[IsFileExtension](raylib.IsFileExtension) |**fileName**, **ext** |Check file extension, including the dot (e.g. ".png"); ext may list several, like ".png;.jpg" |
|[TakeScreenshot](raylib.TakeScreenshot) |**fileName** |Take a screenshot of current screen and save it to a file; the file format depends on the fileName extension (e.g. .png) |
|[SetConfigFlags](raylib.SetConfigFlags) |**flags** |Set up window configuration flags (FLAG_*). Call this before InitWindow, since it sets up flags for the window creation process; to change window states after creation, use SetWindowState() |
|[EncodeDataBase64](raylib.EncodeDataBase64) |**data**, **dataSize** |Encode data (a string or RawData) to a Base64 string. If dataSize > 0, only that many bytes are encoded |
|[WaitTime](raylib.WaitTime) |**seconds**=1.0 |Wait for some time in seconds (default 1), halting program execution |
|[SwapScreenBuffer](raylib.SwapScreenBuffer) | |Swap back buffer with front buffer (screen drawing). Not supported on web |
|[PollInputEvents](raylib.PollInputEvents) | |Register all input events. Not supported on web |
|[LoadFileText](raylib.LoadFileText) |**fileName** |Load text data from file as a string, or null if it can't be read |
|[LoadFileData](raylib.LoadFileData) |**fileName** |Load a file's contents as a RawData, or null if it can't be read |
|[UnloadFileData](raylib.UnloadFileData) |**data** |Release the buffer of a RawData from LoadFileData(), leaving it empty. Not needed: the RawData is freed automatically. Not supported on web |
|[SaveFileData](raylib.SaveFileData) |**fileName**, **data**, **dataSize**=0 |Save data (RawData, string, or list of byte values) to file; if dataSize > 0, only that many bytes are written. Returns true on success. Not supported on web |
|[ExportDataAsCode](raylib.ExportDataAsCode) |**data**, **dataSize**, **fileName** |Export data (RawData, string, or list of byte values) to code (.h); if dataSize > 0, only that many bytes are exported. Returns true on success. Not supported on web |
|[UnloadFileText](raylib.UnloadFileText) |**text** |Does nothing; LoadFileText() returns an ordinary string, which needs no unloading |
|[SaveFileText](raylib.SaveFileText) |**fileName**, **text** |Save text data to file (write). Returns true on success. Not supported on web |
|[SetLoadFileDataCallback](raylib.SetLoadFileDataCallback) |**callback**=null |Set custom file binary data loader: a function(fileName) that returns the file's data (RawData, string, or list of byte values), or null to clear. Refused once sandboxed; not supported on web |
|[SetSaveFileDataCallback](raylib.SetSaveFileDataCallback) |**callback**=null |Set custom file binary data saver: a function(fileName, data, dataSize), where data is a RawData, that returns true on success; or null to clear. Refused once sandboxed; not supported on web |
|[SetLoadFileTextCallback](raylib.SetLoadFileTextCallback) |**callback**=null |Set custom file text data loader: a function(fileName) that returns the text as a string, or null to clear. Refused once sandboxed; not supported on web |
|[SetSaveFileTextCallback](raylib.SetSaveFileTextCallback) |**callback**=null |Set custom file text data saver: a function(fileName, text) that returns true on success; or null to clear. Refused once sandboxed; not supported on web |
|[FileRename](raylib.FileRename) |**fileName**, **fileRename** |Rename file (if it exists); returns 0 on success. Not supported on web |
|[FileRemove](raylib.FileRemove) |**fileName** |Remove file (if it exists); returns 0 on success. Not supported on web |
|[FileCopy](raylib.FileCopy) |**srcPath**, **dstPath** |Copy file from one path to another; returns 0 on success. If the destination path does not exist, it is created. Not supported on web |
|[FileMove](raylib.FileMove) |**srcPath**, **dstPath** |Move file from one directory to another; returns 0 on success. If destination directories do not exist, they are created. Not supported on web |
|[FileTextReplace](raylib.FileTextReplace) |**fileName**, **search**, **replacement** |Replace text in an existing file; returns 0 on success. Not supported on web |
|[FileTextFindIndex](raylib.FileTextFindIndex) |**fileName**, **search** |Find text index position in an existing file, or -1 if not found. Not supported on web |
|[FileExists](raylib.FileExists) |**fileName** |Check if the file exists |
|[DirectoryExists](raylib.DirectoryExists) |**dirPath** |Check if directory path exists |
|[GetFileLength](raylib.GetFileLength) |**fileName** |Get file length in bytes. Not supported on web |
|[GetFileModTime](raylib.GetFileModTime) |**fileName** |Get file modification time (last write time), in seconds since the Unix epoch. Not supported on web |
|[GetFileExtension](raylib.GetFileExtension) |**fileName** |Get the extension of a file name, including the dot (e.g. ".png"), or "" if it has none |
|[GetFileName](raylib.GetFileName) |**filePath** |Get the file name at the end of a path |
|[GetFileNameWithoutExt](raylib.GetFileNameWithoutExt) |**filePath** |Get the file name at the end of a path, without its last extension |
|[GetDirectoryPath](raylib.GetDirectoryPath) |**filePath** |Get the directory part of a file path |
|[GetPrevDirectoryPath](raylib.GetPrevDirectoryPath) |**dirPath** |Get the parent of a directory path |
|[GetWorkingDirectory](raylib.GetWorkingDirectory) | |Get the current working directory ("" once sandboxed, and on web) |
|[GetApplicationDirectory](raylib.GetApplicationDirectory) | |Get the directory of the running application ("" once sandboxed, and on web) |
|[MakeDirectory](raylib.MakeDirectory) |**dirPath** |Create directories (including full path requested); returns 0 on success. Not supported on web |
|[ChangeDirectory](raylib.ChangeDirectory) |**dirPath** |Change working directory; returns 0 on success (nonzero on failure). Refused once sandboxed; not supported on web |
|[IsPathFile](raylib.IsPathFile) |**path** |Check if provided path points to a file. Not supported on web |
|[IsPathDirectory](raylib.IsPathDirectory) |**path** |Check if provided path points to an existing directory. Not supported on web |
|[IsPathAbsolute](raylib.IsPathAbsolute) |**path** |Check if provided path is an absolute path |
|[IsFileHidden](raylib.IsFileHidden) |**filePath** |Check if file path (file or directory) is hidden by OS. Not supported on web |
|[IsFileNameValid](raylib.IsFileNameValid) |**fileName** |Check if file name is valid for the platform/OS |
|[LoadDirectoryFiles](raylib.LoadDirectoryFiles) |**dirPath** |Get a list of the paths of files and directories in a directory (not recursive), with the directory path prepended. Returns an empty list on web |
|[LoadDirectoryFilesEx](raylib.LoadDirectoryFilesEx) |**basePath**, **filter**, **scanSubdirs**=0 |Get a list of file paths in a directory, filtered by extension (e.g. ".png;.jpg"), optionally scanning subdirectories. Use "*.*" to include all files and directories, "FILES*" for only files, or "DIRS*" for only directories. Returns an empty list once sandboxed, and on web |
|[UnloadDirectoryFiles](raylib.UnloadDirectoryFiles) |**files** |Does nothing; LoadDirectoryFiles/LoadDirectoryFilesEx return ordinary lists, which need no unloading |
|[IsFileDropped](raylib.IsFileDropped) | |Check if file has been dropped into window. Not supported on web |
|[LoadDroppedFiles](raylib.LoadDroppedFiles) | |Get a list of the paths of files dropped into the window. Returns an empty list once sandboxed, and on web |
|[UnloadDroppedFiles](raylib.UnloadDroppedFiles) |**files** |Does nothing; LoadDroppedFiles returns an ordinary list, which needs no unloading |
|[GetDirectoryFileCount](raylib.GetDirectoryFileCount) |**dirPath** |Get the number of files and directories in a directory (0 on web) |
|[GetDirectoryFileCountEx](raylib.GetDirectoryFileCountEx) |**basePath**, **filter**, **scanSubdirs**=0 |Count the files in a directory with the given extensions (e.g. ".png;.jpg"; include "DIR" to count directories too), optionally searching subdirectories. Returns 0 once sandboxed, and on web |
|[CompressData](raylib.CompressData) |**data**, **dataSize**=0 |Compress data with DEFLATE: a RawData, a string, or a list of byte values; dataSize, if given, uses only that many bytes. Returns a RawData, or null |
|[DecompressData](raylib.DecompressData) |**compData**, **compDataSize**=0 |Decompress DEFLATE data (as from CompressData): a RawData, a string, or a list of byte values; compDataSize, if given, uses only that many bytes. Returns a RawData, or null |
|[DecodeDataBase64](raylib.DecodeDataBase64) |**text** |Decode a Base64 string into a RawData, or null |
|[ComputeCRC32](raylib.ComputeCRC32) |**data**, **dataSize**=0 |Compute the CRC32 checksum of data: a RawData, a string, or a list of byte values; dataSize, if given, uses only that many bytes |
|[ComputeMD5](raylib.ComputeMD5) |**data**, **dataSize**=0 |Compute the MD5 hash of data (as for ComputeCRC32), as a list of four 32-bit integers |
|[ComputeSHA1](raylib.ComputeSHA1) |**data**, **dataSize**=0 |Compute the SHA-1 hash of data (as for ComputeCRC32), as a list of five 32-bit integers |
|[ComputeSHA256](raylib.ComputeSHA256) |**data**, **dataSize**=0 |Compute the SHA-256 hash of data (as for ComputeCRC32), as a list of eight 32-bit integers |
|[LoadAutomationEventList](raylib.LoadAutomationEventList) |**fileName**="" |Load automation events list from file, or pass no file name ("") for a new empty list (capacity MAX_AUTOMATION_EVENTS). Not supported on web |
|[UnloadAutomationEventList](raylib.UnloadAutomationEventList) |**list** |Unload automation events list, leaving it empty. Not supported on web |
|[ExportAutomationEventList](raylib.ExportAutomationEventList) |**list**, **fileName** |Export automation events list as text file; returns true on success. Not supported on web |
|[SetAutomationEventList](raylib.SetAutomationEventList) |**list**=null |Set up automation event list to record to (null to clear). Not supported on web |
|[SetAutomationEventBaseFrame](raylib.SetAutomationEventBaseFrame) |**frame** |Set automation event internal base frame to start recording. Not supported on web |
|[StartAutomationEventRecording](raylib.StartAutomationEventRecording) | |Start recording automation events (an automation event list must be set with SetAutomationEventList). Not supported on web |
|[StopAutomationEventRecording](raylib.StopAutomationEventRecording) | |Stop recording automation events. Not supported on web |
|[PlayAutomationEvent](raylib.PlayAutomationEvent) |**event** |Play a recorded automation event. Not supported on web |
|[SetRandomSeed](raylib.SetRandomSeed) |**seed** |Set the seed for the random number generator |
|[GetRandomValue](raylib.GetRandomValue) |**min**, **max** |Get a random value between min and max included |
|[LoadRandomSequence](raylib.LoadRandomSequence) |**count**, **min**, **max** |Get a list of count random integers between min and max (inclusive), with no values repeated |
|[UnloadRandomSequence](raylib.UnloadRandomSequence) |**sequence**=null |Does nothing; LoadRandomSequence returns an ordinary list, which needs no unloading |
|[SetTraceLogLevel](raylib.SetTraceLogLevel) |**logLevel** |Set the lowest level of raylib log message to print: LOG_ALL, LOG_TRACE, LOG_DEBUG, LOG_INFO (the default), LOG_WARNING, LOG_ERROR, LOG_FATAL or LOG_NONE |
|[SetTraceLogCallback](raylib.SetTraceLogCallback) |**callback**=null |Set custom trace log handler: a function(logLevel, text), or null to restore default logging. Refused once sandboxed, and an earlier handler stops receiving messages then; not supported on web |
|[TraceLog](raylib.TraceLog) |**logLevel**, **text** |Log a message at the given level (LOG_INFO, LOG_WARNING, LOG_ERROR, LOG_DEBUG...) |

