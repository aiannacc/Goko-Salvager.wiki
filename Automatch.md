## Why Automatch?

Online Dominion is implemented with dozens of different lobbies.  Players in one lobby cannot see open games in other lobbies, and can't tell how many of the players in their own lobby are already playing.  Each lobby is capped at 50 players and those who are in active games count towards that cap.

So often you see 300 players divided between 6 lobbies, each of which is "full" but has only a few people who are available to play.  Those available players can't see each other's tables and can't switch lobbies to find each other.

Automatch addresses this frustration by using a third-party server to connect compatible opponents from different lobbies.  It can match you with anyone else who is running Automatch, even if you're in Courtyard and they're in Council Room.

## How to use it:

#### 1. Activate Automatch

**Option 1: Use the Create Table dialog**

When you create a new table, check the "Use Automatch" box at the top left:

<img src="http://i.imgur.com/2uEKmob.png" width="800">

Your table will be created like normal, but Salvager will also tell the Automatch server that you're looking for a game.  The Automatch server respects your table's settings and any requirements in your title, so in the example above, the server will look for an opponent rated 4000 or higher who wants to play a 1-on-1 casual-mode game.

**Option 2: Use the Automatch button**

Click the "[Automatch: Idle](Automatch#server-status)" button that appears to the right of the "Quick Game" button.

<img src="http://i.imgur.com/xUlN93y.jpg" width="600">

This also tells the Automatch server that you're looking for a game, but gets the game settings and requirements from your User Settings.  The default is to look for a 1-on-1 Pro game with an opponent whose Pro rating is within 1500 points of yours.  You can change that by clicking User Settings on the login screen, in the Automatch Tab:

<img src="http://i.imgur.com/mLMSnfb.jpg" width="600">

#### 2. Accept the proposed match

If a compatible opponent is already waiting when you activate Automatch, you'll be notified of the match immediately.  If not, it'll quietly wait for one in the background, and you can use the Online Dominion interface like normal until it finds a match.

If you and your opponent both accept the proposed match, you'll seated at a new table in a different lobby.  This happens immediately, even if you were sitting at a different player's table at the time and they were just about to start the game.  Usually this takes only a few seconds.

#### 3. Start the game

Check that the table Automatch created looks correct, then click "Play" to start the game like normal.

## Other Info:

### Status button

If the Automatch button says "Automatch: Idle" in white, it means that you're connected to the Automatch server and it's ready to receive your match request.  That changes to a green "Automatch: Searching" when Automatch its active.

A red "Automatch: Disconnected" means there's a problem.  Sometimes you can resolve it by reloading the Dominion tab, but usually it means there's a problem with the server.  If that happens, either wait for me to fix it or email me at andrew.iannaccone@gmail.com.

### Fire and forget

Automatch keeps looking for a match until you leave multiplayer mode or start a game.  It doesn't care if you switch lobbies, leave your original table and join someone else's, or switch to a different tab.  To stop it manually, click the green "Automatch: Searching" button and then click "Stop Looking."

### One request at a time

The Automatch server only accepts one request per user at a time.  If you submit a second request (e.g. by logging into a second Dominion tab), the first one gets canceled.