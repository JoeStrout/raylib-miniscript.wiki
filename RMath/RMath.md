## RMath

|Name | Parameters | Purpose |
|-----|------------|---------|
|[Clamp](raylib.Clamp) |**value**=0, **min**=0, **max**=1 |Clamp float value |
|[Lerp](raylib.Lerp) |**start**=0, **end**=1, **amount**=0 |Calculate linear interpolation between two floats |
|[Normalize](raylib.Normalize) |**value**=0, **start**=0, **end**=1 |Normalize input value within input range |
|[Remap](raylib.Remap) |**value**=0, **inputStart**=0, **inputEnd**=1, **outputStart**=0, **outputEnd**=1 |Remap input value within input range to output range |
|[Wrap](raylib.Wrap) |**value**=0, **min**=0, **max**=1 |Wrap input value from min to max |
|[FloatEquals](raylib.FloatEquals) |**x**=0, **y**=0 |Check whether two given floats are almost equal |
|[Vector2Zero](raylib.Vector2Zero) | |Vector with components value 0.0f |
|[Vector2One](raylib.Vector2One) | |Vector with components value 1.0f |
|[Vector2Add](raylib.Vector2Add) |**v1**=[0, 0], **v2**=[0, 0] |Add two vectors (v1 + v2) |
|[Vector2AddValue](raylib.Vector2AddValue) |**v**=[0, 0], **add**=0 |Add vector and float value |
|[Vector2Subtract](raylib.Vector2Subtract) |**v1**=[0, 0], **v2**=[0, 0] |Subtract two vectors (v1 - v2) |
|[Vector2SubtractValue](raylib.Vector2SubtractValue) |**v**=[0, 0], **sub**=0 |Subtract vector by float value |
|[Vector2Length](raylib.Vector2Length) |**v**=[0, 0] |Calculate vector length |
|[Vector2LengthSqr](raylib.Vector2LengthSqr) |**v**=[0, 0] |Calculate vector square length |
|[Vector2DotProduct](raylib.Vector2DotProduct) |**v1**=[0, 0], **v2**=[0, 0] |Calculate two vectors dot product |
|[Vector2CrossProduct](raylib.Vector2CrossProduct) |**v1**=[0, 0], **v2**=[0, 0] |Calculate two vectors cross product |
|[Vector2Distance](raylib.Vector2Distance) |**v1**=[0, 0], **v2**=[0, 0] |Calculate distance between two vectors |
|[Vector2DistanceSqr](raylib.Vector2DistanceSqr) |**v1**=[0, 0], **v2**=[0, 0] |Calculate square distance between two vectors |
|[Vector2Angle](raylib.Vector2Angle) |**v1**=[0, 0], **v2**=[0, 0] |Calculate the signed angle from v1 to v2, relative to the origin (0, 0) NOTE: Coordinate system convention: positive X right, positive Y down positive angles appear clockwise, and negative angles appear counterclockwise |
|[Vector2LineAngle](raylib.Vector2LineAngle) |**start**=[0, 0], **end**=[0, 0] |Calculate angle defined by a two vectors line NOTE: Parameters need to be normalized Current implementation should be aligned with glm::angle |
|[Vector2Scale](raylib.Vector2Scale) |**v**=[0, 0], **scale**=1 |Scale vector (multiply by value) |
|[Vector2Multiply](raylib.Vector2Multiply) |**v1**=[0, 0], **v2**=[0, 0] |Multiply vector by vector |
|[Vector2Negate](raylib.Vector2Negate) |**v**=[0, 0] |Negate vector |
|[Vector2Divide](raylib.Vector2Divide) |**v1**=[0, 0], **v2**=[0, 0] |Divide vector by vector |
|[Vector2Normalize](raylib.Vector2Normalize) |**v**=[0, 0] |Normalize provided vector |
|[Vector2Transform](raylib.Vector2Transform) |**v**=[0, 0], **mat**=MatrixIdentity |Transforms a Vector2 by a given Matrix |
|[Vector2Lerp](raylib.Vector2Lerp) |**v1**=[0, 0], **v2**=[0, 0], **amount**=0 |Calculate linear interpolation between two vectors |
|[Vector2Reflect](raylib.Vector2Reflect) |**v**=[0, 0], **normal**=[0, 1] |Calculate reflected vector to normal |
|[Vector2Min](raylib.Vector2Min) |**v1**=[0, 0], **v2**=[0, 0] |Get min value for each pair of components |
|[Vector2Max](raylib.Vector2Max) |**v1**=[0, 0], **v2**=[0, 0] |Get max value for each pair of components |
|[Vector2Rotate](raylib.Vector2Rotate) |**v**=[0, 0], **angle**=0 |Rotate vector by angle |
|[Vector2MoveTowards](raylib.Vector2MoveTowards) |**v**=[0, 0], **target**=[0, 0], **maxDistance**=0 |Move Vector towards target |
|[Vector2Invert](raylib.Vector2Invert) |**v**=[0, 0] |Invert the given vector |
|[Vector2Clamp](raylib.Vector2Clamp) |**v**=[0, 0], **min**=[-1, -1], **max**=[1, 1] |Clamp the components of the vector between min and max values specified by the given vectors |
|[Vector2ClampValue](raylib.Vector2ClampValue) |**v**=[0, 0], **min**=0, **max**=1 |Clamp the magnitude of the vector between two min and max values |
|[Vector2Equals](raylib.Vector2Equals) |**p**=[0, 0], **q**=[0, 0] |Check whether two given vectors are almost equal |
|[Vector2Refract](raylib.Vector2Refract) |**v**=[0, 0], **n**=[0, 1], **r**=1 |Compute the direction of a refracted ray v: normalized direction of the incoming ray n: normalized normal vector of the interface of two optical media r: ratio of the refractive index of the medium from where the ray comes to the refractive index of the medium on the other side of the surface |
|[Vector3Zero](raylib.Vector3Zero) | |Vector with components value 0.0f |
|[Vector3One](raylib.Vector3One) | |Vector with components value 1.0f |
|[Vector3Add](raylib.Vector3Add) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Add two vectors |
|[Vector3AddValue](raylib.Vector3AddValue) |**v**=[0, 0, 0], **add**=0 |Add vector and float value |
|[Vector3Subtract](raylib.Vector3Subtract) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Subtract two vectors |
|[Vector3SubtractValue](raylib.Vector3SubtractValue) |**v**=[0, 0, 0], **sub**=0 |Subtract vector by float value |
|[Vector3Scale](raylib.Vector3Scale) |**v**=[0, 0, 0], **scalar**=1 |Multiply vector by scalar |
|[Vector3Multiply](raylib.Vector3Multiply) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Multiply vector by vector |
|[Vector3CrossProduct](raylib.Vector3CrossProduct) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate two vectors cross product |
|[Vector3Perpendicular](raylib.Vector3Perpendicular) |**v**=[0, 0, 0] |Calculate one vector perpendicular vector |
|[Vector3Length](raylib.Vector3Length) |**v**=[0, 0, 0] |Calculate vector length |
|[Vector3LengthSqr](raylib.Vector3LengthSqr) |**v**=[0, 0, 0] |Calculate vector square length |
|[Vector3DotProduct](raylib.Vector3DotProduct) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate two vectors dot product |
|[Vector3Distance](raylib.Vector3Distance) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate distance between two vectors |
|[Vector3DistanceSqr](raylib.Vector3DistanceSqr) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate square distance between two vectors |
|[Vector3Angle](raylib.Vector3Angle) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Calculate angle between two vectors |
|[Vector3Negate](raylib.Vector3Negate) |**v**=[0, 0, 0] |Negate provided vector (invert direction) |
|[Vector3Divide](raylib.Vector3Divide) |**v1**=[0, 0, 0], **v2**=[1, 1, 1] |Divide vector by vector |
|[Vector3Normalize](raylib.Vector3Normalize) |**v**=[0, 0, 0] |Normalize provided vector |
|[Vector3Project](raylib.Vector3Project) |**v1**=[0, 0, 0], **v2**=[0, 1, 0] | |
|[Vector3Reject](raylib.Vector3Reject) |**v1**=[0, 0, 0], **v2**=[0, 1, 0] | |
|[Vector3OrthoNormalize](raylib.Vector3OrthoNormalize) |**v1**=[1, 0, 0], **v2**=[0, 1, 0] |Orthonormalize provided vectors Makes vectors normalized and orthogonal to each other Gram-Schmidt function implementation |
|[Vector3Transform](raylib.Vector3Transform) |**v**=[0, 0, 0], **mat**=MatrixIdentity |Transforms a Vector3 by a given Matrix |
|[Vector3RotateByQuaternion](raylib.Vector3RotateByQuaternion) |**v**=[0, 0, 0], **q**=QuaternionIdentity |Transform a vector by quaternion rotation |
|[Vector3RotateByAxisAngle](raylib.Vector3RotateByAxisAngle) |**v**=[0, 0, 0], **axis**=[0, 1, 0], **angle**=0 |Rotates a vector around an axis |
|[Vector3MoveTowards](raylib.Vector3MoveTowards) |**v**=[0, 0, 0], **target**=[0, 0, 0], **maxDistance**=0 |Move Vector towards target |
|[Vector3Lerp](raylib.Vector3Lerp) |**v1**=[0, 0, 0], **v2**=[0, 0, 0], **amount**=0 |Calculate linear interpolation between two vectors |
|[Vector3CubicHermite](raylib.Vector3CubicHermite) |**v1**=[0, 0, 0], **tangent1**=[0, 0, 0], **v2**=[0, 0, 0], **tangent2**=[0, 0, 0], **amount**=0 |Calculate cubic hermite interpolation between two vectors and their tangents as described in the GLTF 2.0 specification: https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#interpolation-cubic |
|[Vector3Reflect](raylib.Vector3Reflect) |**v**=[0, 0, 0], **normal**=[0, 1, 0] |Calculate reflected vector to normal |
|[Vector3Min](raylib.Vector3Min) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Get min value for each pair of components |
|[Vector3Max](raylib.Vector3Max) |**v1**=[0, 0, 0], **v2**=[0, 0, 0] |Get max value for each pair of components |
|[Vector3Barycenter](raylib.Vector3Barycenter) |**p**=[0, 0, 0], **a**=[0, 0, 0], **b**=[0, 0, 0], **c**=[0, 0, 0] |Compute barycenter coordinates (u, v, w) for point p with respect to triangle (a, b, c) NOTE: Assumes P is on the plane of the triangle |
|[Vector3Unproject](raylib.Vector3Unproject) |**source**=[0, 0, 0], **projection**=MatrixIdentity, **view**=MatrixIdentity |Projects a Vector3 from screen space into object space NOTE: Self-contained function, no other raymath functions are called |
|[Vector3ToFloatV](raylib.Vector3ToFloatV) |**v**=[0, 0, 0] |Get Vector3 as float array |
|[Vector3Invert](raylib.Vector3Invert) |**v**=[0, 0, 0] |Invert the given vector |
|[Vector3Clamp](raylib.Vector3Clamp) |**v**=[0, 0, 0], **min**=[-1, -1, -1], **max**=[1, 1, 1] |Clamp the components of the vector between min and max values specified by the given vectors |
|[Vector3ClampValue](raylib.Vector3ClampValue) |**v**=[0, 0, 0], **min**=0, **max**=1 |Clamp the magnitude of the vector between two values |
|[Vector3Equals](raylib.Vector3Equals) |**p**=[0, 0, 0], **q**=[0, 0, 0] |Check whether two given vectors are almost equal |
|[Vector3Refract](raylib.Vector3Refract) |**v**=[0, 0, 0], **n**=[0, 1, 0], **r**=1 |Compute the direction of a refracted ray v: normalized direction of the incoming ray n: normalized normal vector of the interface of two optical media r: ratio of the refractive index of the medium from where the ray comes to the refractive index of the medium on the other side of the surface |
|[Vector4Zero](raylib.Vector4Zero) | |Get  vector zero |
|[Vector4One](raylib.Vector4One) | |Get vector one |
|[Vector4Add](raylib.Vector4Add) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Add two vectors |
|[Vector4AddValue](raylib.Vector4AddValue) |**v**=[0, 0, 0, 0], **add**=0 |Add value to vector components |
|[Vector4Subtract](raylib.Vector4Subtract) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Substract vectors |
|[Vector4SubtractValue](raylib.Vector4SubtractValue) |**v**=[0, 0, 0, 0], **sub**=0 |Substract value from vector components |
|[Vector4Length](raylib.Vector4Length) |**v**=[0, 0, 0, 0] |Vector length |
|[Vector4LengthSqr](raylib.Vector4LengthSqr) |**v**=[0, 0, 0, 0] |Vector square length |
|[Vector4DotProduct](raylib.Vector4DotProduct) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Vectors dot product |
|[Vector4Distance](raylib.Vector4Distance) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Calculate distance between two vectors |
|[Vector4DistanceSqr](raylib.Vector4DistanceSqr) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Calculate square distance between two vectors |
|[Vector4Scale](raylib.Vector4Scale) |**v**=[0, 0, 0, 0], **scale**=1 |Scale vector components by value (multiply) |
|[Vector4Multiply](raylib.Vector4Multiply) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Multiply vector by vector |
|[Vector4Negate](raylib.Vector4Negate) |**v**=[0, 0, 0, 0] |Negate vector |
|[Vector4Divide](raylib.Vector4Divide) |**v1**=[0, 0, 0, 0], **v2**=[1, 1, 1, 1] |Divide vector by vector |
|[Vector4Normalize](raylib.Vector4Normalize) |**v**=[0, 0, 0, 0] |Normalize provided vector |
|[Vector4Min](raylib.Vector4Min) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Get min value for each pair of components |
|[Vector4Max](raylib.Vector4Max) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0] |Get max value for each pair of components |
|[Vector4Lerp](raylib.Vector4Lerp) |**v1**=[0, 0, 0, 0], **v2**=[0, 0, 0, 0], **amount**=0 |Calculate linear interpolation between two vectors |
|[Vector4MoveTowards](raylib.Vector4MoveTowards) |**v**=[0, 0, 0, 0], **target**=[0, 0, 0, 0], **maxDistance**=0 |Move Vector towards target |
|[Vector4Invert](raylib.Vector4Invert) |**v**=[1, 1, 1, 1] |Invert the given vector |
|[Vector4Equals](raylib.Vector4Equals) |**p**=[0, 0, 0, 0], **q**=[0, 0, 0, 0] |Check whether two given vectors are almost equal |
|[MatrixDeterminant](raylib.MatrixDeterminant) |**mat**=MatrixIdentity |Compute matrix determinant |
|[MatrixTrace](raylib.MatrixTrace) |**mat**=MatrixIdentity |Get the trace of the matrix (sum of the values along the diagonal) |
|[MatrixTranspose](raylib.MatrixTranspose) |**mat**=MatrixIdentity |Transposes provided matrix |
|[MatrixInvert](raylib.MatrixInvert) |**mat**=MatrixIdentity |Invert provided matrix |
|[MatrixIdentity](raylib.MatrixIdentity) | |Get identity matrix |
|[MatrixAdd](raylib.MatrixAdd) |**left**=MatrixIdentity, **right**=MatrixIdentity |Add two matrices |
|[MatrixSubtract](raylib.MatrixSubtract) |**left**=MatrixIdentity, **right**=MatrixIdentity |Subtract two matrices (left - right) |
|[MatrixMultiply](raylib.MatrixMultiply) |**left**=MatrixIdentity, **right**=MatrixIdentity |Get two matrix multiplication NOTE: When multiplying matrices... the order matters! |
|[MatrixMultiplyValue](raylib.MatrixMultiplyValue) |**left**=MatrixIdentity, **value**=1 |Multiply matrix components by value |
|[MatrixTranslate](raylib.MatrixTranslate) |**x**=0, **y**=0, **z**=0 |Get translation matrix |
|[MatrixRotate](raylib.MatrixRotate) |**axis**=[0, 1, 0], **angle**=0 |Create rotation matrix from axis and angle NOTE: Angle should be provided in radians |
|[MatrixRotateX](raylib.MatrixRotateX) |**angle**=0 |Get x-rotation matrix NOTE: Angle must be provided in radians |
|[MatrixRotateY](raylib.MatrixRotateY) |**angle**=0 |Get y-rotation matrix NOTE: Angle must be provided in radians |
|[MatrixRotateZ](raylib.MatrixRotateZ) |**angle**=0 |Get z-rotation matrix NOTE: Angle must be provided in radians |
|[MatrixRotateXYZ](raylib.MatrixRotateXYZ) |**angle**=[0, 0, 0] |Get xyz-rotation matrix NOTE: Angle must be provided in radians |
|[MatrixRotateZYX](raylib.MatrixRotateZYX) |**angle**=[0, 0, 0] |Get zyx-rotation matrix NOTE: Angle must be provided in radians |
|[MatrixScale](raylib.MatrixScale) |**x**=1, **y**=1, **z**=1 |Get scaling matrix |
|[MatrixFrustum](raylib.MatrixFrustum) |**left**=-1, **right**=1, **bottom**=-1, **top**=1, **nearPlane**=0.01, **farPlane**=1000 |Get perspective projection matrix |
|[MatrixPerspective](raylib.MatrixPerspective) |**fovY**=45.0 * DEG2RAD, **aspect**=1, **nearPlane**=0.01, **farPlane**=1000 |Get perspective projection matrix NOTE: Fovy angle must be provided in radians |
|[MatrixOrtho](raylib.MatrixOrtho) |**left**=-1, **right**=1, **bottom**=-1, **top**=1, **nearPlane**=0.01, **farPlane**=1000 |Get orthographic projection matrix |
|[MatrixLookAt](raylib.MatrixLookAt) |**eye**=[0, 0, 1], **target**=[0, 0, 0], **up**=[0, 1, 0] |Get camera look-at matrix (view matrix) |
|[MatrixToFloatV](raylib.MatrixToFloatV) |**mat**=MatrixIdentity |Get float array of matrix data |
|[MatrixCompose](raylib.MatrixCompose) |**translation**=[0, 0, 0], **rotation**=QuaternionIdentity, **scale**=[1, 1, 1] |Compose a transformation matrix from rotational, translational and scaling components TODO: This function is not following raymath conventions defined in header: NOT self-contained |
|[MatrixDecompose](raylib.MatrixDecompose) |**mat**=MatrixIdentity |Decompose a transformation matrix into its rotational, translational and scaling components and remove shear TODO: This function is not following raymath conventions defined in header: NOT self-contained |
|[QuaternionAdd](raylib.QuaternionAdd) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Add two quaternions |
|[QuaternionAddValue](raylib.QuaternionAddValue) |**q**=QuaternionIdentity, **add**=0 |Add quaternion and float value |
|[QuaternionSubtract](raylib.QuaternionSubtract) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Subtract two quaternions |
|[QuaternionSubtractValue](raylib.QuaternionSubtractValue) |**q**=QuaternionIdentity, **sub**=0 |Subtract quaternion and float value |
|[QuaternionIdentity](raylib.QuaternionIdentity) | |Get identity quaternion |
|[QuaternionLength](raylib.QuaternionLength) |**q**=QuaternionIdentity |Computes the length of a quaternion |
|[QuaternionNormalize](raylib.QuaternionNormalize) |**q**=QuaternionIdentity |Normalize provided quaternion |
|[QuaternionInvert](raylib.QuaternionInvert) |**q**=QuaternionIdentity |Invert provided quaternion |
|[QuaternionMultiply](raylib.QuaternionMultiply) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Calculate two quaternion multiplication |
|[QuaternionScale](raylib.QuaternionScale) |**q**=QuaternionIdentity, **mul**=1 |Scale quaternion by float value |
|[QuaternionDivide](raylib.QuaternionDivide) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity |Divide two quaternions |
|[QuaternionLerp](raylib.QuaternionLerp) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity, **amount**=0 |Calculate linear interpolation between two quaternions |
|[QuaternionNlerp](raylib.QuaternionNlerp) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity, **amount**=0 |Calculate slerp-optimized interpolation between two quaternions |
|[QuaternionSlerp](raylib.QuaternionSlerp) |**q1**=QuaternionIdentity, **q2**=QuaternionIdentity, **amount**=0 |Calculates spherical linear interpolation between two quaternions |
|[QuaternionCubicHermiteSpline](raylib.QuaternionCubicHermiteSpline) |**q1**=QuaternionIdentity, **outTangent1**=QuaternionIdentity, **q2**=QuaternionIdentity, **inTangent2**=QuaternionIdentity, **t**=0 |Calculate quaternion cubic spline interpolation using Cubic Hermite Spline algorithm as described in the GLTF 2.0 specification: https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#interpolation-cubic |
|[QuaternionFromVector3ToVector3](raylib.QuaternionFromVector3ToVector3) |**from**=[1, 0, 0], **to**=[0, 1, 0] |Calculate quaternion based on the rotation from one vector to another |
|[QuaternionFromMatrix](raylib.QuaternionFromMatrix) |**mat**=MatrixIdentity |Get a quaternion for a given rotation matrix |
|[QuaternionToMatrix](raylib.QuaternionToMatrix) |**q**=QuaternionIdentity |Get a matrix for a given quaternion |
|[QuaternionFromAxisAngle](raylib.QuaternionFromAxisAngle) |**axis**=[0, 1, 0], **angle**=0 |Get rotation quaternion for an angle and axis NOTE: Angle must be provided in radians |
|[QuaternionToAxisAngle](raylib.QuaternionToAxisAngle) |**q**=QuaternionIdentity |Get the rotation angle and axis for a given quaternion |
|[QuaternionFromEuler](raylib.QuaternionFromEuler) |**pitch**=0, **yaw**=0, **roll**=0 |Get the quaternion equivalent to Euler angles NOTE: Rotation order is ZYX |
|[QuaternionToEuler](raylib.QuaternionToEuler) |**q**=QuaternionIdentity |Get the Euler angles equivalent to quaternion (roll, pitch, yaw) NOTE: Angles are returned in a Vector3 struct in radians |
|[QuaternionTransform](raylib.QuaternionTransform) |**q**=QuaternionIdentity, **mat**=MatrixIdentity |Transform a quaternion given a transformation matrix |
|[QuaternionEquals](raylib.QuaternionEquals) |**p**=QuaternionIdentity, **q**=QuaternionIdentity |Check whether two given quaternions are almost equal |

