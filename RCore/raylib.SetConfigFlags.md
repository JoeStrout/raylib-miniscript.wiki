Set up window configuration flags (view FLAGS) NOTE: This function is expected to be called before window creation, because it sets up some flags for the window creation process To configure window states after creation, use SetWindowState()

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|flags |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Must be called before InitWindow
raylib.SetConfigFlags raylib.FLAG_WINDOW_RESIZABLE
raylib.InitWindow 800, 600, "Resizable Window"
```
