This page has technical instructions for building the extension and making changes and contributions.  Feel free to modify it or suggest changes.

## Getting Started

The must-have tools are [git](https://help.github.com/articles/set-up-git), [rake](http://rake.rubyforge.org/), [node/npm](http://nodejs.org/), and [grunt-cli](http://gruntjs.com/getting-started#installing-the-cli).  Install them and run the following commands:
```
git clone http://github.com/aiannacc/Goko-Salvager
cd Goko-Salvager/
npm install
rake chrome:build
```
This will download the extension source code and build it into an "unpacked" Chrome extension.  To use it:

1. Open Chrome's [Extensions page](chrome://extensions/)
2. Enable "Developer Mode"
3. Click "Load unpacked extension..."
4. Select the directory: `Goko-Salvager/build/chrome`
5. Disable any other versions of Salvager

When you next load playdominion.com, you'll be running your own version of the extension.  You can change the source files, run `rake chrome:build`, and reload the extension and playdominion.com again to see your changes.

The main source files are in the `src/ext` directory, and those are probably the only files you'll need to edit.  There are also support files are in `src/dev`, third-party libraries are in the `src/lib`, and browser-specific extension setup files in `src/config`.  The build configuration is in `config.rb`, including the version number and the list of JS files to use.

## Full Build Environment

For code that's unlikely to have cross-browser incompatibilities, git and rake may be all you need to make contributions.  You can edit the JS source code, build, test in Chrome, and submit your changes with a git pull request.  But if you're doing something with browser-specific issues (e.g. HTML5), you'll need to build and test for Firefox and Safari as well.

### Rake Tasks

There are rake build tasks for each browser, plus cleaning and deployment tasks (run `rake -T` for a full list).  The default task (run `rake`) attempts to builds packaged versions for Chrome (.crx), Firefox (.xpi), and Safari (.safariextz).

You'll need some additional tools:
* For Chrome: zip
* For Firefox: [Mozilla Add-On SDK](https://developer.mozilla.org/en-US/Add-ons/SDK)
* For Safari: [Safari Developer license](https://developer.apple.com/devcenter/safari/index.action), [tweaked version of xar](https://github.com/mackyle/xar)

### Deployment

Currently [aiannacc](https://github.com/aiannacc) handles deployment through the Chrome store and on [the deployment server](https://gokosalvager.com:8888/index.html).  After some unpromising initial attempts, he [gave up on deploying through the Firefox Store](https://github.com/aiannacc/Goko-Salvager/issues/147), but if someone else wants to take a crack at this or the Safari store, he certainly wouldn't object.

The versions that can be downloaded from the deployment server must be manually installed once, but will automatically update when new versions are deployed.  The `rake deploy` task generates the new version, uploads it to the server, and updates the files that point to the latest version (e.g. [Chrome update info](https://www.gokosalvager.com:8888/update_chrome.xml)).  The browsers look to these files to perform automatic updates.  Version number and deployment server are specified in `config.rb`.

Note: Safari doesn't do auto-updates by default, but this preference can be changed in the browser settings.  The Chrome store version always auto-updates, but sometimes auto-disables itself too (e.g. if the extensions permissions or sites to run on are changed).

## Extension Modules

Salvager uses a customized module framework to approximate a synchronous loading process.  It's ugly, but it's necessary to provide consistent behavior in its horrible programming environment.

Giving up asynchronous loading means Salvager takes a small performance hit, but ensures that its changes happen properly regardless of the order and speed at which Goko loads.  Since Salvager doesn't perform any resource intensive or high-latency tasks, you'll probably never notice the hit.

### The Problem

Goko's initialization code involves a lot of asynchronous queries and [Callback Hell](http://callbackhell.com/).  While this can be faster than doing everything synchronously, it means that the order in which objects are instantiated is both unclear and unreliable.  Much of the client's erratic behavior (login errors, black screen, etc.) is caused by code that doesn't properly account for its asynchronous environment.

The problem is even worse for Salvager, which runs in Goko's Javascript namespace and modifies the existing Javascript objects.  This is something that browser extensions aren't really meant to do, and the browser-specific hacks that accomplish it make Salvager's load order even more unreliable than Goko's.

Unreliable load order is a problem when modifying existing code.  For example, to display custom avatars, Salvager overrides Goko's `FS.AvatarHelper.loadAvatarImage()` function.  If Salvager loads this function before Goko loads the original version, Goko's version will override Salvager's and you get the default avatars.

### Salvager's Solution

Salvager's addresses the load order issues with the `module_loader.js` class.  It attempts to restore some sanity by:

1. Specifying each module's JS and DOM dependencies
2. Specifying a synchronous load order for the extension modules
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
The module loader wait to run the avatars `load()` method until Goko has instantiated all of these JS objects.  This ensures that the avatars module can make its changes safely and avoid having them overridden.  It also waits until the element identified by jQuery as `$(".fs-rs-logout-row")` has been added to the DOM.  This ensures that the "Change Avatar" link can be added in the right place.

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

### Adding a module

If you contribute a new feature to Salvager, you should create a new module for it.  Copy the framework in one of the existing modules, then modify its name, its dependencies, and its load() function.  The load() function should contain your changes, and anything you change should be specified in the dependencies.  Add the new module's _name_ to the list in `module_loader.js` and add the module's JS _file_ to the list in `config.rb`.

## Conventions

### Code Style

Please try to adhere to [jslint](http://www.jslint.com/) Javascript style rules and include a `use strict;` line.  Deviating is fine, especially for the sillier checks like "forin", but please add a ``/*jslint`` header line and make sure your code passes jslint checking.  Most major text editors and IDEs have plugins for this purpose.

The existing code may seem to follow some quirky and half-implemented conventions, like building the DOM dynamically with jQuery and raw HTML blocks in others.  These are mostly historical accidents.  There's no need to conform to these apparent conventions as long as your code is readable.

### HTML Templates

Many features of the extension involve inserting new HTML elements into the Dominion Online site. To maximize readability of both the JavaScript and the HTML, template files should be used instead of inline HTML strings or chains of jQuery calls. This can be done by adding an HTML file to `src/templates` and using the function `GS.template`. For example, `lobby_ratings.js` does this to insert an element with a user's [Isotropish](http://gokosalvager.com/leaderboard) level into the popup that appears when clicking on their avatar in the lobby.

```
// insert iso level right after Goko Pro rating
opts.$el.closest('div').find('.vp-rating-pro').closest('p')
    .after(GS.template('popup-iso-level', { level: GS.isoLevelCache[opts.playerId] }));
```

Since `GS.template` is passed the string "popup-iso-level", it will attempt to use the template defined in `src/templates/popup-iso-level.html`. Note that the options object passed to `GS.template` defines the property `level`. The popup-iso-level template looks like this:

```
<p class="vp-line clearfix">
  <span class="vp-label"> Iso Level:</span>
  <span class="vp-value vp-rating-iso">
    <span><%= level %></span>
  </span>
</p>
```

The ability to use HTML templates is a recent addition, so HTML strings and multiple jQuery calls are still used throughout the project. All new code should use template files, and when work is done on converting old code to use templates, the commit message should include the string "#198" so that a note will appear on [this open issue](https://github.com/aiannacc/Goko-Salvager/issues/198).

In the final product, the templates are actually contained in the file `src/ext/templates.js`. This file is generated by the command `grunt templates`, which is executed by each of the `rake *:build` tasks. Since it is automatically generated with every build, it should never be manually edited and should _never_ be checked in to git.

### Branch Management

To avoid duplicating work or stepping on toes, please keep an eye on the [open issues](https://github.com/aiannacc/Goko-Salvager/issues?milestone=none&state=closed) and the [branches](https://github.com/aiannacc/Goko-Salvager/branches) under active development.

We're pretty much following the [Feature Branch
Workflow](https://www.atlassian.com/git/workflows#!workflow-feature-branch) model, but with both a beta and a master branch. Among other things, this means that the master branch should always be a working, deployable version.  In brief:

1. Create a new branch from the "beta" branch
2. Make and test your changes locally
3. Refetch and merge beta back into your new branch, in case there have been other changes
4. Push your branch to the main repo (if you're not already an official github contributor, just ask aiannacc to make you one).
5. Use github to create a pull request from your new branch into beta (it should say "This pull request can be automatically merged.")
6. Assign the pull request to another developer to test and accept.

Merging beta into master and making official releases has been done in a pretty ad-hoc manner so far.  Suggestions for a better process are welcome.

### Documentation

When you add functionality, please add it to the [github wiki docs](https://github.com/aiannacc/Goko-Salvager/wiki).  This is probably more important than documenting your actual code, and we're way behind on it.

Please consider contributing to the existing docs.  Contact aiannacc to become a project collaborator and edit wiki docs.  No technical skill is required, just an ability to describe the feature for other extension users!