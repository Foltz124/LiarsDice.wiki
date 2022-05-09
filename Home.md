# Welcome to the LiarsDice wiki!

## Desired Features

### MVP Must Have Features

* Shake to roll
* Iterate over dice to mark as hold from roll.
* Bring up reference to hands in liars dice
* Display what hand you have after you roll
* "Diminishing counter" gameplay mode
* No sound design

### Before Chris comes "nice to haves"

* Input counter count
* Input players names
* Play again with same player count and names
* Sound "3 dice rolled" said out loud

### Post MVP Features

* Gambling mode
* Multiple sided die
* Make it look really good (extra animations)
* Ambitious: online multiplayer/random matchmaking (would need a way for user to input bluff)

## Gameplay UX

This is describing right after someone passes you the dice
(There may be a special case for first player)

up and down arrows iterate through 3 scenes (we may want on screen indicators of this?):
* Top scene:    Player counter breakdown (this could be integrated with middle scene)
Maybe show player counts in oval, with current player bottom center

* Middle scene: Dice interaction (main/default scene)
Show what hand is currently on screen (before or after roll)
Some indicator of which player it is. Accompanying this, we should current players counter count. (and maybe next players counter count).

* Bottom scene: Hand reference
2 column list. Indicate what hand dice currently are in list

left and right arrows (crank alternate input) iterate through dice. B toggles hold.
A locks in to roll. From that point, shake events rolls, b goes back to dice.

Post roll event, we display dice and display new hand.
At this time, user audibly claims hand.

We indicate to current player to provoke a potential challenge. Current player sees ui options "I was challenged" "pass it along/no challenge"
Once current player audibly receives the challenge and makes prior ui selection, we take current to a "pass to player #/player name" page and wait for "a" button.

Next player (henceforth referred to as current player), take playdate and presses "a" to accept console.
Once done, if no challenge was made, we're back at the beginning of this UX flow.
If a challenge was made, user is presented with two options: "challenge won" vs "challenge lost"
If challenge won, prior player loses a counter and play continues with a new round. New round may be absent prior player if they lost their last counter.
If challenge lost, current loses a counter.

(special case, if lost challenge cause current player to lose their last counter, then indicate pass to next player to start new round).


Challenge won -> prior player to "next"(current player)


## Title screen UX

Presented with title screen: two options: "how to play" and "start a game"
"how to play" has rule instructions (if doesn't fit on page, use crank and up/down to scroll(maybe scroll))

"start a game" -> request player count -> input player names yes/no
if player names yes -> player names loop (passing the console?) -> move on

if player names no -> move on

input counter count (default to 5)

begin game.

## Backend needs

* Need to store player counter counts. Needs to scalable to player count and data structure needs to be highly accessible. Needs to have some unique identifier for player.
* Need to know index/current player (depending on implementation is a given)
* Need to keep dice state throughout. Be able to mark certain dice as "held". When rolled, replace non held dice with random number.





 





