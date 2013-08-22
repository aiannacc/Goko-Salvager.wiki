[i]Note: this page is a work in progress[/i]

## Why Automatch?

Goko Online Dominion is implemented with 60 different meeting rooms (or "lobbies"). Players in one lobby cannot see games or players in other lobbies. To make matters worse, changing lobbies is a slow and JS-intensive process and players are prohibited from joining lobbies with more than 50 players.

All of this can make it very frustrating to find a game on Goko. Typically 10 or more of the 200-300 online users are actively looking for a match at any given moment, but they are often in different lobbies and cannot find each other easily. Automatch is an attempt to address this problem.

## How it works

Users tell a third-party server what type of game and opponent they are looking for. When two or more compatible players are found, the server notifies them about their potential match. If the players accept the match, they are automatically brought to the same lobby and seated at a new table.

## How to use it

### Option 1: Submit an Automatch request

Click the "[Automatch: Idle](server-status)" button that appears to the right of the "Create Game" button in the lobby. You'll be presented with this dialog:

[automatch-screenshot.png here]

You can specify a number of players, a number of expansion sets, your opponents' rating range, and the rating system for the game. In the screenshot, the player is looking for a Pro game with exactly one opponent whose rating is no more than 1000 points away from his own. Any number of card expansion sets is acceptable to him. Note that if you request a game with more expansion sets than you own, then Automatch will have to find you a opponent who owns those sets, which can take longer.

Once you've submitted your automatch request, you're free to leave the browser tab, switch lobbies, or even create/join a game the regular way. If you happen to start a game before Automatch finds you an opponent, Automatch will just remove your reque

### Option 2: "Auto-Automatch"

W

### Known bugs

[b]Multiple login[/b]
Automatch gets very confused when a player logs in from multiple tabs. This is being addressed in [link to issue here]. For now, it's best to either only log in to one Goko tab if you plan to use automatch, or else make sure that you only submit your automatch requests from the tab you most recently opened.

### Server Status