Most of what today's web-browsers are dates back to the introduction of the tabbed browsing in 1997 ([Wikipedia: Tab (GUI)](http://en.wikipedia.org/wiki/Tab_(GUI)). At this time, we restarted our computers, the closest thing to a smartphone we had was the Apple Newton, and we were "online" only for a couple of minutes through dial-up connections. Despite these major contextual shifts, this legacy approach to web-browsing was never challenged. We believe it simply does not cut it anymore for today's Web where the browser is always on, always connected. It's time to experiment with new concepts.

Breach wants to be the new Browser and more importantly the Experimentation Platform for the today's Web power-users. 

- **Challenging** Challenge every assumptions we have about web browsing
- **Simple** Minimal but not minimalist, always intuitive
- **Hackable** Empower users with the ability to easily change or extend the behavior of their browser

This vision translates in three first concrete objectives for the first version of Breach:

### The Scriptable Browser

The major objective of Breach is to implement the ExoBrowser. The ExoBrowser (not much to do with, but largely inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a web rendering engine. The main goal pursued is to move the vast majority of the Browser code from C++ to Javascript (leveraging in particular Javascript closures and syntax as well as NodeJS native capabilities such as Networking, instead of relying on a large, monolithic, and very hard to maintain or hack C++ codebase)

Webkit (or Blink), is written in C++ as well as V8 and NodeJS (C/C++ on top of V8). So, most browser implementations based on these technologies (or other similar) are naturally done in C++, with a large amount of asynchronous networking code and native UI code (for each target platform). Conversely, exposing the rendering interface in NodeJS, enables the implementation of most of the browser using Javascript only, relying on a minimal amount of C++ code.

In the ExoBrowser, everything is a WebView, actual pages as well as UI controls. To avoid the javascript implementation to deal with cross platform UI implementation issues, the ExoBrowser provides a simplified View hierarchy exposed to the Javascript API (see [exo_browser.h](https://github.com/spolu/breach/blob/master/browser/ui/exo_browser.h)). This model is meant to be improved but has already proven itself powerful enough for Breach's needs. 

In its current version, Breach's ExoBrowser does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

The major benefit from this approach is that the resulting ExoBrowser is a fully scriptable browser, Breach being only one possible implementation of it. We hope this will empower developers interesting in hacking their browser, and foster innovation in the browser space by reducing development time and easing rapid iterations (much more difficult with large amount of C++ and native code).

Don't get us wroong, we love C++. But, Javsascript, with all its drawbacks and dangers, is just a better fit for rapid prototyping. At the end, we hope this approach will inspire others to come up with new innovative browser features.

### Stacked Navigation

The most user-oriented goal of Breach is to provide a solution to what we call the "periodic table issue". The periodic table issue arise when you have so many open tabs that you only see the first one or two letter of each tab title (reminiscent of an actual Mendeleev table). In that state, the user has generally lost track of the content of its tabs and at some point, she will, in all likelihood, close all her tabs in one batch in order to start a new navigation fresh.

We believe that the periodic table issue is due to an overuse of the tabs for most browsers power-users. Tabs where introduced in a time when you would surf only a couple of website for a limited amount of time (online) and literally shutdown your computer later on. Today, computers are always on, almost never restarted, and always connected. A new navigation paradigm needs to be introduced to better suit the needs of today's browsers power users.


### Sessions, Recoverable & Synchronized


*Once more unto the breach, dear friends, once more...*