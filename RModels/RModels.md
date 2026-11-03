## RModels

|Name | Parameters | Purpose |
|-----|------------|---------|
|[DrawLine3D](raylib.DrawLine3D) |**startPos**, **endPos**, **color**=WHITE |Draw a line in 3D world space |
|[DrawPoint3D](raylib.DrawPoint3D) |**position**, **color**=WHITE |Draw a point in 3D space, actually a small line WARNING: OpenGL ES 2.0 does not support point mode drawing |
|[DrawCircle3D](raylib.DrawCircle3D) |**center**, **radius**=1.0, **rotationAxis**=[0, 1, 0], **rotationAngle**=0, **color**=WHITE |Draw a circle in 3D world space |
|[DrawTriangle3D](raylib.DrawTriangle3D) |**v1**, **v2**, **v3**, **color**=WHITE |Draw a color-filled triangle (vertex in counter-clockwise order!) |
|[DrawTriangleStrip3D](raylib.DrawTriangleStrip3D) |**points**, **color**=WHITE |Draw a triangle strip defined by points |
|[DrawCube](raylib.DrawCube) |**position**, **width**=1.0, **height**=1.0, **length**=1.0, **color**=WHITE |Draw cube NOTE: Cube position is the center position |
|[DrawCubeV](raylib.DrawCubeV) |**position**, **size**=[1, 1, 1], **color**=WHITE |Draw cube (Vector version) |
|[DrawCubeWires](raylib.DrawCubeWires) |**position**, **width**=1.0, **height**=1.0, **length**=1.0, **color**=WHITE |Draw cube wires |
|[DrawCubeWiresV](raylib.DrawCubeWiresV) |**position**, **size**=[1, 1, 1], **color**=WHITE |Draw cube wires (vector version) |
|[DrawSphere](raylib.DrawSphere) |**centerPos**, **radius**=1.0, **color**=WHITE |Draw sphere |
|[DrawSphereEx](raylib.DrawSphereEx) |**centerPos**, **radius**=1.0, **rings**=16, **slices**=16, **color**=WHITE |Draw sphere with defined rings and slices |
|[DrawSphereWires](raylib.DrawSphereWires) |**centerPos**, **radius**=1.0, **rings**=16, **slices**=16, **color**=WHITE |Draw sphere wires |
|[DrawCylinder](raylib.DrawCylinder) |**position**, **radiusTop**=1.0, **radiusBottom**=1.0, **height**=2.0, **sides**=16, **color**=WHITE |Draw a cylinder NOTE: It could be also used for pyramid and cone |
|[DrawCylinderEx](raylib.DrawCylinderEx) |**startPos**, **endPos**, **startRadius**=1.0, **endRadius**=1.0, **sides**=16, **color**=WHITE |Draw a cylinder with base at startPos and top at endPos NOTE: It could be also used for pyramid and cone |
|[DrawCylinderWires](raylib.DrawCylinderWires) |**position**, **radiusTop**=1.0, **radiusBottom**=1.0, **height**=2.0, **sides**=16, **color**=WHITE |Draw a wired cylinder NOTE: It could be also used for pyramid and cone |
|[DrawCylinderWiresEx](raylib.DrawCylinderWiresEx) |**startPos**, **endPos**, **startRadius**=1.0, **endRadius**=1.0, **sides**=16, **color**=WHITE |Draw a wired cylinder with base at startPos and top at endPos NOTE: It could be also used for pyramid and cone |
|[DrawCapsule](raylib.DrawCapsule) |**startPos**, **endPos**, **radius**=1.0, **rings**=8, **slices**=16, **color**=WHITE |Draw a capsule with the center of its sphere caps at startPos and endPos |
|[DrawCapsuleWires](raylib.DrawCapsuleWires) |**startPos**, **endPos**, **radius**=1.0, **rings**=8, **slices**=16, **color**=WHITE |Draw capsule wires with the center of its sphere caps at startPos and endPos |
|[DrawPlane](raylib.DrawPlane) |**centerPos**, **size**=[1, 1], **color**=WHITE |Draw a plane |
|[DrawRay](raylib.DrawRay) |**ray**, **color**=WHITE |Draw a ray line |
|[DrawGrid](raylib.DrawGrid) |**slices**=10, **spacing**=1.0 |Draw a grid centered at (0, 0, 0) |
|[DrawBillboard](raylib.DrawBillboard) |**camera**, **texture**, **position**, **scale**=1.0, **tint**=WHITE |Draw a billboard |
|[DrawBillboardRec](raylib.DrawBillboardRec) |**camera**, **texture**, **rec**, **position**, **size**=[1, 1], **tint**=WHITE |Draw a billboard (part of a texture defined by a rectangle) |
|[DrawBillboardPro](raylib.DrawBillboardPro) |**camera**, **texture**, **rec**, **position**, **up**=[0, 1, 0], **size**=[1, 1], **origin**=[0.5, 0.5], **rotation**=0, **tint**=WHITE |Draw a billboard texture defined by source rectangle with scaling and rotation |
|[LoadModel](raylib.LoadModel) |**fileName** |Load model from files (mesh and material) |
|[LoadModelFromMesh](raylib.LoadModelFromMesh) |**mesh** |Load model from generated mesh WARNING: A shallow copy of mesh is generated, passed by value, as long as struct contains pointers to data and some values, get a copy of mesh pointing to same data as original version... be careful! |
|[IsModelValid](raylib.IsModelValid) |**model** |Check if model is valid (loaded in GPU, VAO/VBOs) |
|[UnloadModel](raylib.UnloadModel) |**model** |Unload model (meshes/materials) from memory (RAM and/or VRAM) NOTE: This function takes care of all model elements, for a detailed control over them, use UnloadMesh() and UnloadMaterial() |
|[GetModelBoundingBox](raylib.GetModelBoundingBox) |**model** |Compute model bounding box limits (considers all meshes) |
|[DrawModel](raylib.DrawModel) |**model**, **position**=[0, 0, 0], **scale**=1.0, **tint**=WHITE |Draw a model (with texture if set) |
|[DrawModelEx](raylib.DrawModelEx) |**model**, **position**=[0, 0, 0], **rotationAxis**=[0, 1, 0], **rotationAngle**=0, **scale**=[1, 1, 1], **tint**=WHITE |Draw a model with custom transform |
|[DrawModelWires](raylib.DrawModelWires) |**model**, **position**=[0, 0, 0], **scale**=1.0, **tint**=WHITE |Draw a model wires (with texture if set) |
|[DrawModelWiresEx](raylib.DrawModelWiresEx) |**model**, **position**=[0, 0, 0], **rotationAxis**=[0, 1, 0], **rotationAngle**=0, **scale**=[1, 1, 1], **tint**=WHITE |Draw a model wires with custom transform |
|[DrawBoundingBox](raylib.DrawBoundingBox) |**box**, **color**=WHITE |Draw a bounding box with wires |
|[UploadMesh](raylib.UploadMesh) |**mesh**, **dynamic**=0 |Upload vertex data into a VAO (if supported) and VBO |
|[UpdateMeshBuffer](raylib.UpdateMeshBuffer) |**mesh**, **index**, **data**, **offset**=0 |Update mesh vertex data in GPU for a specific buffer index |
|[MakeMesh](raylib.MakeMesh) |**vertices**, **indices**=null, **texcoords**=null, **normals**=null, **colors**=null, **dynamic**=0 |Make a mesh from vertex data: flat lists of numbers, lists of vectors/colors (one per vertex), or RawData. vertices is required (3 numbers per vertex); indices (3 per triangle, 0-65535), texcoords (2 per vertex), normals (3 per vertex) and colors (4 per vertex, 0-255) are optional. The mesh is uploaded to the GPU (with dynamic buffers if dynamic is true, for frequent UpdateMeshBuffer calls), ready to draw; UnloadMesh frees it |
|[GetMeshBuffer](raylib.GetMeshBuffer) |**mesh**, **index** |Get a copy of one of a mesh's vertex data arrays, as a flat list of numbers, by the same index UpdateMeshBuffer takes: 0 vertices, 1 texcoords, 2 normals, 3 colors, 4 tangents, 5 texcoords2, 6 indices, 7 boneIndices, 8 boneWeights. Returns null if the mesh has no such data |
|[UnloadMesh](raylib.UnloadMesh) |**mesh** |Unload mesh from memory (RAM and VRAM) |
|[DrawMesh](raylib.DrawMesh) |**mesh**, **material**, **transform**=MatrixIdentity |Draw a 3d mesh with material and transform |
|[DrawMeshInstanced](raylib.DrawMeshInstanced) |**mesh**, **material**, **transforms** |Draw multiple mesh instances with material and different transforms |
|[GetMeshBoundingBox](raylib.GetMeshBoundingBox) |**mesh** |Compute mesh bounding box limits NOTE: minVertex and maxVertex should be transformed by model transform matrix |
|[GenMeshTangents](raylib.GenMeshTangents) |**mesh** |Compute mesh tangents |
|[ExportMesh](raylib.ExportMesh) |**mesh**, **fileName** |Export mesh data to file |
|[ExportMeshAsCode](raylib.ExportMeshAsCode) |**mesh**, **fileName** |Export mesh as code file (.h) defining multiple arrays of vertex attributes |
|[GenMeshPoly](raylib.GenMeshPoly) |**sides**=6, **radius**=1.0 |Generate polygonal mesh |
|[GenMeshPlane](raylib.GenMeshPlane) |**width**=1.0, **length**=1.0, **resX**=1, **resZ**=1 |Generate plane mesh (with subdivisions) |
|[GenMeshCube](raylib.GenMeshCube) |**width**=1.0, **height**=1.0, **length**=1.0 |Generated cuboid mesh |
|[GenMeshSphere](raylib.GenMeshSphere) |**radius**=1.0, **rings**=16, **slices**=16 |Generate sphere mesh (standard sphere) |
|[GenMeshHemiSphere](raylib.GenMeshHemiSphere) |**radius**=1.0, **rings**=16, **slices**=16 |Generate hemisphere mesh (half sphere, no bottom cap) |
|[GenMeshCylinder](raylib.GenMeshCylinder) |**radius**=1.0, **height**=2.0, **slices**=16 |Generate cylinder mesh |
|[GenMeshCone](raylib.GenMeshCone) |**radius**=1.0, **height**=2.0, **slices**=16 |Generate cone/pyramid mesh |
|[GenMeshTorus](raylib.GenMeshTorus) |**radius**=1.0, **size**=0.5, **radSeg**=16, **sides**=16 |Generate torus mesh NOTE: The distance between the center of the hole and the center of the tube is half size of the radius of the tube (radius*size/2) |
|[GenMeshKnot](raylib.GenMeshKnot) |**radius**=1.0, **size**=0.5, **radSeg**=16, **sides**=16 |Generate trefoil knot mesh |
|[GenMeshHeightmap](raylib.GenMeshHeightmap) |**heightmap**, **size**=[1, 1, 1] |Generate a mesh from heightmap NOTE: Vertex data is uploaded to GPU |
|[GenMeshCubicmap](raylib.GenMeshCubicmap) |**cubicmap**, **cubeSize**=[1, 1, 1] |Generate a cubes mesh from pixel data NOTE: Vertex data is uploaded to GPU |
|[LoadMaterials](raylib.LoadMaterials) |**fileName** |Load materials from model file |
|[LoadMaterialDefault](raylib.LoadMaterialDefault) | |Load default material (Supports: DIFFUSE, SPECULAR, NORMAL maps) |
|[IsMaterialValid](raylib.IsMaterialValid) |**material** |Check if material is valid (map textures loaded in GPU) |
|[UnloadMaterial](raylib.UnloadMaterial) |**material** |Unload material from memory. Also unloads the shader and every texture map set on it, so don't unload those separately |
|[SetMaterialTexture](raylib.SetMaterialTexture) |**material**, **mapType**, **texture** |Set texture for a material map type (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) NOTE: Previous texture should be manually unloaded. The material owns the new texture: UnloadMaterial unloads it |
|[SetMaterialColor](raylib.SetMaterialColor) |**material**, **mapType**, **color**=WHITE |Set the color of one map (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) of a material. The diffuse color tints whatever is drawn with the material, multiplied with its texture. |
|[GetMaterialShader](raylib.GetMaterialShader) |**material** | |
|[SetMaterialShader](raylib.SetMaterialShader) |**material**, **shader** | |
|[GetMaterialShaderLocation](raylib.GetMaterialShaderLocation) |**material**, **uniformName** | |
|[GetMaterialShaderLocationAttrib](raylib.GetMaterialShaderLocationAttrib) |**material**, **attribName** | |
|[SetMaterialShaderValue](raylib.SetMaterialShaderValue) |**material**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT | |
|[SetMaterialShaderValueV](raylib.SetMaterialShaderValueV) |**material**, **locIndex**, **value**, **uniformType**=SHADER_UNIFORM_FLOAT, **count**=0 | |
|[SetMaterialShaderValueMatrix](raylib.SetMaterialShaderValueMatrix) |**material**, **locIndex**, **mat** | |
|[SetMaterialShaderValueTexture](raylib.SetMaterialShaderValueTexture) |**material**, **locIndex**, **texture** | |
|[SetModelMeshMaterial](raylib.SetModelMeshMaterial) |**model**, **meshId**, **materialId** |Set the material for a mesh |
|[SetModelMaterialShader](raylib.SetModelMaterialShader) |**model**, **materialIndex**, **shader** |Set the shader of one material of a model. Use this to shade a model with a custom shader; BeginShaderMode does not affect DrawModel. The script keeps ownership of the shader and must unload it with UnloadShader. |
|[SetModelMaterialTexture](raylib.SetModelMaterialTexture) |**model**, **materialIndex**, **mapType**, **texture** |Set the texture of one map (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) of one material of a model. The script keeps ownership of the texture and must unload it with UnloadTexture. |
|[SetModelMaterialColor](raylib.SetModelMaterialColor) |**model**, **materialIndex**, **mapType**, **color**=WHITE |Set the color of one map (MATERIAL_MAP_DIFFUSE, MATERIAL_MAP_SPECULAR...) of one material of a model. The diffuse color tints the model, multiplied with the texture and the DrawModel tint. |
|[GetModelMesh](raylib.GetModelMesh) |**model**, **meshIndex**=0 |Get one of a model's meshes, for DrawMesh, GetRayCollisionMesh, GetMeshBoundingBox, GetMeshBuffer, UpdateMeshBuffer and the like. The model owns the mesh: don't unload it separately. Functions that change the Mesh struct itself (GenMeshTangents, UploadMesh) do not affect the model; use them before LoadModelFromMesh |
|[GetModelTransform](raylib.GetModelTransform) |**model** |Get a model's local transform matrix, which DrawModel applies before the position, rotation and scale it is given |
|[SetModelTransform](raylib.SetModelTransform) |**model**, **transform** |Set a model's local transform matrix, which DrawModel applies before the position, rotation and scale it is given |
|[LoadModelAnimations](raylib.LoadModelAnimations) |**fileName** |Load model animations from file |
|[UpdateModelAnimation](raylib.UpdateModelAnimation) |**model**, **animation**, **frame**=0 |Update model animation data (vertex buffers / bone matrices) for a specific pose NOTE 1: Request frame could be fractional, using a lerp interpolation between two frames NOTE 2: Updated vertex animation data is uploaded to GPU in case of CPU skinning, for GPU skinning, bone matrices are uploaded to shader on DrawModelEx() |
|[UpdateModelAnimationEx](raylib.UpdateModelAnimationEx) |**model**, **animationA**, **frameA**=0, **animationB**, **frameB**=0, **blend**=0 |Update model animation data (vertex buffers / bone matrices) for a specific pose, defined by two different animations at specific frames blended together NOTE 1: Request frames could be fractional, using a lerp interpolation between two frames NOTE 2: Updated vertex animation data is uploaded to GPU in case of CPU skinning, for GPU skinning, bone matrices are uploaded to shader on DrawModelEx() |
|[UnloadModelAnimations](raylib.UnloadModelAnimations) |**animations** |Unload animation array data |
|[IsModelAnimationValid](raylib.IsModelAnimationValid) |**model**, **animation** |Check model animation skeleton match NOTE: Only number of bones and parent connections are checked |
|[GetModelAnimationPose](raylib.GetModelAnimationPose) |**animation**, **frame**=0 |Get an animation's bone poses at one keyframe: a list of {translation, rotation, scale}, one per bone (in the order of the model's bones list). Returns null if the frame is out of range |
|[CheckCollisionSpheres](raylib.CheckCollisionSpheres) |**center1**, **radius1**, **center2**, **radius2** |Check collision between two spheres |
|[CheckCollisionBoxes](raylib.CheckCollisionBoxes) |**box1**, **box2** |Check collision between two boxes NOTE: Boxes are defined by two points minimum and maximum |
|[CheckCollisionBoxSphere](raylib.CheckCollisionBoxSphere) |**box**, **center**, **radius** |Check collision between box and sphere |
|[GetRayCollisionSphere](raylib.GetRayCollisionSphere) |**ray**, **center**, **radius** |Get collision info between ray and sphere |
|[GetRayCollisionBox](raylib.GetRayCollisionBox) |**ray**, **box** |Get collision info between ray and box |
|[GetRayCollisionMesh](raylib.GetRayCollisionMesh) |**ray**, **mesh**, **transform**=MatrixIdentity |Get collision info between ray and mesh |
|[GetRayCollisionTriangle](raylib.GetRayCollisionTriangle) |**ray**, **p1**, **p2**, **p3** |Get collision info between ray and triangle NOTE: The points are expected to be in counter-clockwise winding NOTE: Based on https://en.wikipedia.org/wiki/M%C3%B6ller%E2%80%93Trumbore_intersection_algorithm |
|[GetRayCollisionQuad](raylib.GetRayCollisionQuad) |**ray**, **p1**, **p2**, **p3**, **p4** |Get collision info between ray and quad NOTE: The points are expected to be in counter-clockwise winding |

