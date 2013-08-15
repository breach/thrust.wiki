1. Breach is based on both Chromium (Content API) and NodeJS, two very active opensource projects. The amount of modifications on each of these repositories needed to build Breach is relatively low, for that reason we do not maintain full branches of these trees specific to Breach but rather two simple patches that need to be applied before building Breach.

## The DEPS Directory

Applying patches is less powerful than maintaining a separate branch, for that reason, they need to be applied of specific revisions. The advantage is that they are easy to keep track of and very lightweight. Additionally the code of Breach relies on a set of API that may change over time, so a state of the source code is always contextual to the revision of Chromium and NodeJS.

The DEPS Directory exists for these reasons. It maintains a set of revision and patches needed to build the current state of the source code:
```
chromium.HEAD
chromium.patch
node.HEAD
node.patch
```

Whenever working with Breach, you must have Chromium and NodeJS checked out at the revisions specified in the DEPS directory of the Breach revision you're working on.

## Getting the Code

#### Prerequesites

We need the Chromium `depot_tools` to work with Chromium source code. Please refer to [Chromium: Install depot_tools](http://dev.chromium.org/developers/how-tos/install-depot-tools) for more informations.

1. clone `https://chromium.googlesource.com/chromium/tools/depot_tools.git` in a directory of your choice.
2. add `depot_tools` to your `PATH`: ``export PATH="$PATH":`pwd`/depot_tools``
3. you can update your `.bashrc` file to avoid adding it to the `PATH` each time you need it

#### Get Chrome Source Code

Please refer to [Chromium: Get The Code](http://dev.chromium.org/developers/how-tos/get-the-code) for more informations about checking out Chromium. We're using the git workflow.

1. `mkdir chromium && cd chromium`
2. `gclient config http://git.chromium.org/chromium/src.git --git-deps` (this may take some time)

A new `src/` directory should have been checked out in your `chromium` directory.

#### Get NodeJS Source Code

1. clone `https://github.com/joyent/node.git` in `src/third_party/`

#### Get Breach Source Code

1. clone `git@github.com:spolu/breach.git` in `src/`

#### Check out the correct Revisions

1. in `src/`, ``gclient sync -r `cat breach/DEPS/chromium.HEAD`
2. in `src/third_party/node/`, ``git reset --hard `cat ../../breach/DEPS/node.HEAD` ``

#### Apply the Patches on Chromium

You must be at the correct revision indicated in `breach/DEPS/chromium.HEAD` for this to work.

1. in `src/`, `git apply breach/DEPS/chromium.patch`

#### Apply the Patches on NodeJS

You must be at the correct revision indicated in `breach/DEPS/node.HEAD` for this to work.

1. in `third_party/node/`, `git apply ../../breach/DEPS/node.patch`

Your tree is now ready for work!

## Building Breach

We rely on Chromium cross-platform build tools (more specifically, `gyp`). Please refer to [Chromium: Linux Build Instructions](https://code.google.com/p/chromium/wiki/LinuxBuildInstructions) or [Chromium: Mac Build Instructions](https://code.google.com/p/chromium/wiki/MacBuildInstructions) for more informations.

Additionally we use `ninja` as our build system. See [Chromium: Ninja Build](https://code.google.com/p/chromium/wiki/NinjaBuild) for more informations.

#### Prerequesites

1. run `src/build/install-build-deps.sh`
2. add `export GYP_GENERATORS='ninja'` to your `PATH`
3. you can update your `.bashrc` file to avoid adding it to the `PATH` each time you build

#### Generate Build files

1. in `src/`, run `build/gyp_chromium breach/breach.gyp`
2. in `src/third_party/node`, run `./configure --ninja` or `./configure --ninja --dest-cpu ia32` on OSX

This generates all the files needed to build Breach (ninja, Makefile, XCode, ...) depending on your platform and configuration.

#### Build

1. in `src/`, run `ninja -C out/Debug breach -j1` (this may take some time)

## Updating Breach

As described above, to update Breach, you first need to update the breach tree and then update `node` and `chromium` to the HEADs and patches specified in the `DEPS` directory.

First, make sure that you haven't altered any file in `node/` or any `chromium` subdirectory as the following process will erase them.

#### Update `src/breach/`

In `src/breach/`:

1.  pull master (or another branch) `git pull origin master`

#### Update `src/third_party/node/`

In `src/third_party/node/`:

1. revert all files with: `git reset --hard HEAD`
2. update the repository: `git pull origin master`
3. checkout the `DEPS` HEAD: ``git reset --hard `cat ../../breach/DEPS/node.HEAD` ``
4. apply the associated patch: `git apply ../../breach/DEPS/node.patch`

#### Update `src/`

#### Regenerate your build files

In `src/`

1. run `build/gyp_chromium breach/breach.gyp`