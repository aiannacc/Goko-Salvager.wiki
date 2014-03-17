## Lobby Settings

### Notifications

You can receive audio and/or visual notifications when someone joins your game, regardless of whether you're in a different tab or window.  HTML5 Notifications are recommended over traditional popups, as they will discreetly display in the corner of whatever window you're in at the moment, rather than grabbing focus or flashing the taskbar.  Audio notifications are not currently implemented in Safari.

### Lobby Ratings

By default, the list of players in the lobby is unsorted and displays each player's Goko "Casual" rating.  You can choose to display and sort by Goko "Pro" or [Isotropish](http://www.isotropish.com) ratings instead.

Both Isotropish and Goko "Pro" ratings are based on Microsoft's [TrueSkill](http://research.microsoft.com/en-us/projects/trueskill/) ranking system, but there are several differences in the implementations.  Note that Goko has never released the code for their rating algorithm, so this list of their modifications may not be complete:

**Isotropish Rating System:**
* Exact Trueskill implementation
* Rating is expected skill minus uncertainty (mu - sigma)
* Only 2-player pro-rated games are counted

**Goko "Pro" System:**
* Closed-source, modified version of TrueSkill
* Rating is expected skill minus two times uncertainty (mu - 2*sigma)
* Uncertainty increases over time (and hence rating falls) if you don't play
* Games with 2-6 players are all counted
* Ratings are bounded below at zero
* Overweights games against guests, allowing players like [alibenballa to cheat the leaderboard](http://gokologs.drunkensailor.org/logsearch?p1name=alibenballa&p1score=any&p2name=&startdate=08%2F05%2F2012&enddate=03%2F16%2F2014&supply=&nonsupply=&rating=pro%2B&pcount=2&colony=any&bot=false&shelters=any&guest=false&minturns=&maxturns=&quit=false&resign=any&limit=20&submitted=true&offset=0)
* Certain rare bugs (~1/1000 games) cause the winner to be incorrectly identified

If you turn on Isotropish ratings and find that your rating is negative, don't panic or feel discouraged.  The default rating is zero, so nearly half of all players have negative ratings.  Consider an Isotropish rating of 0 to be the equivalent of maybe a Goko Pro rating of 2000.

### Quick Game:

Salvager replaces the "Play Now" button in the default lobby UI with a "Quick Game" button which creates a new table using the Quick Game settings you specify here.  Unlike games created by the Play Now button, these settings will not be reset when you log out or when you create a table with a different title.

## Game Settings

### Sidebar

"Show Sidebar" replaces the default Goko game log (monochrome, pops up over the game area) with a color-coded version to the side of the game area.

"Replace Goko chat window" also moves the in-game chat popup to the side, so that it doesn't obscure the game.

### VP Counter

Tracks each players current total Victory Points (VP cards in deck plus VP tokens).  If the sidebar is enabled, the totals will be displayed at the top of the game log.  If not, you can still see the current VP totals by typing "#vp?" in chat.

You can only use this option if your opponent(s) agrees to it.  If any player refuses the VP counter, it will be disabled for all players.

Type "#vpon" in chat to send an automated message describing the VP counter and asking your opponent to allow you to use it.  Type "#vpoff" to disallow the VP counter.  The options to "Always request" and "Always refuse" will send these messages automatically.

The VP counter can also be enabled or disabled by including "#VPON" or "#VPOFF" in the game title.  This setting will trump "#vpon/off" messages typed into chat.

### Stack duplicate cards

The UI's default behavior is to stack multiple copies of the same card only when your hand is larger than 10 cards.  This option makes duplicates stack regardless of hand size.

### Greeting Message

Send an automated chat message at the start of each game.  No, we don't plan to implement an automated post-game message.  Note that the unmodified version of the client has a bug that can result in early chat messages not being received by your opponent.  So if your opponent is not using Salvager, he may not receive your automated greeting.

## Blacklist Settings

### Personal Blacklist

Add irritating players to your blacklist.  You can choose whether or not:
* Kick: Automatically kick them if they join your game
* NoAM: Tell the Automatch system not to match you with them
* Censor: Block their avatar, games, and chat from appearing in the lobby 

While the other extension settings are only stored locally on your browser, a copy of your Blacklist is saved on gokosalvager.com.  This makes it possible for you to import your blacklist onto any new computer or browser you want to play on.

When you open the Blacklist settings in a new browser, you will see a message informing you that your local blacklist is out of sync with the version stored at gokosalvager.com.  You can choose to overwrite the local list with the server's version or vice versa.  You can also choose to merge the two lists.  Merging is handy if you play on multiple computers and may add people to your blacklist from either machine.

### Common Blacklist

You can also choose to automatcially kick, no-automatch, and censor the people whom others have chosen to blacklist.  The percentile you choose specifies how many such players you want to blacklist, from 0% (disabled) to 10% (only the worst offenders) to 100% (everyone who has ever been blacklisted by anyone).  20% is a fairly sane setting.

## Misc Settings

"Kingdom Generator" will display a popup when you create a Casual or Unrated game that allows you to specify either an exact kingdom to play with or general rules for what can be in the kingdom.  See the [Kingdom Generator documentation](https://github.com/aiannacc/Goko-Salvager/wiki/Kingdom-Generator) for usage.  Note that this option has no effect on Pro games.

Enable "Extra Logging" if you encounter a problem with Goko Salvager and wish to post a more detailed bug report.  Enable the option, reproduce the error, and then open and copy your Javascript log (Ctrl-Shift-J on most browsers.  Post the log and a screenshot, if applicable, to [the GokoSalvager support thread on forum.dominionstrategy.com](http://forum.dominionstrategy.com/index.php?topic=8163.msg355447#new).

## Table Settings: Autokick and #VPON/OFF

These settings are not part of the User Settings dialog.  You apply them by including them in your table name.  For example, my usual table name is "All Cards 4500+ #VPON".

### Rating Range

Specify a minimum rating like "3000+" or "3k+" to limit your games to players with a Goko rating of at least 3000.  If a lower-rated player attempts to join your game, he will be instantly kicked (his avatar may briefly appear at your table, but you won't receive a notification and this won't prevent other players from joining).

You can also specify a maximum rating like "4000-" or a range of ratings like "3000-4000."  Salvager can understand any four-digit ratings like "4300", and and any decimal rating followed by a "k" like "4.3k".  The rating range applies to Pro ratings if you have configured Salvager to display Pro or Isotropish ratings, and to Casual ratings otherwise.

### "For PlayerName"

Only the named player can join your game.  Anyone else will be instantly kicked.  Note that the spelling must be exact, including spaces and capitalization.

### "#VPON" and "#VPOFF"

These command lock the VP counter on or off.  If you put "#VPON" in your game title, then the counter will be enabled even if your opponent later says "#vpoff" in chat.  You can still toggle the counter by mutual consent by having all players type "#vpx" in chat.