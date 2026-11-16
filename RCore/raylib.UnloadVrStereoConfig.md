Unload VR stereo config properties. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|config |  | |

## Return value

None.

## Notes

## Example

```miniscript
device = {"lensSeperationDistance": 0.07, "interpupillaryDistance": 0.07,
          "lensDistortionValues": [1, 0.22, 0.24, 0], "chromaAbCorrection": [0.996, -0.004, 1.014, 0]}
config = raylib.LoadVrStereoConfig(device)
raylib.UnloadVrStereoConfig config
```
