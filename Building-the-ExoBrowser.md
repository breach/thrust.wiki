1. The ExoBrowser is based on both Chromium (Content API) and Node.JS, two very active opensource projects. To be able to properly integrate these two projects, we have to apply a few modifications to each. To keep track of these modifications, we use a patch for the `chromium` repository (as we only alter a few files) and a specific forked branch for `node`.

## The DEPS Directory

The source code of the ExoBrowser being valid only in the context of `chromium` and `node`, for any given version of the ExoBrowser we need to be able to know which commit to checkout in both repositories. The DEPS Directory exists for this reason. It maintains a set of revision and patches needed to build the current state of the source code:
```txt
chromium.HEAD         # the commit to use for `chromium`
chromium.patch        # the patch to apply there
node_exo_browser.HEAD # the commit to use for the exo_browser branch of `node`
node.HEAD             # used internally to know on which commit of `node` the `exo_browser` branch is based
```

Whenever working with the ExoBrowser, you must have Chromium and NodeJS checked out at the revisions specified in the DEPS directory of the ExoBrowser revision you're working on.

## Getting the Code

#### Prerequesites

We need the Chromium `depot_tools` to work with Chromium source code. Please refer to [Chromium: Install depot_tools](http://dev.chromium.org/developers/how-tos/install-depot-tools) for more informations.

1. clone `https://chromium.googlesource.com/chromium/tools/depot_tools.git` in a directory of your choice.
2. add `depot_tools` to your `PATH`: ``export PATH="$PATH":`pwd`/depot_tools``
3. you can update your `.bashrc` file to avoid adding it to the `PATH` each time you need it

#### Get Chrome Source Code

Please refer to [Chromium: Get The Code](http://dev.chromium.org/developers/how-tos/get-the-code) for more informations about checking out Chromium. We're using the git workflow.
node.patch

1. `mkdir chromium && cd chromium`
2. `gclient config http://git.chromium.org/chromium/src.git --git-deps` (this may take some time)
3. `gclient sync`

A new `src/` directory should have been checked out in your `chromium` directory.

#### Get NodeJS Source Code

1. in `src/third_party/` run `git clone -b exo_browser https://github.com/spolu/node.git`

#### Get the ExoBrowser Source Code

1. clone `git@github.com:spolu/exo_browser.git` in `src/`

#### Check out the correct Revisions

1. in `src/`, ``gclient sync -r `cat exo_browser/DEPS/chromium.HEAD` ``
2. in `src/third_party/node/`, ``git reset --hard `cat ../../exo_browser/DEPS/node.HEAD` ``

#### Apply the Patches on Chromium

You must be at the correct revision indicated in `exo_browser/DEPS/chromium.HEAD` for this to work.

1. in `src/`, `git apply exo_browser/DEPS/chromium.patch`

*Your tree is now ready for work!*

## Building the ExoBrowser

We rely on Chromium cross-platform build tools (more specifically, `gyp`). Please refer to [Chromium: Linux Build Instructions](https://code.google.com/p/chromium/wiki/LinuxBuildInstructions) or [Chromium: Mac Build Instructions](https://code.google.com/p/chromium/wiki/MacBuildInstructions) for more informations.

Additionally we use `ninja` as our build system. See [Chromium: Ninja Build](https://code.google.com/p/chromium/wiki/NinjaBuild) for more informations.

#### Prerequesites

1. run `src/build/install-build-deps.sh`
2. add `export GYP_GENERATORS='ninja'` to your `PATH`
3. you can update your `.bashrc` file to avoid adding it to the `PATH` each time you build

#### Generate Build files

1. in `src/`, run `build/gyp_chromium exo_browser/exo_browser.gyp`
2. in `src/third_party/node`, run `./configure --ninja` or `./configure --ninja --dest-cpu ia32` on OSX

This generates all the files needed to build the ExoBrowser (ninja, Makefile, XCode, ...) depending on your platform and configuration.

#### Build

1. in `src/`, run `ninja -C out/Debug exo_browser -j1` (this may take some time)

## Updating the ExoBrowser

As described above, to update the ExoBrowser, you first need to update the ExoBrowser tree and then update `node` and `chromium` to the HEADs and patches specified in the `DEPS` directory.

First, make sure that you haven't altered any file in the `src/third_party/node/` or `src/` subdirectories as the following process will erase them.

#### Update `src/exo_browser/`

In `src/exo_browser/`:

1.  pull master (or another branch) `git pull origin master`

#### Update `src/third_party/node/`

In `src/third_party/node/`:

1. fetch the `exo_browser` branch objects: `git fetch origin exo_brower`
3. checkout the `DEPS` HEAD: ``git reset --hard `cat ../../exo_browser/DEPS/node_exo_browser.HEAD` ``

#### Update `src/`

1. revert all files with: `git reset --hard HEAD`
2. in `src/`, ``gclient sync -r `cat exo_browser/DEPS/chromium.HEAD` ``
3. in `src/`, `git apply exo_browser/DEPS/chromium.patch`

#### Regenerate your build files

In `src/`

1. run `build/gyp_chromium exo_browser/exo_browser.gyp`