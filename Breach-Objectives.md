### Scriptable Browser

The major objective of Breach is to implement the ExoBrowser. The ExoBrowser (not much to do with, but inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a rendering engine to implement most of the Browser functions within Javascript.

Webkit, or Blink, is written in C++ as well as V8 and NodeJS (C/C++ on top of V8). By exposing the rendering interface in NodeJS, it is theoretically possible to write most of the browser code in Javascript, relying only on V8, Webkit, and NodeJS, with a minimal amount of C++ code.

In its current version, Breach does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

### Stacked Navigation

### Synchronized Sessions