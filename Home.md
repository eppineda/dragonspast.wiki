# Welcome to the dragonspast wiki!
## What is it?
https://en.wikipedia.org/wiki/White_Bear_and_Red_Moon
https://boardgamegeek.com/boardgame/1720/dragon-pass

## Why
Retro tabletop gamers who played in the 80s will understand.

## Status
Just getting started. I'm not even sure what my level of dedication is. I'm terribly, terribly busy.

## High-level Features Desired
* Multiple game sessions allowed
* Game sessions can remain active indefinitely, until the victory conditions are met or one of the players chooses to abandon the game
* "Your Turn" notifications. Player can take a turn and walk away from the game. No need to stay online to continue playing.

## High-level Architecture Decisions
* Persistence provided by Firebase
* Game engine separate from web application. Theoretically, the web application can be replaced entirely by another framework: mobile application, what-have-you.
* I'd like an event-driven game, I think.