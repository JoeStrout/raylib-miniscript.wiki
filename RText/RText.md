## RText

|Name | Parameters | Purpose |
|-----|------------|---------|
|[LoadFont](raylib.LoadFont) |**fileName** |Load Font from file into GPU memory (VRAM) |
|[LoadFontEx](raylib.LoadFontEx) |**fileName**, **fontSize**=20, **codepoints**=null, **codepointCount**=0 |Load font from file with defined codepoints and generation size NOTE: NULL for codepoints and 0 for codepointCount to load the default character set (32..126), font size is provided in pixels height |
|[LoadFontFromImage](raylib.LoadFontFromImage) |**image**, **key**=Color{255, 0, 255, 255}, **firstChar**=32 |Load an Image font file (XNA style) |
|[IsFontValid](raylib.IsFontValid) |**font** |Check if font is valid (font data loaded) WARNING: GPU texture not checked |
|[UnloadFont](raylib.UnloadFont) |**font** |Unload Font from GPU memory (VRAM) |
|[MakeFont](raylib.MakeFont) |**baseSize**, **glyphs**, **recs**, **texture**, **glyphPadding**=0 |This is needed for manual font construction, e.g. SDF fonts |
|[DrawFPS](raylib.DrawFPS) |**posX**=0, **posY**=0 |Draw current FPS NOTE: Uses default font |
|[DrawText](raylib.DrawText) |**text**, **posX**=0, **posY**=0, **fontSize**=20, **color**=BLACK |Draw text (using default font) NOTE: fontSize work like in any drawing program but if fontSize is lower than font-base-size, then font-base-size is used NOTE: chars spacing is proportional to fontSize |
|[DrawTextEx](raylib.DrawTextEx) |**font**, **text**, **position**=[0, 0], **fontSize**=20, **spacing**=0, **tint**=BLACK |Draw text using Font NOTE: chars spacing is NOT proportional to fontSize |
|[DrawTextPro](raylib.DrawTextPro) |**font**, **text**, **position**=[0, 0], **origin**=[0, 0], **rotation**=0, **fontSize**=20, **spacing**=0, **tint**=BLACK |Draw text using Font and pro parameters (rotation) |
|[DrawTextCodepoint](raylib.DrawTextCodepoint) |**font**, **codepoint**, **position**=[0, 0], **fontSize**=20, **tint**=BLACK |Draw one character (codepoint) |
|[MeasureText](raylib.MeasureText) |**text**, **fontSize**=20 |Measure string width for default font |
|[MeasureTextEx](raylib.MeasureTextEx) |**font**, **text**, **fontSize**=20, **spacing**=0 |Measure string size for Font |
|[MeasureTextCodepoints](raylib.MeasureTextCodepoints) |**font**, **codepoints**, **fontSize**=20, **spacing**=0 |Measure string size for an existing array of codepoints for Font |
|[GetGlyphIndex](raylib.GetGlyphIndex) |**font**, **codepoint** |Get index position for a unicode character on font NOTE: If codepoint is not found in the font it fallbacks to '?' |
|[GetFontDefault](raylib.GetFontDefault) | |Get the default font |
|[SetTextLineSpacing](raylib.SetTextLineSpacing) |**spacing** |Set vertical line spacing when drawing with line-breaks |
|[GetGlyphAtlasRec](raylib.GetGlyphAtlasRec) |**font**, **codepoint** |Get glyph rectangle in font atlas for a codepoint (unicode character) NOTE: If codepoint is not found in the font it fallbacks to '?' |
|[GetGlyphInfo](raylib.GetGlyphInfo) |**font**, **codepoint** |Get glyph font info data for a codepoint (unicode character) NOTE: If codepoint is not found in the font it fallbacks to '?' |
|[GetCodepointCount](raylib.GetCodepointCount) |**text** |Get total number of characters(codepoints) in a UTF-8 encoded text, until '\0' is found NOTE: If an invalid UTF-8 sequence is encountered a '?'(0x3f) codepoint is counted instead |
|[GetCodepoint](raylib.GetCodepoint) |**text**, **codepointSize**=null |Get next codepoint in a UTF-8 encoded text, scanning until '\0' is found When an invalid UTF-8 byte is encountered, exit as soon as possible and a '?'(0x3f) codepoint is returned Total number of bytes processed are returned as a parameter NOTE: The standard says U+FFFD should be returned in case of errors but that character is not supported by the default font in raylib |
|[GetCodepointNext](raylib.GetCodepointNext) |**text**, **codepointSize**=null |Get next codepoint in a byte sequence and bytes processed |
|[GetCodepointPrevious](raylib.GetCodepointPrevious) |**text**, **codepointSize**=null |Get previous codepoint in a byte sequence and bytes processed |
|[CodepointToUTF8](raylib.CodepointToUTF8) |**codepoint** | |
|[TextIsEqual](raylib.TextIsEqual) |**text1**, **text2** |Check if two text strings are equal REQUIRES: strcmp() |
|[TextLength](raylib.TextLength) |**text** | |
|[TextCopy](raylib.TextCopy) |**dst**, **src** |Copy one string to another, returns bytes copied NOTE: Alternative implementation to strcpy(dst, src) from C standard library |
|[LoadFontFromMemory](raylib.LoadFontFromMemory) |**fileType**, **fileData**, **fontSize**, **codepoints**=null, **codepointCount**=0 |Load font from memory buffer, fileType refers to extension: i.e. ".ttf" |
|[LoadFontData](raylib.LoadFontData) |**fileData**, **fontSize**, **codepoints**=null, **codepointCount**=0, **type**=0 |Load font data for further use NOTE: Requires TTF font memory data and can generate SDF data |
|[UnloadFontData](raylib.UnloadFontData) |**glyphs** |Unload font glyphs info data (RAM) |
|[LoadCodepoints](raylib.LoadCodepoints) |**text** |Load all codepoints from a UTF-8 text string, codepoints count returned by parameter |
|[UnloadCodepoints](raylib.UnloadCodepoints) |**codepoints** |Unload codepoints data from memory |
|[LoadUTF8](raylib.LoadUTF8) |**codepoints** |Encode text codepoint into UTF-8 text REQUIRES: memcpy() WARNING: Allocated memory must be manually freed |
|[UnloadUTF8](raylib.UnloadUTF8) |**text** |Unload UTF-8 text encoded from codepoints array |
|[DrawTextCodepoints](raylib.DrawTextCodepoints) |**font**, **codepoints**, **position**=[0, 0], **fontSize**=20, **spacing**=0, **tint**=BLACK |Draw multiple characters (codepoints) |
|[GenImageFontAtlas](raylib.GenImageFontAtlas) |**glyphs**, **glyphRecs**, **fontSize**, **padding**, **packMethod** |Generate image font atlas using chars info NOTE: Packing method: 0-Default, 1-Skyline |
|[TextFormat](raylib.TextFormat) |**text**, **args**=[] | |
|[TextFindIndex](raylib.TextFindIndex) |**text**, **search** |Find first text occurrence within a string REQUIRES: strstr() |
|[GetTextBetween](raylib.GetTextBetween) |**text**, **begin**, **end** |Get text between two strings |
|[TextReplace](raylib.TextReplace) |**text**, **search**, **replacement** |Replace text string REQUIRES: strstr(), memcpy() NOTE: Limited text replace functionality, using static string |
|[TextReplaceAlloc](raylib.TextReplaceAlloc) |**text**, **search**, **replacement** |Replace text string REQUIRES: strstr(), memcpy() WARNING: Allocated memory must be manually freed |
|[TextReplaceBetween](raylib.TextReplaceBetween) |**text**, **begin**, **end**, **replacement** |Replace text between two specific strings REQUIRES: strncpy() NOTE: If (replacement == NULL) removes "begin"[ ]"end" text |
|[TextReplaceBetweenAlloc](raylib.TextReplaceBetweenAlloc) |**text**, **begin**, **end**, **replacement** |Replace text between two specific strings REQUIRES: strncpy() NOTE: If (replacement == NULL) remove "begin"[ ]"end" text WARNING: Returned string must be freed by user |
|[TextInsert](raylib.TextInsert) |**text**, **insert**, **position** |Insert text in a specific position, moves all text forward WARNING: Allocated memory must be manually freed |
|[TextSubtext](raylib.TextSubtext) |**text**, **position**=0, **length**=0 | |
|[TextRemoveSpaces](raylib.TextRemoveSpaces) |**text** | |
|[TextInsertAlloc](raylib.TextInsertAlloc) |**text**, **insert**, **position** |Insert text in a specific position, moves all text forward WARNING: Allocated memory must be manually freed |
|[TextSplit](raylib.TextSplit) |**text**, **delimiter** | |
|[TextJoin](raylib.TextJoin) |**textList**, **delimiter**="" |Join text strings with delimiter REQUIRES: memset(), memcpy() |
|[TextAppend](raylib.TextAppend) |**text**, **append** |Append text at specific position and move cursor WARNING: It's up to the user to make sure appended text does not overflow the buffer! |
|[TextToUpper](raylib.TextToUpper) |**text** |Get upper case version of provided string WARNING: Limited functionality, only basic characters set TODO: Support UTF-8 diacritics (á, ñ, ü...) to upper-case, check codepoints |
|[TextToLower](raylib.TextToLower) |**text** |Get lower case version of provided string WARNING: Limited functionality, only basic characters set |
|[TextToPascal](raylib.TextToPascal) |**text** |Get Pascal case notation version of provided string WARNING: Limited functionality, only basic characters set |
|[TextToSnake](raylib.TextToSnake) |**text** |Get snake case notation version of provided string WARNING: Limited functionality, only basic characters set |
|[TextToCamel](raylib.TextToCamel) |**text** |Get Camel case notation version of provided string WARNING: Limited functionality, only basic characters set |
|[TextToInteger](raylib.TextToInteger) |**text** |Get integer value from text NOTE: This function replaces atoi() [stdlib.h] |
|[TextToFloat](raylib.TextToFloat) |**text** |Get float value from text NOTE: This function replaces atof() [stdlib.h] WARNING: Only '.' character is understood as decimal point |
|[LoadTextLines](raylib.LoadTextLines) |**text** | |
|[UnloadTextLines](raylib.UnloadTextLines) |**lines** |Unload text lines |

