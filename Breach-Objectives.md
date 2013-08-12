### The Scriptable Browser

The major objective of Breach is to implement the ExoBrowser. The ExoBrowser (not much to do with, but inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a rendering engine to implement most of the Browser functions within Javascript.

Webkit, or Blink, is written in C++ as well as V8 and NodeJS (C/C++ on top of V8). By exposing the rendering interface in NodeJS, it is theoretically possible to write most of the browser code in Javascript, relying only on V8, Webkit, and NodeJS, with a minimal amount of C++ code.

In its current version, Breach does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

The major benefit from this approach is that the resulting ExoBrowser is a fully scriptable borwser, Breach being only one possible implementation of it. We hope this will empower developers interesting in hacking their browser, and foster innovation in the browser space.

The two other main innovations of Breach are made possible thanks to the ExoBrowser. Working with a fully scriptable browser enabled us to reduce our development time at least 10x (only a few 1000s lines of HTNML/Javascript are now needed where 100Ks of C++ lines weere previously required) and iterate much more rapidly than would have ever been possible with a C++ implementation.

Don't get us wroong, we love C++. But, Javsascript, with all its drawbacks and dangers, is just a better fit for rapid prototyping. We hope this approach will inspire others to come up with new innovative browser features.

### Stacked Navigation

### Synchronized Sessions