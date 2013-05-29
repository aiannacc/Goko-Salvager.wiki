Welcome to the Goko-Live-Log-Viewer wiki!

To install for Firefox, see [nutki's page](https://github.com/nutki/Goko-Live-Log-Viewer).

To install for Chrome, follow the instructions on my [chrome branch](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/chrome).

### Branch Descriptions

To start using nutki's latest version in Chrome, use the `temp` branch.

- **master** - nutki's latest files, plus what's needed to make it a Chrome extension (manifest.json, and some images for fun)
- **new-feature** - nutki's latest files, plus features I'm working on that haven't been merged to his project yet. I submit pull requests from this branch.

- **chrome** - based on master; the contents of `set_parser.js` have been added into `Goko_Live_Log_Viewer.user.js`. This allows the kingdom generator to work in Chrome, but we would like a more elegant solution for including the parser, which is why this is a temporary solution. (once that solution is found, this branch will be deleted and `master` updated appropriately)
- **chrome-new** - based on chrome, merged with new-feature; features I'm working on, plus the temporary measure to have it work on Chrome