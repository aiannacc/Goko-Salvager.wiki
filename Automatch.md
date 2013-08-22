[i]Note: this page is a work in progress[/i]

## Why Automatch?

Goko Online Dominion is implemented with 60 different meeting rooms (or "lobbies"). Players in one lobby cannot see games or players in other lobbies. To make matters worse, changing lobbies is a slow and JS-intensive process and players are prohibited from joining lobbies with more than 50 players.

All of this can make it very frustrating to find a game on Goko. Typically 10 or more of the 200-300 online users are actively looking for a match at any given moment, but they are often in different lobbies and cannot find each other easily. Automatch is an attempt to address this problem.

## How it works

Rather than looking for a match within the Goko lobby system, users tell a third-party server what type of game and opponent they are looking for. When two or more compatible players are found, the server notifies them. If the players accept the game, they are automatically brought to the same lobby and seated at a new table.

## How to use it

### Option 1: Submit a detailed Automatch request

Click the "[Automatch: Idle](server-status)" button that appears to the right of the "Create Game" button in the lobby. You'll be presented with this dialog:

[automatch-screenshot.png here]

You can specify a number of players, a number of expansion sets, your opponents' rating range, and the rating system for the game. In the screenshot, the player is looking for a pro-mode game with one opponent whose rating is no more than 1000 points away from his own. Any number of card expansion sets is acceptable to him. Note that if you request a game with more expansion sets than you own, then Automatch will have to find you a opponent who owns those sets, which can take longer.

### Option 2: Let "Auto-Automatch" submit a request for you

When you create a table, check the "Use Automatch" box at the top left:

[automatch-screenshot.png here]

Goko will create your table as normal, but Automatch will simultaneously submit a request for the same type of game as the one you've created. So if you had created the game shown in the screenshot above, then Automatch would submit a request for a casual-mode game with one opponent whose rating is at least 4000. If you're using casual- or unrated-mode, then the Automatch game will also have the same kingdom and shelters/colony settings as the game you created.

### While you're waiting

Regardless of how you've submitted your


 you've submitted your automatch request, you're free to leave the browser tab, switch lobbies, or even create/join a game the regular way. If you happen to start a game before Automatch finds you an opponent, Automatch will just remove your reque


### Known Limitations

[b]One seek per user[/b]
The server can only handle one automatch request at a time. You can't submit a request for a pro game and then submit a second one for a casual game. If you do, the first request will be canceled. We have no particular plans to change this limitation. Instead, we plan to implement more sophisticated automatch request criteria (e.g. a single request for either a pro-mode or a casual-mode game).

[b]Multiple login[/b]
Automatch gets very confused when a player logs in from multiple tabs. This is being addressed in [link to issue here]. For now, it's best to either only log in to one Goko tab if you plan to use automatch, or else make sure that you only submit your automatch requests from the tab you most recently opened.

### Server Status