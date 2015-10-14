There is a large variety of options that can be chosen for tournaments, as well as some specific to each tournament.

# Tournament Types

## Single Elimination

Single elimination tournaments are the classic advance-to-win bracket, where you only get one chance or you're out.

## Double Elimination

Double elimination tournaments put a spin on the single elimination formula, allowing you an extra chance if you lose a round.

## GroupStage

GroupStage tournaments are a round-robin style tournament, where each competitor has to fight each other competitor. The scores are tallied up at the end to see who wins.

## Free For All

Free for all tournaments pit large groups of players against each other.

## Masters

Masters tournaments are a subtype of free-for-all tournaments wherein everyone is competing at once, and a number of players are eliminated each round.

# Options

## Big Scores

Applies to: All

Increases the max score from 999 to 999,999,999,999, making it suitable for games where scores are tracked not by k/d but rather the games internal scoring mechanism.

## Short Tournament

Applies to: Single Elimination, Double Elimination

Turning on a short tournament gets rid of the 3rd and 4th place match, as well as the second grand final match. Beware, a short double elimination tournament could be considered unfair under certain circumstances.

## Group Size

Applies to: GroupStage

Default: `sqrt(groupSize)`

This is a numeric value that says how big each group in the tournament is.

## Win Points

Applies to: GroupStage

Default: 3

This is a numeric value that determines how many points are earned on a win.

## Tie Points

Applies to: GroupStage

Default: 1

This is a numeric value that determines how many points are awarded to both parties in the event of a tie.

## Break Ties On Score Sum

Applies to: GroupStage

This option determines how points are tallied in the event of a tie after the tournament has ended.

## Round Size

Applies to: Free For All

Default: `groupSize`

This option determines how many players should be in each round. If it is set to a single number, that number is used for each round.

Example: If you have a 16 player tournament, you can set Round Size to `4, 4, 4` to state that there should be 4 players in each round of the tournament (this would be a 3-round tournament).

## Advancers

Applies to: Free For All

Default: 1

This option determines how many players should advance from each round. If it is set to a single number, that number is used for each round.

Example: If you set Advancers to `2, 2`, this says that 2 players from each round should advance to the next round (this would be a 3-round tournament).

## Knockouts

Applies to: Masters

Default: 1

This option determines how many players get knocked out each round. If it is set to a single number, that number is used for each round.

Example: If you set Knockouts to `3, 2, 2`, this would make a tournament with: a 10-player match in round 1, a 7 player match in round 2, a 5 player match in round 3, and a 3 player match in the finals.