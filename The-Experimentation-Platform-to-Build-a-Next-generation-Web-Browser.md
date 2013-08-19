From a user perspective, most of what today's web-browsers are dates back to the introduction of the tabbed browsing in 1997 ([Wikipedia: Tab (GUI)](http://en.wikipedia.org/wiki/Tab_(GUI)). At this time, we restarted our computers, the closest thing to a smartphone we had was the Apple Newton, and we were "online" only for a couple of minutes through dial-up connections. 

Despite these major contextual shifts, this legacy approach to web-browsing was never challenged. We believe it simply does not cut it anymore for today's Web where the browser is always on, always connected.

Breach is a new Browser and more importantly a new Experimentation Platform to build a better Browser for today's Web.

- **Free** Open-source, and most importantly freed from any asumptions we have about web browsing
- **Usable** Disruptive but only if it's easy to use and easy to learn
- **Hackable** Empower users with the ability to easily change or extend the behavior of their browser

This vision translates in two concrete milestones for the alpha version of Breach, as well as a set of longer-term experiments.

### The Scriptable Browser

The major objective of Breach is to implement the ExoBrowser. The ExoBrowser (not much to do with, but largely inspired by the [ExoKernel](http://en.wikipedia.org/wiki/Exokernel)) aims at embedding NodeJS on top of a web rendering engine. The main goal pursued is to move the vast majority of the Browser code from C++ to Javascript (leveraging in particular Javascript closures and syntax as well as NodeJS native capabilities such as Networking), instead of relying on a large, monolithic, and very hard to maintain or hack C++ codebase.

Webkit (or Blink), is written in C++ as well as V8 and NodeJS (C/C++ on top of V8). So it's only natural that most of existing browser implementations based on these technologies (or other similar) are done in C++. This means a large amount of asynchronous networking code and native UI code (for each target platform) which is not really easy to tinker with.

Conversely, Breach aims at exposing the rendering interface in NodeJS, enabling the implementation of most of the browser using Javascript only. Breach only relies on a minimal amount of C++ and native UI code. Additionally, in the ExoBrowser everything is a WebView, actual pages of course as well as every UI control. To avoid the Javascript implementation to deal with cross platform UI implementation issues, the ExoBrowser provides a simplified view hierarchy exposed to the Javascript API (see [exo_browser.h](https://github.com/spolu/breach/blob/master/browser/ui/exo_browser.h)). This model is meant to be improved but has already proven itself powerful enough for Breach's needs.

This means that Breach UI controls are actual web pages (we even use AngularJS for most of them) communicating with a local nodeJS server through socket.IO. The NodeJS server has access in Javascript to the low-level ExoBrowser API (see [Breach ExoBrowser JS API Specification](https://github.com/spolu/breach/blob/master/API.md)) to talk to the native platform and rendering engine. This stack is much easier to tinker with and we hope will serve as an invitation to advanced users to customize and enhance the behavior of their browsers. 

In its current version, Breach's ExoBrowser does not directly exposes the rendering engine interfaces to nodeJS but the Chromium Content API (see [Chromium: Content API](http://www.chromium.org/developers/content-module/content-api)) which provides a solid multi-process architecture to build upon.

The basic motivation behind the ExoBrowser is the realisation that, building a browser, we have at our disposal a Javascript engine as well as an HTML Rendering engine/ So why go through the trouble of building the browser using C++? Why not "bootstrap" it and built it out of its own available technnologies? That's exactly what the ExoBrowser aims at enabling.

As we mentioned, the major benefit from this approach is that the resulting Browser is fully scriptable on top of the ExoBrowser API, Breach being only one possible implementation of it. Our current implementation of Breach helped us confirm that this approach tremendously reduced our development time. We do hope this will also empower developers interesting in hacking their browser, and foster innovation in the browser space.

*Don't get us wrong, we love C++. But, Javascript, with all its drawbacks and dangers, is just a better fit for rapid prototyping.*

### Stacked Navigation

Building Breach, we set ourselves out to provide a solution to what we call the "periodic table issue". The periodic table issue arise when you have so many open tabs that you only see the first one or two letter of each tab title (reminiscent of an actual Mendeleev periodic table of elements). In that state, the user has generally lost track of the content of its tabs and at some point, she will in all likelihood, close all her tabs in one batch in order to start a new navigation fresh.

We believe that the periodic table issue is due to an overuse of the tabs for most browsers power-users. Tabs where introduced in a time when you would surf only a couple of website for a limited amount of time (online) and literally shutdown your computer later on. Today, computers are always on, almost never restarted, and always connected. A new navigation paradigm needs to be introduced to better suit the needs of today's browsers power users.

The solution we would like to experiment with in the first version of Breach is called  **Stacked Navigation**. The Stacked Navigation really is a merge of today's tabs and browsing history. It is a continuously growing list of pages you interacted with, the most recent ones being at the top. You generally don't access old pages manually but more likely through a search interface. In other words, its a vertical, searchable list of tabs. Only, you cannot close them, and whenever you interact with one, it gets moved to the top of the stack.

It provides two main enhancement. First, the set of open tabs does not need to be "maintained" or "curated" anymore, open a tab and leave it alone. Then, it exposes more directly to the user the power of the search in its own browsing history.

When you dig a little further into this concept, you realize that a page (an open web view) is a current web page as well as a navigation history. The Stacked Navigation works on pages (the last status of the web view), but its search must be applied on the associated navigation entries so that it covers all the websites visited by the user. Additionally, a page should be able to expose its navigation history to the user.

We believe it's only by building it that we will be able to assess its usefulness. The Stacked Navigation is currently under development and we'll post screenshots as soon as we'll have them ready. We hope to have a working version in the first alpha version of Breach.

### Longer-term experiments

This is a non extensive list of experiments we'd like to build on top of Breach. Their description is very succinct for now. Please do not hesitate to get in touch if you're particularly interested by one.

#### Sessions, Recoverable & Synchronized

We use web browser for almost everything today. We believe that it would be very useful to have separable sessions available in the Browser. A session would store the state of the Browser: Stacked Navigation state (and therefore history), and more importantly Cookies. This would allow to have multiple sessions per users (let say one for work, one for a side project, and one for personal stuff). Once that sessions are available, we can even envision synchronizing them over the network (or maybe the user's mobile phone) to keep them up to date on every device she interacts with.

### Conclusion

#### Alpha Version

The alpha version of Breach will be available here: Mac OS X - [link to come] / Linux - [link to come]

#### Building from the Source Code

You can already build the current development version of Breach. Please refer to [Building & Updating Breach](https://github.com/spolu/breach/wiki/Building-&-Updating-Breach).

#### Getting Invovled

We're currently actively developing Breach. We're looking for as much feedback as we can as well as developers interested in tinkering with the ExoBrowser concept. Please get in touch on our mailing list: [breach-dev](https://groups.google.com/forum/#!forum/breach-dev) or on IRC (Freenode, #breach).


*Once more unto the breach, dear friends, once more...*