Salvager offers an option to display "Isotropish" ratings in addition to or instead of Goko's "Casual" or "Pro" systems.

### Goko "Casual" Ratings
These ratings are a bit of a joke.  Because you can view and even specify the kingdom in advance, players can simply avoid games with kingdoms they aren't confident about.  Even worse, you can top the leaderboard by creating a kingdom you're good at and [playing it over and over again against bots](http://gokologs.drunkensailor.org/logsearch?p1name=leck&rating=casual&startdate=08%2F05%2F2012&enddate=03%2F19%2F2014&bot=true&limit=900&submitted=true).

### Goko "Pro" Ratings
Based on the popular [Microsoft TrueSkill](http://research.microsoft.com/en-us/projects/trueskill/) sustem and includes only random-kingdom "Pro" games.  This is far more legitimate than the Casual system, but has features that some members of the DominionStrategy.com forums dislike:
* Volatile ratings
* Daily increase in rating uncertainty
* Includes games played with 3-6 players, which are difficult to evaluate alongside 2-player games
* Points awarded to the "winner" when server errors prevent his opponent from joining the game
* Games with guests are counted, even when connected from the same browser. This makes it easy to [cheat the leaderboard](http://gokosalvager.com/logsearch?p1name=alibenballa&p1score=any&p2name=&startdate=08%2F05%2F2012&enddate=04%2F01%2F2014&supply=&nonsupply=&rating=pro%2B&pcount=2&colony=any&bot=false&shelters=any&guest=any&minturns=&maxturns=&quit=false&resign=any&limit=20&submitted=true&offset=0) by [throwing games from guest accounts](http://gokosalvager.com/static/logprettifier.html?20140216/log.5300847ce4b03bec90b29a7a.1392543402938.txt).

There are also some bugs in the system:
* Occasionally, [no rating change will be recorded](http://forum.makingfun.com/showthread.php?4205-0-point-for-a-win)
* Various bugs cause the winner to be incorrectly identified in ~1/1000 games (Note: this was a problem in the past, but MF may have resolved it by now)

### ["Isotropish"](http://www.isotropish.com) (TrueSkill) Ratings
Intended as an alternative to Goko "Pro" ratings, this is simply an exact TrueSkill implementation.  It includes only 2-player "Pro" games, ignores games where one or both players never connected, ignores games played against guests, and adjusts for the Goko bugs that cause the winner to be incorrectly identified.  It uses parameters that make its ratings less volatile than Goko Pro's.

The Isotropish name is a pun on the old Dominion server "www.isotropic.com".  Isotropish uses the same TrueSkill parameter settings, so it ends up looking a fair amount like Isotropic's old leaderboard.  The one major difference is that Isotropic had a daily increase in uncertainty, while Isotropish does not.  Inactive players disappear from the Isotropish leaderboard display, but their ratings are not actually changed, so if they become active players again, they pick up where they left off.