## RShapes

|Name | Parameters | Purpose |
|-----|------------|---------|
|[DrawPixel](raylib.DrawPixel) |**posX**=0, **posY**=0, **color**=WHITE |Draw a pixel |
|[DrawPixelV](raylib.DrawPixelV) |**position**=[0, 0], **color**=WHITE |Draw a pixel (Vector version) |
|[DrawLine](raylib.DrawLine) |**startPosX**=0, **startPosY**=0, **endPosX**=0, **endPosY**=0, **color**=WHITE |Draw a line (using gl lines) |
|[DrawLineV](raylib.DrawLineV) |**startPos**=[0, 0], **endPos**=[0, 0], **color**=WHITE |Draw a line (using gl lines) |
|[DrawLineEx](raylib.DrawLineEx) |**startPos**=[0, 0], **endPos**=[0, 0], **thick**=1, **color**=WHITE |Draw a line defining thickness |
|[DrawCircle](raylib.DrawCircle) |**centerX**=100, **centerY**=100, **radius**=32, **color**=WHITE |Draw a color-filled circle |
|[DrawCircleV](raylib.DrawCircleV) |**center**=[100, 100], **radius**=32, **color**=WHITE |Draw a color-filled circle (Vector version) NOTE: On OpenGL 3.3 and ES2 using QUADS to avoid drawing order issues |
|[DrawCircleLines](raylib.DrawCircleLines) |**centerX**=100, **centerY**=100, **radius**=32, **color**=WHITE |Draw circle outline |
|[DrawEllipse](raylib.DrawEllipse) |**centerX**=100, **centerY**=100, **radiusH**=32, **radiusV**=32, **color**=WHITE |Draw ellipse |
|[DrawEllipseLines](raylib.DrawEllipseLines) |**centerX**=100, **centerY**=100, **radiusH**=32, **radiusV**=32, **color**=WHITE |Draw ellipse outline |
|[DrawRing](raylib.DrawRing) |**center**=[100, 100], **innerRadius**=20, **outerRadius**=32, **startAngle**=0, **endAngle**=360, **segments**=36, **color**=WHITE |Draw ring |
|[DrawRingLines](raylib.DrawRingLines) |**center**=[100, 100], **innerRadius**=20, **outerRadius**=32, **startAngle**=0, **endAngle**=360, **segments**=36, **color**=WHITE |Draw ring outline |
|[DrawRingLinesEx](raylib.DrawRingLinesEx) |**center**=[100, 100], **innerRadius**=20, **outerRadius**=32, **startAngle**=0, **endAngle**=360, **segments**=36, **thick**=1.0, **color**=WHITE |Draw ring outline with line thickness |
|[DrawRectangle](raylib.DrawRectangle) |**x**=0, **y**=0, **width**=256, **height**=256, **color**=WHITE |Draw a color-filled rectangle |
|[DrawRectangleV](raylib.DrawRectangleV) |**position**=[0, 0], **size**=[256, 256], **color**=WHITE |Draw a color-filled rectangle (Vector version) NOTE: On OpenGL 3.3 and ES2 using QUADS to avoid drawing order issues |
|[DrawRectangleRec](raylib.DrawRectangleRec) |**rec**, **color**=WHITE |Draw a color-filled rectangle |
|[DrawRectanglePro](raylib.DrawRectanglePro) |**rec**, **origin**=[0, 0], **rotation**=0, **color**=WHITE |Draw a color-filled rectangle with pro parameters |
|[DrawRectangleLines](raylib.DrawRectangleLines) |**x**=0, **y**=0, **width**=256, **height**=256, **color** |Draw rectangle outline WARNING: All Draw*Lines() functions use RL_LINES for drawing, it implies flushing the current batch and changing draw mode to RL_LINES but it solves another issue: https://github.com/raysan5/raylib/issues/3884 |
|[DrawRectangleLinesEx](raylib.DrawRectangleLinesEx) |**rec**, **thick**=1, **color**=WHITE |Draw rectangle outline with line thickness |
|[DrawRectangleRounded](raylib.DrawRectangleRounded) |**rec**, **roundness**=0.5, **segments**=36, **color**=WHITE |Draw rectangle with rounded edges |
|[DrawRectangleRoundedLines](raylib.DrawRectangleRoundedLines) |**rec**, **roundness**=0.5, **segments**=36, **color**=WHITE |Draw rectangle with rounded edges |
|[DrawRectangleGradientV](raylib.DrawRectangleGradientV) |**posX**=0, **posY**=0, **width**=256, **height**=256, **color1**=WHITE, **color2**=BLACK |Draw a vertical-gradient-filled rectangle |
|[DrawRectangleGradientH](raylib.DrawRectangleGradientH) |**posX**=0, **posY**=0, **width**=256, **height**=256, **color1**=WHITE, **color2**=BLACK |Draw a horizontal-gradient-filled rectangle |
|[DrawRectangleGradientEx](raylib.DrawRectangleGradientEx) |**rec**, **col1**, **col2**, **col3**, **col4** |Draw a gradient-filled rectangle with custom vertex colors, counter-clockwise color order |
|[DrawTriangle](raylib.DrawTriangle) |**v1**, **v2**, **v3**, **color**=WHITE |Draw a triangle NOTE: Vertex must be provided in counter-clockwise order |
|[DrawTriangleGradient](raylib.DrawTriangleGradient) |**v1**, **v2**, **v3**, **c1**, **c2**, **c3** |Draw triangle with interpolated colors (vertex in counter-clockwise order!) |
|[DrawTriangleLines](raylib.DrawTriangleLines) |**v1**, **v2**, **v3**, **color**=WHITE |Draw a triangle using lines NOTE: Vertex must be provided in counter-clockwise order |
|[DrawTriangleLinesEx](raylib.DrawTriangleLinesEx) |**v1**, **v2**, **v3**, **thick**=1.0, **color**=WHITE |Draw a triangle using lines with thickness NOTE: Vertex must be provided in counter-clockwise order |
|[DrawPoly](raylib.DrawPoly) |**center**=[100, 100], **sides**=6, **radius**=32, **rotation**=0, **color**=WHITE |Draw a polygon of n sides |
|[DrawPolyLines](raylib.DrawPolyLines) |**center**=[100, 100], **sides**=6, **radius**=32, **rotation**=0, **color**=WHITE |Draw a polygon outline of n sides |
|[DrawPolyLinesEx](raylib.DrawPolyLinesEx) |**center**=[100, 100], **sides**=6, **radius**=32, **rotation**=0, **thick**=1, **color**=WHITE | |
|[CheckCollisionRecs](raylib.CheckCollisionRecs) |**rec1**, **rec2** |Check collision between two rectangles |
|[CheckCollisionCircles](raylib.CheckCollisionCircles) |**center1**, **radius1**, **center2**, **radius2** |Check collision between two circles |
|[CheckCollisionCircleRec](raylib.CheckCollisionCircleRec) |**center**, **radius**, **rec** |Check collision between circle and rectangle NOTE: Reviewed version to take into account corner limit case |
|[CheckCollisionPointRec](raylib.CheckCollisionPointRec) |**point**, **rec** |Check if point is inside rectangle |
|[CheckCollisionPointCircle](raylib.CheckCollisionPointCircle) |**point**, **center**, **radius** |Check if point is inside circle |
|[CheckCollisionPointTriangle](raylib.CheckCollisionPointTriangle) |**point**, **p1**, **p2**, **p3** |Check if point is inside a triangle defined by three points (p1, p2, p3) |
|[GetCollisionRec](raylib.GetCollisionRec) |**rec1**, **rec2** |Get collision rectangle for two rectangles collision |
|[CheckCollisionCircleLine](raylib.CheckCollisionCircleLine) |**center**, **radius**, **p1**, **p2** |Check if circle collides with a line created between two points [p1] and [p2] |
|[CheckCollisionLines](raylib.CheckCollisionLines) |**startPos1**, **endPos1**, **startPos2**, **endPos2** |Check the collision between two lines defined by two points each, returns collision point by reference REF: https://en.wikipedia.org/wiki/Line–line_intersection#Given_two_points_on_each_line_segment |
|[CheckCollisionPointLine](raylib.CheckCollisionPointLine) |**point**, **p1**, **p2**, **threshold** |Check if point belongs to line created between two points [p1] and [p2] with defined margin in pixels [threshold] |
|[CheckCollisionPointPoly](raylib.CheckCollisionPointPoly) |**point**, **points** |Check if point is within a polygon described by array of vertices NOTE: Based on http://jeffreythompson.org/collision-detection/poly-point.php |
|[DrawCircleGradient](raylib.DrawCircleGradient) |**centerX**=0, **centerY**=0, **radius**=10.0, **colorInner**=WHITE, **colorOuter**=BLACK |Draw a gradient-filled circle |
|[DrawCircleLinesV](raylib.DrawCircleLinesV) |**center**, **radius**=10.0, **color**=WHITE |Draw circle outline (Vector version) |
|[DrawCircleLinesEx](raylib.DrawCircleLinesEx) |**center**, **radius**=10.0, **thick**=1.0, **color**=WHITE |Draw circle outline with line thickness |
|[DrawCircleSector](raylib.DrawCircleSector) |**center**, **radius**=10.0, **startAngle**=0, **endAngle**=90.0, **segments**=36, **color**=WHITE |Draw a piece of a circle |
|[DrawCircleSectorLines](raylib.DrawCircleSectorLines) |**center**, **radius**=10.0, **startAngle**=0, **endAngle**=90.0, **segments**=36, **color**=WHITE |Draw a piece of a circle outlines |
|[DrawCircleSectorLinesEx](raylib.DrawCircleSectorLinesEx) |**center**, **radius**=10.0, **startAngle**=0, **endAngle**=90.0, **segments**=36, **thick**=1.0, **color**=WHITE |Draw a piece of a circle outlines with thickness |
|[DrawEllipseV](raylib.DrawEllipseV) |**center**, **radiusH**=10.0, **radiusV**=5.0, **color**=WHITE |Draw ellipse (Vector version) |
|[DrawEllipseLinesV](raylib.DrawEllipseLinesV) |**center**, **radiusH**=10.0, **radiusV**=5.0, **color**=WHITE |Draw ellipse outline |
|[DrawEllipseLinesEx](raylib.DrawEllipseLinesEx) |**center**, **radiusH**=10.0, **radiusV**=5.0, **thick**=1.0, **color**=WHITE |Draw ellipse outline with thickness |
|[DrawLineBezier](raylib.DrawLineBezier) |**startPos**, **endPos**, **thick**=1.0, **color**=WHITE |Draw line using cubic-bezier spline, in-out interpolation, no control points |
|[DrawLineDashed](raylib.DrawLineDashed) |**startPos**, **endPos**, **dashSize**, **spaceSize**, **color**=WHITE |Draw a dashed line |
|[DrawLineStrip](raylib.DrawLineStrip) |**points**, **color**=WHITE |Draw lines sequence (using gl lines) |
|[DrawRectangleRoundedLinesEx](raylib.DrawRectangleRoundedLinesEx) |**rec**, **roundness**=0.0, **segments**=0, **thick**=1.0, **color**=WHITE |Draw rectangle with rounded edges outline with line thickness |
|[DrawSplineLinear](raylib.DrawSplineLinear) |**points**, **thick**=1.0, **color**=WHITE |Draw spline: linear, minimum 2 points |
|[DrawSplineBasis](raylib.DrawSplineBasis) |**points**, **thick**=1.0, **color**=WHITE |Draw spline: B-Spline, minimum 4 points |
|[DrawSplineCatmullRom](raylib.DrawSplineCatmullRom) |**points**, **thick**=1.0, **color**=WHITE |Draw spline: Catmull-Rom, minimum 4 points |
|[DrawSplineBezierQuadratic](raylib.DrawSplineBezierQuadratic) |**points**, **thick**=1.0, **color**=WHITE |Draw spline: Quadratic Bezier, minimum 3 points (1 control point): [p1, c2, p3, c4...] |
|[DrawSplineBezierCubic](raylib.DrawSplineBezierCubic) |**points**, **thick**=1.0, **color**=WHITE |Draw spline: Cubic Bezier, minimum 4 points (2 control points): [p1, c2, c3, p4, c5, c6...] |
|[DrawSplineSegmentLinear](raylib.DrawSplineSegmentLinear) |**p1**, **p2**, **thick**=1.0, **color**=WHITE |Draw spline segment: Linear, 2 points |
|[DrawSplineSegmentBasis](raylib.DrawSplineSegmentBasis) |**p1**, **p2**, **p3**, **p4**, **thick**=1.0, **color**=WHITE |Draw spline segment: B-Spline, 4 points |
|[DrawSplineSegmentCatmullRom](raylib.DrawSplineSegmentCatmullRom) |**p1**, **p2**, **p3**, **p4**, **thick**=1.0, **color**=WHITE |Draw spline segment: Catmull-Rom, 4 points |
|[DrawSplineSegmentBezierQuadratic](raylib.DrawSplineSegmentBezierQuadratic) |**p1**, **p2**, **p3**, **thick**=1.0, **color**=WHITE |Draw spline segment: Quadratic Bezier, 2 points, 1 control point |
|[DrawSplineSegmentBezierCubic](raylib.DrawSplineSegmentBezierCubic) |**p1**, **p2**, **p3**, **p4**, **thick**=1.0, **color**=WHITE |Draw spline segment: Cubic Bezier, 2 points, 2 control points |
|[GetSplinePointLinear](raylib.GetSplinePointLinear) |**startPos**, **endPos**, **t** |Get spline point for a given t [0.0f .. 1.0f], Linear |
|[GetSplinePointBasis](raylib.GetSplinePointBasis) |**p1**, **p2**, **p3**, **p4**, **t** |Get spline point for a given t [0.0f .. 1.0f], B-Spline |
|[GetSplinePointCatmullRom](raylib.GetSplinePointCatmullRom) |**p1**, **p2**, **p3**, **p4**, **t** |Get spline point for a given t [0.0f .. 1.0f], Catmull-Rom |
|[GetSplinePointBezierQuadratic](raylib.GetSplinePointBezierQuadratic) |**p1**, **c2**, **p3**, **t** |Get spline point for a given t [0.0f .. 1.0f], Quadratic Bezier |
|[GetSplinePointBezierCubic](raylib.GetSplinePointBezierCubic) |**p1**, **c2**, **c3**, **p4**, **t** |Get spline point for a given t [0.0f .. 1.0f], Cubic Bezier |
|[DrawTriangleFan](raylib.DrawTriangleFan) |**points**, **color**=WHITE |Draw a triangle fan defined by points NOTE: First vertex provided is the center, shared by all triangles By default, following vertex should be provided in counter-clockwise order |
|[DrawTriangleStrip](raylib.DrawTriangleStrip) |**points**, **color**=WHITE |Draw a triangle strip defined by points NOTE: Every new vertex connects with previous two |
|[SetShapesTexture](raylib.SetShapesTexture) |**texture**, **rec** |Set texture and rectangle to be used on shapes drawing NOTE: It can be useful when using basic shapes and one single font, defining a font char white rectangle would allow drawing everything in a single draw call |
|[GetShapesTexture](raylib.GetShapesTexture) | |Get texture that is used for shapes drawing |
|[GetShapesTextureRectangle](raylib.GetShapesTextureRectangle) | |Get texture source rectangle that is used for shapes drawing |

