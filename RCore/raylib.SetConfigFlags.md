Set up window configuration flags (FLAG_*). Call this before InitWindow, since it sets up flags for the window creation process; to change window states after creation, use SetWindowState()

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
