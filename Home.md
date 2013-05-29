Welcome to the Goko-Live-Log-Viewer wiki! For more info and discussion, visit the [Dominion Strategy forum thread](http://forum.dominionstrategy.com/index.php?topic=8163.0).

To install for Firefox, see [nutki's page](https://github.com/nutki/Goko-Live-Log-Viewer).

To install for Chrome, follow the instructions on my [chrome branch](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/chrome).

### Branch Descriptions
- [master](https://github.com/michaeljb/Goko-Live-Log-Viewer) - nutki's latest files, plus what's needed to make it a Chrome extension (manifest.json, and some images for fun)
- [firefox-new](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/firefox-new) - nutki's latest files, plus features I'm working on that haven't been merged to his project yet. I submit pull requests from this branch.
- [chrome](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/chrome) - based on master; the contents of `set_parser.js` have been added into `Goko_Live_Log_Viewer.user.js`. This allows the kingdom generator to work in Chrome, but we would like a more elegant solution for including the parser, which is why this is a temporary solution. (once that solution is found, this branch will be deleted and `master` updated appropriately)
- [chrome-new](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/chrome-new) - based on chrome, merged with new-feature; features I'm working on, plus the temporary measure to have it work on Chrome

### New Features
Features I'm working on that aren't in nutki's script yet, but are available through my branches [firefox-new](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/firefox-new) and [chrome-new](https://github.com/michaeljb/Goko-Live-Log-Viewer/tree/chrome-new).
- The player list in the lobby will display each player's Pro rating instead of Casual rating, and 0 if they do not have a Pro rating.
- Players can set a default name for games they create by changing the value of `defaultTableName`. (For now you'll need to set the value in the code and reload the extension before you visit the Dominion Online site, but the configuration will be improved in a future version)
- Players can set a default number of players for games they create by changing the value of `defaultNumberOfPlayers`. (For now you'll need to set the value in the code and reload the extension before you visit the Dominion Online site, but the configuration will be improved in a future version)
- `chrome-new` now features an options page. For now, only default table settings can be set there, but more options will come.