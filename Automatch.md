## Why Automatch?

Goko Online Dominion is implemented with dozens of different lobbies. Players in one lobby cannot see games or players in other lobbies. To make matters worse, every lobby is capped at 50 players and those who are in active games count towards that cap. So Goko's 200-300 users are typically divided between 4-6 lobbies, each of which is "full" but has only a few people who are actively looking for games. The dozen or so players who are actively looking for a game often simply can't find one another.

This can make finding a game a _very_ frustrating experience. Automatch addresses this frustration by using a third-party server to match compatible players without regard to what lobby they're in.

## How it works

Rather than looking for a match within the Goko lobby system, users tell the (non-Goko) Automatch server what type of game and opponent they are looking for. When two or more players submit compatible requests, the server notifies them of the match. If the players accept the match, they are automatically taken to the same lobby and seated at a new table.

## How to use it

Automatch is part of Salvager, the browser extension for Goko Online Dominion.

### 1. Submit an automatch request

**Option 1: Use the Automatch dialog**

Activate Automatch by clicking the "[Automatch: Idle](Automatch#server-status)" button that appears to the right of the "Create Game" button in the multiplayer lobby.

![automatch-button.png](http://i.imgur.com/xUlN93y.jpg)

This tells the Automatch server that you're available for a game.  If a compatible opponent is already available in a different lobby, Automatch will notify you immediately.  Otherwise, Automatch will quietly wait in the background for an opponent to become available.

While Automatch is running, you can continue looking for a game on your own.  Creating a table manually won't affect Automatch, nor will changing lobbies or switching to a different browser tab.  To cancel your Automatch request, click the Automatch button again.  It will also be automatically canceled if you start a game manually or leave the multiplayer interface entirely.

By default, Automatch looks for a 1-on-1 Pro game against an opponent within 1000 points of your rating.  You can modify this under User Settings on the login page:

![automatch-button.png](http://i.imgur.com/lgjxGTt.jpg)

**Option 2: Use Goko's Create Table dialog**

When you create or edit a table, check the "Use Automatch" box at the top left:

![Automatch button in Create/Edit table dialog](http://i.imgur.com/2uEKmob.png)

Goko will create your table as normal, but Automatch will simultaneously submit a request for the same type of game as the one you've created. So if you had created the game shown in the screenshot above, then Automatch would submit a request for a casual-mode game with one opponent whose rating is at least 4000. If you're using casual- or unrated-mode, then the Automatch game will also have the same kingdom and shelters/colony settings as the game you created.

### 2. Wait for a match

Regardless of how you've submitted your Automatch request, you're now free to use Goko as usual. You can switch lobbies, create and join games, or leave the tab. When Automatch finds a match for you, it will let you know by playing the "your turn" sound and displaying a popup.

If you happen to find a game on your own before Automatch does, no problem. Your automatch request will be automatically canceled as soon as you start your game.

### 3. Accept or Reject the match

Automatch will display a popup with information about your opponent(s) and the proposed game. If you accept the game, you'll both be taken to Outpost and your game will be created for you. The host then clicks "Play" like normal and the game starts.

## Other Info

### Server Status

The server reports its status in the Automatch button next to "Create Game" in the lobby menu. It will initially be grayed out "Automatch: Connecting", then a while "Automatch: Idle" when it connects, at which point you're good to go. It turns into a green "Automatch: Seeking" to let you know when it's looking for a match.

If it turns into a red "Automatch: Disconnected", you've lost contact with the Automatch server. If you've simply suffered a brief loss of internet server, just wait a few moments for the automatic reconnection. If it fails to reconnect, then it's possible that the Automatch server is down. You can check its status [here](http://gokologs.drunkensailor.org/static/automatch_testserver.html), as well as see a list of the currently-connected Automatch-capable users and Automatch requests.

### Known Limitations

**One seek per user**
The server can only handle one automatch request at a time. You can't submit a request for a pro game and then submit a second one for a casual game. If you do, the first request will be canceled. We have no particular plans to change this limitation. Instead, we plan to implement more sophisticated automatch request criteria (e.g. a single request for either a pro-mode or a casual-mode game).

**Multiple login**
Automatch gets very confused when a player logs in from multiple tabs. This is being addressed in [this GitHub issue](https://github.com/aiannacc/Goko-Salvager/issues/63). For now, it's best to either only log in to one Goko tab if you plan to use automatch, or else make sure that you only submit your automatch requests from the tab you most recently opened.