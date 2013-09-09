- **Status**: Under active development
- **First Build Availability**: 2013/09/11

We want to provide a solution to what we call the "periodic table issue". The periodic table issue arises when you have so many open tabs that you only see the first one or two letters of each tab title (reminiscent of an actual Mendeleev periodic table of elements). In that state, the user has generally lost track of the content of its tabs and at some point, she will in all likelihood, close all her tabs in one batch in order to start a new navigation fresh.

We believe that the periodic table issue is due to an overuse of the tabs for most browsers power-users. Tabs were introduced in a time when you would surf only a couple of website for a limited amount of time (online) and literally shutdown your computer later on. Today, computers are always on, almost never restarted, and always connected. A new navigation paradigm needs to be introduced to better suit the needs of today's browsers power users.

The solution we would like to experiment is called  **Stacked Navigation**. The Stacked Navigation is a cross product between today's tabs and browsing history. It is a vertical list of pages you interacted with, the most recent ones being at the top. You generally don't access old pages manually but more likely through a search interface. In other words, its a vertical, searchable list of tabs. Whenever you interact with one, it gets moved to the top of the stack.

```
Vertical list of tabs / LRU Ordered
Pin/Unpin Tabs at the top of the Stack
Search in opened tabs
```

It provides two main enhancement. First, the set of open tabs requires less maintenance by the user. It does not need to be "curated" anymore, the most useful tabs (the least recently used) are always close. Then, it exposes more directly to the user the power of the search in its current session history.

We believe it's only by building it that we will be able to assess its usefulness. The Stacked Navigation is currently under development as the ExoBrowser's 1st Experiment. You can find below an initial screenshot (no UI design work yet).

![Stacked Navigation Screenshot](https://f.cloud.github.com/assets/15067/1078722/b7909be6-1531-11e3-837b-1764eab48739.png)
