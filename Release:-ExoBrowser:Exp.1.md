- *OSX [ia32]* [exo_browser-v0.1.exp1-osx-ia32.zip](http://bit.ly/1ec5MYP) (32,7 MB)
- *Linux [x64]* [exo_browser-v0.1.exp1-linux-x64.tar.gz](http://bit.ly/15g43Mv) (122,0 MB)

#### The ExoBrowser Platform

The ExoBrowser is a scriptable platform designed to ease the experimentation with new concepts for the Web Browser.

- **Free** Open-source, and Free
- **Usable** Innovative but only if it's easy to use and easy to learn
- **Hackable** Lets users easily change or extend the behaviour of their browser

The ExoBrowser exposes its API (parts of the Chromium Content API + a Simple View Model) in Javascript and enables the implementation of a fully functional browser entirely out of it (as a Javascript/HTML/CSS app)

See [The Experimentation Platform to Build a Next Generation Browser](http://spolu.github.io/exo_browser/2013/09/05/the-experimentation-platform-to-build-a-next-generation-web-browser.html)

#### Exp.1: Stacked Navigation

The 1st Experiment explores the concept of Stacked Navigation:

```
Vertical list of tabs / LRU Ordered
Pin/Unpin Tabs at the top of the Stack
Search in opened tabs
```

See [Exp.1: Stacked Navigation](https://github.com/spolu/exo_browser/wiki/Exp.1:-Stacked-Navigation)

![Stacked Navigation Screenshot](https://f.cloud.github.com/assets/15067/1078722/b7909be6-1531-11e3-837b-1764eab48739.png)

Quick Intro to the Experiment: [slides](http://slid.es/stanislaspolu/exo_browser-exp1)

#### Hacking with the ExoBrowser

You can **dump** the Javascript code of the experiment locally, **modify** it, and **interpret** it directly with the ExoBrowser executable.

*On Mac OS X*:
{% highlight bash %}
$ ./ExoBrowser.app/Contents/MacOS/ExoBrowser --dump-app
$ cd app/
...
$ open ExoBrowser.app --args --raw app/index.js
{% endhighlight %}

*On Linux*:
{% highlight bash %}
$ ./exo_browser --dump-app
$ cd app/
...
$ ./exo_browser --raw app/index.js
{% endhighlight %}

See the [ExoBrowser JS API Specification](https://github.com/spolu/exo_browser/blob/master/API.md)
