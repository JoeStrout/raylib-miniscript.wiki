## RawData

|Name | Parameters | Purpose |
|-----|------------|---------|
|[len](RawData.len) | |get the size of this RawData object in bytes |
|[resize](RawData.resize) |**bytes**=32 |resize this RawData object to the given number of bytes (default 32); new bytes are zero |
|[len=](RawData.len=) |**value** |set the size of this RawData object in bytes (same as resize) |
|[byte](RawData.byte) |**offset**=0 |get unsigned byte (0-255) at the given byte offset |
|[setByte](RawData.setByte) |**offset**=0, **value**=0 |set unsigned byte at the given byte offset |
|[sbyte](RawData.sbyte) |**offset**=0 |get signed byte (-128 to 127) at the given byte offset |
|[setSbyte](RawData.setSbyte) |**offset**=0, **value**=0 |set signed byte at the given byte offset |
|[ushort](RawData.ushort) |**offset**=0 |get unsigned 16-bit integer (0-65535) at the given byte offset |
|[setUshort](RawData.setUshort) |**offset**=0, **value**=0 |set unsigned 16-bit integer at the given byte offset |
|[short](RawData.short) |**offset**=0 |get signed 16-bit integer (-32768 to 32767) at the given byte offset |
|[setShort](RawData.setShort) |**offset**=0, **value**=0 |set signed 16-bit integer at the given byte offset |
|[uint](RawData.uint) |**offset**=0 |get unsigned 32-bit integer (0-4294967295) at the given byte offset |
|[setUint](RawData.setUint) |**offset**=0, **value**=0 |set unsigned 32-bit integer at the given byte offset |
|[int](RawData.int) |**offset**=0 |get signed 32-bit integer at the given byte offset |
|[setInt](RawData.setInt) |**offset**=0, **value**=0 |set signed 32-bit integer at the given byte offset |
|[float](RawData.float) |**offset**=0 |get 32-bit float at the given byte offset |
|[setFloat](RawData.setFloat) |**offset**=0, **value**=0 |set 32-bit float at the given byte offset |
|[double](RawData.double) |**offset**=0 |get 64-bit double at the given byte offset |
|[setDouble](RawData.setDouble) |**offset**=0, **value**=0 |set 64-bit double at the given byte offset |
|[utf8](RawData.utf8) |**offset**=0, **bytes**=-1 |get UTF-8 string from the given byte offset (bytes=-1 reads to end); stops early at a zero byte |
|[setUtf8](RawData.setUtf8) |**offset**=0, **value**="" |write a UTF-8 string at the given byte offset, truncated to fit; returns bytes written |
|[copyFrom](RawData.copyFrom) |**src**, **srcOffset**=0, **destOffset**=0, **bytes**=-1 |copy bytes from another RawData (src) into this one, returning the number of bytes copied.  With bytes=-1, copy to the end of src, or as many as fit |

