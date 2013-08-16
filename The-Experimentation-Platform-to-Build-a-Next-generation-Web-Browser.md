From a user perspective, most of what today's web-browsers are dates back to the introduction of the tabbed browsing in 1997 ([Wikipedia: Tab (GUI)](http://en.wikipedia.org/wiki/Tab_(GUI)). At this time, we restarted our computers, the closest thing to a smartphone we had was the Apple Newton, and we were "online" only for a couple of minutes through dial-up connections. 

Despite these major contextual shifts, this legacy approach to web-browsing was never challenged. We believe it simply does not cut it anymore for today's Web where the browser is always on, always connected. It's time to experiment with new concepts.

Breach is a new Browser and more importantly a new Experimentation Platform to build a better Browser for today's Web.

- **Challenging** Challenge every assumptions we have about web browsing
- **Simple** Minimal but not minimalist, always intuitive
- **Hackable** Empower users with the ability to easily change or extend the behavior of their browser

This vision translates in two concrete milestones for the first version of Breach, as well as a set of longer-term experiments.

### The Scriptable Browser

The major objective of Breach is to implement the ExoBrowser. The ExoBrowser (not much to do with, but largely inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a web rendering engine. The main goal pursued is to move the vast majority of the Browser code from C++ to Javascript (leveraging in particular Javascript closures and syntax as well as NodeJS native capabilities such as Networking, instead of relying on a large, monolithic, and very hard to maintain or hack C++ codebase)

Webkit (or Blink), is written in C++ as well as V8 and NodeJS (C/C++ on top of V8). So it's only natural that most of existing browser implementations based on these technologies (or other similar) are naturally done in C++. This means a large amount of asynchronous networking code and native UI code (for each target platform) which is not really easy to tinker with.

Conversely, Breach aims at exposing the rendering interface in NodeJS, enabling the implementation of most of the browser using Javascript only. Breach only relies on a minimal amount of C++ and native UI code. Additionally, in the ExoBrowser everything is a WebView, actual pages of course as well as every UI control. To avoid the Javascript implementation to deal with cross platform UI implementation issues, the ExoBrowser provides a simplified view hierarchy exposed to the Javascript API (see [exo_browser.h](https://github.com/spolu/breach/blob/master/browser/ui/exo_browser.h)). This model is meant to be improved but has already proven itself powerful enough for Breach's needs.

This means that Breach UI controls are actual web pages (we even use AngularJS for most of them) communicating with a local nodeJS server through socket.IO. The NodeJS server has access in Javascript to the low-level ExoBrowser API (see [Breach: ExoBrowser API](https://github.com/spolu/breach/blob/master/API.md)) to talk to the native platform and rendering engine. This stack is much easier to tinker with and we hope will serve as an invitation to advanced users to customize and enhance the behavior of their browsers. 

In its current version, Breach's ExoBrowser does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

As we mentioned, the major benefit from this approach is that the resulting Browser is fully scriptable on top of the ExoBrowser API, Breach being only one possible implementation of it. Our current implementation of Breach helped us confirm that this approach tremendously reduced our development time. We do hope this will also empower developers interesting in hacking their browser, and foster innovation in the browser space.

*Don't get us wrong, we love C++. But, Javascript, with all its drawbacks and dangers, is just a better fit for rapid prototyping.*

### Stacked Navigation

Building Breach, we set ourselves out to provide a solution to what we call the "periodic table issue". The periodic table issue arise when you have so many open tabs that you only see the first one or two letter of each tab title (reminiscent of an actual Mendeleev periodic table of elements). In that state, the user has generally lost track of the content of its tabs and at some point, she will in all likelihood, close all her tabs in one batch in order to start a new navigation fresh.

We believe that the periodic table issue is due to an overuse of the tabs for most browsers power-users. Tabs where introduced in a time when you would surf only a couple of website for a limited amount of time (online) and literally shutdown your computer later on. Today, computers are always on, almost never restarted, and always connected. A new navigation paradigm needs to be introduced to better suit the needs of today's browsers power users.

The solution we would like to experiment with in the first version of Breach is called  **Stacked Navigation**. The Stacked Navigation really is a merge of today's tabs and browsing history. It is a continuously growing list of pages you interacted with, the most recent ones being at the top. You generally don't access old pages manually but more likely through a search interface. In other words, its a vertical, searchable list of tabs. Only, you cannot close them, and whenever you interact with one, it gets moved to the top of the stack.

### Longer-term experiments

#### Sessions, Recoverable & Synchronized




*Once more unto the breach, dear friends, once more...*