# Optional local formula rendering — TMI Lite+ 2.10

Document version 2.10

Unicode formula display and the PNG/JPEG/BMP/GIF image viewer work without
MicroTeX. Graphical formula viewing is optional and entirely local: no AI or
remote rendering service is used.

TMI Lite+ does **not** distribute MicroTeX binaries, fonts or resources.
The application includes only its Delphi loading interface. MicroTeX and its
dependencies remain separate components with their own upstream licenses.

## Install an optional renderer

The supported interface is `TMILiteMath.dll` (Windows x64), exporting the
`RenderFormula` C function implemented by the small adapter below. A random
MicroTeX DLL is not interchangeable: upstream MicroTeX exposes a C++ API.

1. Build the adapter from [MicroTeXAdapter-source.zip](MicroTeXAdapter-source.zip).
   This archive contains only the adapter/build recipe, not third-party code.
2. Place its output and the upstream resource directory beside the application:

   ```text
   TMILitePlus.exe
   MicroTeX/
     TMILiteMath.dll
     res/
       .clatexmath-res_root
       fonts/
       greek/
       cyrillic/
       ...remaining upstream resource files...
   ```

3. Keep the resource tree intact, including its upstream license files.
4. Restart TMI Lite+. Completed new live formula blocks render automatically.
   Reload previews only the newest 3 graphic occurrences across LaTeX, Mermaid
   and Visualize by default. Change **Graphic previews at reload** in
   Configuration, or `[Conversation] HistoryGraphicPreviewLimit` in the local
   INI; 0 disables automatic history graphics. Older formulas remain readable
   as text and can be rendered manually. The limit applies at the next reload,
   not to new live messages.
   **Open formula** opens the cached image in the separate viewer with
   fit/original size, zoom and **Copy image** clipboard controls.
   The module is loaded when a formula first needs rendering, not just because
   the application starts. Resizing or reopening a preview reuses its bitmap.

Previews are local and temporary. The original text/Unicode formula remains
available. Full Load does not
render all historical formulas. An unsupported or failed render reports its
error rather than silently selecting another rendering engine.

Without these files there is no formula-view link. Unsupported TeX remains
visible as its original text. Installing MicroTeX does not change AI behavior,
token counts, or the existing account limits.

## Build the adapter

Prerequisites: CMake and a **64-bit MinGW-w64** toolchain providing `g++` and
`gmake` on PATH. Tested with GCC 13.2.0. Run `Build.ps1` from the extracted
adapter sources. It downloads:

- [MicroTeX](https://github.com/NanoMichael/MicroTeX), revision
  `0e3707f6dafebb121d98b53c64364d16fefe481d`;
- [tinyxml2](https://github.com/leethomason/tinyxml2), version 10.0.0.

Review their license and font-license files before any redistribution of a
renderer you build. The script builds only the optional DLL and prints the
paths to the DLL/resources; it does not modify a TMI Lite+ installation.
The CMake recipe scopes upstream GDI definitions to their namespace to avoid
a MinGW COM `Font` naming conflict. No browser, WebView or TeX installation is
required at runtime.

## Viewer behavior

The non-modal viewer offers Fit, 100%, zoom in, zoom out and Copy image. It owns its image
and closing it does not refresh the conversation. Image data is read only on
click; network images are downloaded only then, with a 64 MB encoded-file
limit. Other image formats still use the Windows default application.

Formula conversion is a supported TeX subset, not a complete TeX engine. A
renderer error is shown in the viewer without changing the source message.
