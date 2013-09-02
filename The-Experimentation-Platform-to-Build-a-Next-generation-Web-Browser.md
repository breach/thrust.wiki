From a user perspective, most of what today's web-browsers are dates back to the introduction of the tabbed browsing in 1997 ([Wikipedia: Tab (GUI)](http://en.wikipedia.org/wiki/Tab_(GUI)). At this time, we restarted our computers, the closest thing to a smartphone we had was the Apple Newton, and we were "online" only for a couple of minutes through dial-up connections. 

Despite these major contextual shifts, this legacy approach to web-browsing was never challenged. We believe it simply does not cut it anymore for today's Web where the browser is always on, always connected.

Exo is a new Browser and more importantly a new Experimentation Platform to build a better Browser for today's Web.

- **Free** Open-source, and most importantly freed from any assumptions we have about web browsing
- **Usable** Disruptive but only if it's easy to use and easy to learn
- **Hackable** Empower users with the ability to easily change or extend the behaviour of their browser

Before releasing Exo as a fully-fledged browser, our goal is to run a set of experiments to explore specific concepts we find particularly interesting: 

- *Experiment 1*: [Stacked Navigation](https://github.com/spolu/breach/wiki/The-Experimentation-Platform-to-Build-a-Next-generation-Web-Browser/#stacked-navigation)
- *Experiment 2*: [Synchronized Sessions](https://github.com/spolu/breach/wiki/The-Experimentation-Platform-to-Build-a-Next-generation-Web-Browser/#dynchronized-sessions)

Each experiments will be released as a specialized browser, whose feature set is focused on the related experiment. To make this possible, we realized early on that we needed a proper testbed to try out concepts, iterate and validate them easily. Using platform-specific UI frameworks and C++ code was probably not going to cut it. So we came up with the concept of the **Scriptable Browser** which is one of Exo central innovation. We call it the *ExoBrowser*. 


### The Scriptable Browser

The first major objective of Exo is to implement the ExoBrowser. The ExoBrowser (not much to do with, but largely inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a web rendering engine. The main goal pursued is to move the vast majority of the Browser code from C++ to Javascript (leveraging in particular Javascript closures and syntax as well as NodeJS native capabilities such as Networking).

The basic motivation behind the ExoBrowser is the realization that, building a browser, we have at our disposal a Javascript Engine as well as an HTML Rendering engine. So why should we go through the trouble of building the browser itself using C++? Why not "bootstrap" it and built it out of its own available technologies? That's exactly what the ExoBrowser wants to enable.

```txt
[Chromium Architecture]
  
  (Platform)        #   (Browser Implementation)
+----------------+  #  +-----------------------+
|  Content API   +-----+     Chrome (C++)      |
+----+-----------+  #  +-----------------------+
     |              #     |       |        |
+----+---+  +----+  #  +-----+ +-----+ +-------+
| Webkit +--+ v8 |  #  | GTK | | Win | | Cocoa |
+--------+  +----+  #  +-----+ +-----+ +-------+

`vs.`

[ExoBrowser Architecture]

             (Platform)                  #   (Browser Implementation)
+----------------+ +------------------+  #  +-----------------------+
|  Content API   +-+ ExoBrowser (C++) |-----+  Web Views (HTML/JS)  |
+----+-----------+ +--------------+---+  #  +-----------------------+
     |                   (JS API) |      #             | (Net)      
+----+---+  +----+ +--------------|---+  #  +-----------------------+
| Webkit +--+ v8 +-+    NodeJS    +---+-----+   Local Server (JS)   |
+--------+  +----+ +------------------+  #  +-----------------------+
```

The ExoBrowser only relies on a minimal amount of C++ and native UI code. Additionally, everything is a WebView, actual pages as well as every UI control. To avoid having to deal with cross platform UI  implementation issues in Javascript, the ExoBrowser provides a simplified view hierarchy exposed through its Javascript API (see [exo_browser.h](https://github.com/spolu/breach/blob/master/browser/ui/exo_browser.h)). This model is meant to be improved but has already proven itself powerful enough for Exo's 1st Experiment needs.

This means that Exo UI controls are actual web pages (we even use AngularJS for most of them) communicating with a local nodeJS server through socket.IO. The NodeJS server has access in Javascript to the low-level ExoBrowser API (see [ExoBrowser JS API Specification](https://github.com/spolu/breach/blob/master/API.md)) to talk to the native platform and rendering engine. This stack is much easier to tinker with and we hope will serve as an invitation to advanced users to customize and enhance the behavior of their browsers. 

In its current version, the ExoBrowser does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

As we mentioned, the major benefit from this approach is that the resulting Browser is fully scriptable on top of the ExoBrowser API. Exo's experiments as well as Exo itself, are only some possible implementations of it that are very easy to hack with. Our current implementation of Exo's 1st Experiment helped us confirm that this approach tremendously reduced our development time. We do hope this will also empower developers interested in hacking their browser, and foster innovation in the browser space.

The source code of the first version of the ExoBrowser is available and already powers Exo's 1st Experiment. It can be built from the sources ([Building & Updating Exo](https://github.com/spolu/breach/wiki/Building-&-Updating-Breach)). It will also be available as a binary as part of the first Experiment release (see [Exp.1: Stacked Navigation](https://github.com/spolu/breach/wiki/Exp.1:-Stacked-Navigation))

### Experiments

This is a non-exhaustive list of experiments for Exo that we'd like to build on top of the ExoBrowser. Please do not hesitate to get in touch if you're particularly interested by one.

#### Stacked Navigation

The Stacked Navigation is an attempt to solve the issues that arise when you open too many tables. The Stacked Navigation is somewhere between today's tabs and browsing history. It is a vertical list of pages you interacted with, the most recent ones being at the top. 

See [Exp.1: Stacked Navigation](https://github.com/spolu/breach/wiki/Exp.1:-Stacked-Navigation)

#### Synchronized Sessions

A session is the ability to save and restore as well as have multiple independent instances of the entire state of the browser (navigation, history, cookies). Additionally we would like to explore the synchronization of these sessions (cookies included) across devices.

See [Exp.2: Synchronized Sessions](https://github.com/spolu/breach/wiki/Exp.2:-Synchronized-Sessions)

### Conclusion

We're very excited by the possibilities opened by the ExoBrowser. We've already used it quite extensively working on Exo's first experiment and we are very pleased with how it helped us create a fully custom Browser from scratch and how easy it is to modify the behaviour of the resulting browser. We hope it will get some people excited as well, and play a role as enabler for them to customize or build entire new browsing experiences.

#### Building from the Source Code

You can already build the current development version of the ExoBrowser. Please refer to [Building & Updating Exo](https://github.com/spolu/breach/wiki/Building-&-Updating-Breach).

#### Getting Invovled

We're currently actively developing Exo. We're looking for as much feedback as we can as well as developers interested in tinkering with the ExoBrowser concept. Please get in touch on our mailing list: [exo-dev](https://groups.google.com/forum/#!forum/exo-dev) or on IRC (Freenode, #exobrowser).