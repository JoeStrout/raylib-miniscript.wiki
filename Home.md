Welcome to the raylib-miniscript wiki!

The intent here is to have a page for every API provided by raylib-miniscript.  Most of those are in the `raylib` module, though we have a couple of extra modules like `file` and `http` which many users might need.

We'll auto-generate those pages initially from the source code, but then we can all contribute additional notes, examples, etc. on a per-function basis.

Here are some example links: [RawData](RawData), [http](http).

## Implementation Notes

GitHub wiki does not support any sort of folders in identifying pages; every page must have a globally unique filename.  So, even though we sort files into folders under the hood (for our own sanity), we'll name files by these rules:

- An "overview" page for any section is just the section name plus ".md", e.g. `http.md`, `RawData.md`, `RMath.md`, etc.
- Any particular function should be prefixed with whatever class or module it's found in, in actual use, which is `raylib.` for all the standard Raylib functions, or `http.` for the HTTP methods, etc.
- Link to these with the file name (minus extension), e.g. "http.post" to link to the `http.post` page.
