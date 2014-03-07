## Build Environment:

The minimum you'll need is an environment with [rake](http://rake.rubyforge.org/) and git.  That's enough to build and test an "unpacked" version of the extension in Chrome.

To produce packaged extension files for Chrome (.crx), Firefox (.xpi), and Safari (.safariextz), you'll need additional tools.
* For Chrome: zip
* For Firefox: [Mozilla Add-Ons SDK](https://developer.mozilla.org/en-US/Add-ons/SDK)
* For Safari: [Safari Developer license](https://developer.apple.com/devcenter/safari/index.action), [tweaked version of xar](https://github.com/mackyle/xar)

### Rake Build Tasks

The main extension files are stored in the src/ext directory.  Support files are in src/dev, and required third-party libraries are in the src/lib.  Each browser has a set of configuration files that are stored in src/config.

The default rake task (run as just "rake") will attempt to build packaged extension files for all three browsers.  You can also do just `rake chrome:build` or similar for Firefox and Safari (run "rake -T" for a full list).  The `config.rb` file contains information that gets inserted into the browser manifest files during build (version number, css files to include, etc.).

### Deployment

[aiannacc](https://github.com/aiannacc) handles deployment through the Chrome store and on [gokosalvager.com](https://gokosalvager.com:8888/index.html).  He'll probably be happy to redeploy with whatever changes you make, but you're also welcome to fork and distribute elsewhere.

Version and deployment server can be changed in `config.rb`.  The `deploy` task generates the new version, uploads it to the server, and updates the files that point to the latest version.  Firefox and Safari use these files to check for updates.  Note that auto-updating is off by default in Safari.

## Extension Modules:

Salvager works by modifying objects in Goko's existing Javascript namespace.  This is, to put it bluntly, a horrible programming environment.

### The load order problem:

Goko's initialization code involves a lot of asynchronous queries and [Callback Hell](http://callbackhell.com/).  While this is faster than doing everything synchronously, it means that the order in which objects are instantiated isn't consistent.  Much of the client's erratic behavior (login errors, games not starting, etc.) is caused by code that doesn't properly account for the variation in run order that this asynchronous environment produces.

The problem is even worse for Salvager, which runs in Goko's Javascript namespace and modifies the existing Javascript objects.  This is something that browser extensions aren't really meant to do, and the browser-specific hacks that is uses make the load order even more unreliable.

Unreliable load order is a problem when modifying existing code.  For example, to display custom avatars, Salvager overrides Goko's `FS.AvatarHelper.loadAvatarImage()` function.  If Salvager instantiates this function before Goko does, Goko's version will override Salvager's.

### Salvager's modular solution:

Salvager's solution is the module_loader.js class.  It's an amateur's attempt to impose some sanity on the extension-modified asynchronous Javascript world by:

1. Specifying a synchronous load order for the extension modules
2. Specifying each module's JS and DOM dependencies
3. Encapsulating Goko-dependent code in each module's load() method

First, the module load order is specified in module_loader.js:
```
var modNames = [
    'settingsDialog',
    // ... 
    'avatars',
    // ...
];
```
The Avatars module's `load()` function won't run until after the Settings module's `load()` finishes.  Cross-module dependencies should be kept to minimum in any case, but this provides a synchronous framework for handling them when they do come up.

Second, the avatars.js file, contains a list of specific dependencies:
```
mod.dependencies = [
    'Goko.Player.AvatarLoader',
    'Goko.Player.preloader',
    'FS.AvatarHelper',
    '.fs-rs-logout-row',
    'FS.LaunchScreen.View.Container'
];
```
So the Avatars module waits to run until Goko has instantiated its JS objects: `Goko.Player.AvatarLoader`, etc.  It also waits until an element identified by jQuery as `$(".fs-rs-logout-row")` has been added to the DOM.

Giving up asynchronous loading gives Salvager a small performance hit, but ensures that the modifications in the Avatars module are indifferent to the order and speed at which the Goko Javascript instantiates its objects.  Since Salvager doesn't perform any resource intensive or high-latency tasks, you'll probably never notice the hit.

## Conventions

### Code Style

Please try to more or less adhere to [jslint](http://www.jslint.com/) standards and include a `use strict;` line.  When you do deviate, please add a ``/*jslint`` header line and make sure your code passes jslint checking.  Most major text editors and IDEs have plugins for this purpose.

The existing code may seem to follow some quirky and half-implemented conventions, like building the DOM dynamically with jQuery instead of blocks of HTML and using angularJS in some but not all of its UIs.  These are mostly accidents of history.  There's no need to conform to these apparent conventions as long as your code is readable.

### Branch Management

We're pretty much following the [Feature Branch
Workflow](https://www.atlassian.com/git/workflows#!workflow-feature-branch) model. Among other things, this means that the master branch should always be a working, deployable version.  In brief:

1. Create a new branch from master
2. Make and test your changes locally
3. Create a pull request that merges your branch into master
4. Ask another collaborator to verify your changes and handle the pull request