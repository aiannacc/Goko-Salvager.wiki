This page has technical instructions for building the extension and making changes and contributions.  Feel free to modify it or suggest changes.

## Getting Started

The minimum you need is an environment with [git](https://help.github.com/articles/set-up-git) and [rake](http://rake.rubyforge.org/).  That's enough to build and test an "unpacked" version of the extension in Chrome.  Like so:

1. Download the source files (or `git clone` this repository)
2. Run `rake chrome:build` from the source files' directory

This will assemble the extension files into the `build/chrome` directory.  To install it:

1. Open Chrome's [Extensions page](chrome://extensions/)
2. Enable "Developer Mode"
3. Click "Load unpacked extension..."
4. Select the build/chrome directory.

The main extension source files are in the `src/ext` directory.  Support files are in `src/dev`, and required third-party libraries are in the `src/lib`.  Each browser has a set of configuration files that are stored in `src/config`.  The build configuration is in `config.rb`, including the version number and the list of JS files to use.

## Full Build Environment

For code that's unlikely to have cross-browser incompatibilities, the steps above may be all you need to make contributions.  You can edit the JS source code, make, test in Chrome, and create a git pull request with your changes.  If you're doing something with scary browser-specific issues (e.g. HTML5), you'll need to build and test for Firefox and Safari as well.

### Rake Tasks

To produce packaged extension files for Chrome (.crx), Firefox (.xpi), and Safari (.safariextz), you'll need some additional tools:
* For Chrome: zip
* For Firefox: [Mozilla Add-On SDK](https://developer.mozilla.org/en-US/Add-ons/SDK)
* For Safari: [Safari Developer license](https://developer.apple.com/devcenter/safari/index.action), [tweaked version of xar](https://github.com/mackyle/xar)

There are rake build tasks for each browser (e.g. `rake firefox:build`), as well as cleaning and deployment tasks (run `rake -T` for a full list).  The default task (run just `rake`) attempts to builds packaged versions of the extension for all three browsers.

### Deployment

Currently [aiannacc](https://github.com/aiannacc) handles deployment through the Chrome store and on [the deployment server](https://gokosalvager.com:8888/index.html).  After some unpromising initial attempts, he [gave up on deploying through the Firefox Store](https://github.com/aiannacc/Goko-Salvager/issues/147), but if someone else wants to take a crack at this or the Safari store, he certainly wouldn't object.

The versions that can be downloaded from the deployment server must be manually installed once, but will automatically update when new versions are deployed.  The `rake deploy` task generates the new version, uploads it to the server, and updates the files that point to the latest version (e.g. [Chrome update info](https://www.gokosalvager.com:8888/update_chrome.xml)).  The browsers look to these files to perform automatic updates.  Version number and deployment server are specified in `config.rb`.

Note: Safari doesn't do auto-updates by default, but this preference can be changed in the browser settings.  The Chrome store version always auto-updates, but sometimes auto-disables itself too (e.g. if the extensions permissions or sites to run on are changed).

## Extension Modules

Salvager works by modifying objects in Goko's existing Javascript namespace.  This is a horrible programming environment and it creates some unique problems.  Salvager addresses those problems with a framework for loading JS-modifying extension code modules in a consistent and predictable way.

### Async problems

Goko's initialization code involves a lot of asynchronous queries and [Callback Hell](http://callbackhell.com/).  While this can be faster than doing everything synchronously, it means that the order in which objects are instantiated is both unclear and unreliable.  Much of the client's erratic behavior (login errors, black screen, etc.) is caused by code that doesn't properly account for its asynchronous environment.

The problem is even worse for Salvager, which runs in Goko's Javascript namespace and modifies the existing Javascript objects.  This is something that browser extensions aren't really meant to do, and the browser-specific hacks that accomplish it make Salvager's load order even more unreliable than Goko's.

Unreliable load order is a problem when modifying existing code.  For example, to display custom avatars, Salvager overrides Goko's `FS.AvatarHelper.loadAvatarImage()` function.  If Salvager loads this function before Goko loads the original version, Goko's version will override Salvager's and you get the default avatars.

### Salvager modules

Salvager's solution is the `module_loader.js` class.  It's an amateur attempt to impose some sanity on the extension-modified asynchronous Javascript world by:

1. Specifying a synchronous load order for the extension modules
2. Specifying each module's JS and DOM dependencies
3. Encapsulating each module's Goko-dependent code in a `load()` method

The avatars.js file, contains a list of object dependencies:
```
mod.dependencies = [
    'Goko.Player.AvatarLoader',
    'Goko.Player.preloader',
    'FS.AvatarHelper',
    'FS.LaunchScreen.View.Container',
    '.fs-rs-logout-row'
];
```
The module loader wait to run the avatars `load()` method until Goko has instantiated all of these JS objects.  It also waits until the element identified by jQuery as `$(".fs-rs-logout-row")` has been added to the DOM.  This ensures that the avatars module can make its changes safely and avoid having them overridden.

Second, the module load order is specified in module_loader.js, which makes it possible for modules to depend on one another:
```
var modNames = [
    'settingsDialog',
    // ... 
    'avatars',
    // ...
];
```
The module loader waits for the settingsDialog module's `load()` method to finish before it runs the `load()` method from the avatars module.  This means that the avatars module can depend on the settingsDialog module (though ideally such dependencies should be kept to a minimum).

Giving up asynchronous loading means Salvager takes a small performance hit, but ensures that its changes happen properly regardless of the order and speed at which Goko loads.  Since Salvager doesn't perform any resource intensive or high-latency tasks, you'll probably never notice the hit unless.

### Adding a module

If you contribute a new feature to Salvager, you should create a new module for it.  Copy the framework in one of the existing modules, then change the name, the dependencies, and the load() function as appropriate for your code.  Add the new module's _name_ to the list in `module_loader.js` and add the module's JS _file_ to the list in `config.rb`.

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

When you add functionality, please add it to the [github wiki docs](https://github.com/aiannacc/Goko-Salvager/wiki).  This is probably more important than documenting your actual code, and we're way behind on it.

Please consider contributing to the existing docs.  Contact aiannacc to become a project collaborator and edit wiki docs.  No technical skill is required, just an ability to describe the feature for other extension users!