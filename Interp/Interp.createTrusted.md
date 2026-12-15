create the trusted interpreter: at most one per process, before the sandbox latch only.  It runs `source` with empty globals, unrestricted by the sandbox, and draws each frame just before it is presented.  Talk to it with post and takeMessages

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|source | "" | |
|sourceName | "" | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

