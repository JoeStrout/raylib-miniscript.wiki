Set window maximum dimensions (for FLAG_WINDOW_RESIZABLE). Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width |  | |
|height |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetConfigFlags raylib.FLAG_WINDOW_RESIZABLE
raylib.InitWindow 800, 600, "My Game"
raylib.SetWindowMaxSize 1920, 1080
```
