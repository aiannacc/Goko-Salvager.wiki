This page has technical instructions for building the extension and making changes and contributions.  Feel free to modify it or suggest changes.

## Build Environment

The minimum you'll need is an environment with [rake](http://rake.rubyforge.org/).  That's actually enough to build and test an "unpacked" version of the extension in Chrome.  Like so:

1. Download the source files (or `git clone` this repository)
2. Run `rake chrome:build` from the source files' directory

This will assemble the extension files into the `build/chrome` directory.  To install it Turn on "Developer Mode" on Chrome's Extensions page and then click "Load unpacked extension..." and open the build/chrome directory.

To produce packaged extension files for Chrome (.crx), Firefox (.xpi), and Safari (.safariextz), you'll need additional tools.
* For Chrome: zip
* For Firefox: [Mozilla Add-Ons SDK](https://developer.mozilla.org/en-US/Add-ons/SDK)
* For Safari: [Safari Developer license](https://developer.apple.com/devcenter/safari/index.action), [tweaked version of xar](https://github.com/mackyle/xar)

### Rake Tasks

The main extension files are stored in the src/ext directory.  Support files are in src/dev, and required third-party libraries are in the src/lib.  Each browser has a set of configuration files that are stored in src/config.

There are rake build tasks for each browser (e.g. `rake firefox:build`), as well as build cleaning and deployment tasks (run `rake -T` for a full list).  The default task (run just `rake`) attempts to builds packaged versions of the extension for all three browsers.

### Deployment

Currently [aiannacc](https://github.com/aiannacc) handles deployment through the Chrome store and on [the deployment server](https://gokosalvager.com:8888/index.html).  After some unpromising initial attempts, he [gave up on deploying through the Firefox Store](https://github.com/aiannacc/Goko-Salvager/issues/147), but if someone else wants to take a crack at this or the Safari store, he certainly wouldn't object.

The versions that can be downloaded from the deployment server must be manually installed once, but will automatically update when new versions are deployed.  The `rake deploy` task generates the new version, uploads it to the server, and updates the files that point to the latest version (e.g. [Chrome update info](https://www.gokosalvager.com:8888/update_chrome.xml)).  The browsers look to these files to perform automatic updates.  Version number and deployment server are specified in `config.rb`.

Note: Safari doesn't do auto-updates by default, but this preference can be changed in the browser settings.  The Chrome store version always auto-updates, but sometimes auto-disables itself too (e.g. if the extensions permissions or sites to run on are changed).

## Extension Modules

Salvager works by modifying objects in Goko's existing Javascript namespace.  This is a horrible programming environment and it creates some unique problems.

### Async problems

Goko's initialization code involves a lot of asynchronous queries and [Callback Hell](http://callbackhell.com/).  While this is faster than doing everything synchronously, it means that the order in which objects are instantiated is both unclear and unreliable.  Much of the client's erratic behavior (login errors, games not starting, etc.) is caused by code that doesn't properly account for the resulting variation in the order in which objects are instantiated.

The problem is even worse for Salvager, which runs in Goko's Javascript namespace and modifies the existing Javascript objects.  This is something that browser extensions aren't really meant to do, and the browser-specific hacks that accomplish it make Salvager's load order even more unreliable than Goko's.

Unreliable load order is a problem when modifying existing code.  For example, to display custom avatars, Salvager overrides Goko's `FS.AvatarHelper.loadAvatarImage()` function.  If Salvager instantiates this function before Goko does, Goko's version will override Salvager's and you get the default avatars.

### Salvager modules

Salvager's solution is the `module_loader.js` class.  It's an amateur's attempt to impose some sanity on the extension-modified asynchronous Javascript world by:

1. Specifying a synchronous load order for the extension modules
2. Specifying each module's JS and DOM dependencies
3. Encapsulating each module's Goko-dependent code in a `load()` method

First, the module load order is specified in module_loader.js:
```
var modNames = [
    'settingsDialog',
    // ... 
    'avatars',
    // ...
];
```
The module loader waits for the settingsDialog module's `load()` method to finish before it runs the `load()` method from the avatars module.  This means that the avatars module can depend on the settingsDialog module (though ideally such dependencies should be kept to a minimum).

Second, the avatars.js file, contains a list of object dependencies:
```
mod.dependencies = [
    'Goko.Player.AvatarLoader',
    'Goko.Player.preloader',
    'FS.AvatarHelper',
    '.fs-rs-logout-row',
    'FS.LaunchScreen.View.Container'
];
```
The Avatars module waits to run until Goko has instantiated its JS objects: `Goko.Player.AvatarLoader`, etc.  It also waits until an element identified by jQuery as `$(".fs-rs-logout-row")` has been added to the DOM.  This ensures that:

1. The Goko objects the Avatars module needs will exist
2. Goko will (probably) not override the module's changes

Giving up asynchronous loading means Salvager takes a small performance hit, but ensures that the modifications in the Avatars module are indifferent to the order and speed at which the Goko Javascript instantiates its objects.  Since Salvager doesn't perform any resource intensive or high-latency tasks, you'll probably never notice the hit unless.

## Conventions

### Code Style

Please try to more or less adhere to [jslint](http://www.jslint.com/) standards and include a `use strict;` line.  When you do deviate, please add a ``/*jslint`` header line and make sure your code passes jslint checking.  Most major text editors and IDEs have plugins for this purpose.

The existing code may seem to follow some quirky and half-implemented conventions, like building the DOM dynamically with jQuery instead of blocks of HTML and using angularJS in some but not all of its UIs.  These are mostly accidents of history.  There's no need to conform to these apparent conventions as long as your code is readable.

### Branch Management

To avoid duplicating work or stepping on toes, please keep an eye on the [open issues](https://github.com/aiannacc/Goko-Salvager/issues?milestone=none&state=closed) and the [branches](https://github.com/aiannacc/Goko-Salvager/branches) under active development.

We're pretty much following the [Feature Branch
Workflow](https://www.atlassian.com/git/workflows#!workflow-feature-branch) model. Among other things, this means that the master branch should always be a working, deployable version.  In brief:

1. Create a new branch from master
2. Make and test your changes locally
3. Create a pull request that merges your branch into master
4. Ask another collaborator to verify your changes and handle the pull request

### Documentation

We are in desperate need of feature documentation!  Please consider contributing to our [github wiki docs](https://github.com/aiannacc/Goko-Salvager/wiki).  No technical skill is required.  Contact aiannacc to become a project collaborator.