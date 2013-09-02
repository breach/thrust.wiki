From a user perspective, most of what today's web-browsers are dates back to the introduction of the tabbed browsing in 1997 ([Wikipedia: Tab (GUI)](http://en.wikipedia.org/wiki/Tab_(GUI)). At this time, we restarted our computers, the closest thing to a smartphone we had was the Apple Newton, and we were "online" only for a couple of minutes through dial-up connections. 

Despite these major contextual shifts, this legacy approach to web-browsing was never challenged. We believe it simply does not cut it anymore for today's Web where the browser is always on, always connected.

Exo is a new Browser and more importantly a new Experimentation Platform to build a better Browser for today's Web.

- **Free** Open-source, and most importantly freed from any assumptions we have about web browsing
- **Usable** Disruptive but only if it's easy to use and easy to learn
- **Hackable** Empower users with the ability to easily change or extend the behaviour of their browser

Before releasing Exo as a full-fledged browser, our goal is to run a set of experiments to explore specific concepts we find particularly interesting: 

- *Experiment 1*: **Stacked Navigation**
- *Experiment 2*: **Synchronized Sessions**. 

Each experiments will be released as a specialized browser, whose feature set is focused on the related experiment. To make this possible, we realized early on that we needed a proper testbed to try out concepts, iterate and validate them easily. Using platform-specific UI frameworks and C++ code was probably not going to cut it. So we came up with the concept of the  **Scriptable Browser**, we call it the *ExoBrowser*. 


### The Scriptable Browser

The first major objective of Exo is to implement the ExoBrowser. The ExoBrowser (not much to do with, but largely inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a web rendering engine. The main goal pursued is to move the vast majority of the Browser code from C++ to Javascript (leveraging in particular Javascript closures and syntax as well as NodeJS native capabilities such as Networking), instead of relying on a large, monolithic, and very hard to maintain or hack C++ codebase.

The basic motivation behind the ExoBrowser is the realization that, building a browser, we have at our disposal a Javascript engine as well as an HTML Rendering engine. So why should we go through the trouble of building the browser using C++? Why not "bootstrap" it and built it out of its own available technnologies? That's exactly what the ExoBrowser wants to enable.

The ExoBrowser aims at exposing the rendering interface in NodeJS, enabling the implementation of most of the browser using Javascript only. It only relies on a minimal amount of C++ and native UI code. Additionally, in the ExoBrowser everything is a WebView, actual pages of course as well as every UI control. To avoid the Javascript implementation to deal with cross platform UI implementation issues, the ExoBrowser provides a simplified view hierarchy exposed to the Javascript API (see [exo_browser.h](https://github.com/spolu/breach/blob/master/browser/ui/exo_browser.h)). This model is meant to be improved but has already proven itself powerful enough for Exo's needs.

This means that Exo UI controls are actual web pages (we even use AngularJS for most of them) communicating with a local nodeJS server through socket.IO. The NodeJS server has access in Javascript to the low-level ExoBrowser API (see [ExoBrowser JS API Specification](https://github.com/spolu/breach/blob/master/API.md)) to talk to the native platform and rendering engine. This stack is much easier to tinker with and we hope will serve as an invitation to advanced users to customize and enhance the behavior of their browsers. 

In its current version, the ExoBrowser does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

As we mentioned, the major benefit from this approach is that the resulting Browser is fully scriptable on top of the ExoBrowser API, Exo being only one possible implementation of it. Our current implementation of Exo helped us confirm that this approach tremendously reduced our development time. We do hope this will also empower developers interesting in hacking their browser, and foster innovation in the browser space.

*Don't get us wrong, we love C++. But, Javascript, with all its drawbacks and dangers, is just a better fit for rapid prototyping.*


### Experiments

This is a non extensive list of experiments for Exo that we'd like to build on top of the ExoBrowser. Please do not hesitate to get in touch if you're particularly interested by one.

#### Stacked Navigation

The Stacked Navigation is an attempt to solve the issues that arise when you open too many tables. The Stacked Navigation is somewhere between today's tabs and browsing history. It is a vertical list of pages you interacted with, the most recent ones being at the top. 

See **Stacked Navigation**: https://github.com/spolu/breach/wiki/Exp.1:-Stacked-Navigation

#### Sessions, Recoverable & Synchronized

A session is the ability to save and restore as well as have multiple independent instances of the entire state of the browser (navigation, history, cookies). 

See **Sessions**: https://github.com/spolu/breach/wiki/Exp.2:-Sessions

### Conclusion

#### Alpha Version

The alpha version of Exo will be available here: Mac OS X - [link to come] / Linux - [link to come]

#### Building from the Source Code

You can already build the current development version of Exo. Please refer to [Building & Updating Exo](https://github.com/spolu/breach/wiki/Building-&-Updating-Breach).

#### Getting Invovled

We're currently actively developing Exo. We're looking for as much feedback as we can as well as developers interested in tinkering with the ExoBrowser concept. Please get in touch on our mailing list: [breach-dev](https://groups.google.com/forum/#!forum/breach-dev) or on IRC (Freenode, #exobrowser).