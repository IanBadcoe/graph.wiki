#Theory (WIP)

##Representation

I shall be representing playable game levels as graphs.  Obviously this suits some sorts of levels better than others.  "Big open field" is a bad fit for a graph, but "selection of rooms linked by corridors" is a good fit.

    start -> end

is the simplest possible level graph.

"start" represents the player's entry point.  Multiple entry points are not considered here but you might adapt these ideas in several simple ways to give some degree of multiple entry, without having to design a class of completely general graphs that make equal sense from multiple different starts.

"end" is the player's exit point.  This is the primary objective of the level.  Multiple exit points are easily extended from what is discussed here because they have similar properties to secondary objectives, which we will consider.

"->" indicates a connection between the entry and exit points.  Note that the connection is not one way.  The arrow merely indicates which way is "forwards" (or "deeper" or "away from the entrance").  Note that idea here is not to indicate distance of any sort but merely a partial ordering to the sequence in which the player can visit the locations.  "->" is a "directed edge" on the graph

##Locations

"start" and "end" and any other lower-case words or letters I put between arrows are nodes in the graph that represent "locations" or "rooms".  Note that I say nothing about size of locations "the broom closet", "London" and "Parallel Universe 47" can all be single nodes.  All that matters is, however much action/travel/plot/content there is inside them, the design of the level permits only certain journeys between them.  I shall also use upper-case symbols to represent indeterminate contents of nodes, either just algebraic symbols for single locations (A, B, C) but also as place-holders where larger bits of graph can be subsequently be inserted (non-terminal symbols in our "level grammar", if you like.)

##Orders of Play

I will use long arrows "--->" to indicate actual journeys, rather than the possible journeys (corridors) meant by short "->" arrows.

    A -> B -> C

A to B, B to C, B to A and C to B are all valid journeys.  A ---> C is not a valid journey because it cannot be done without passing through B on the way.  This matters because B might be impassible, because it is a locked door, for example.

    A -> B -> C

Orders of play (OOPs) are legal sequences of valid journeys.  On this graph:

    A ---> B ---> C

is a valid journey because:

1. "A" is nearer the start (from the direction of the short arrows), and
2. A to B and B to C are both permitted.

Note that:

    A ---> B ---> A ---> B ---> C ---> B ---> A

is also a valid OOP (say for a very indecisive player) because the short arrows represent travel in either direction and the direction of the arrows implies only a partial ordering.  You cannot get to B without first going to A, but after that you are quite free to return to A if you wish...

This becomes especially important when there are branches:

    B
    ^ 
    |
    A -> C

On this graph:

    A ---> B ---> A ---> C

and

    A ---> C ---> A ---> B

are both valid OOPs.  Nothing is known about the order of visiting B and C, only that A must come first (and also between them.)

##Properties of level graphs

That it can be useful to think about.

###Possibility

This is the simplest requirement.  That anything we create be possible.  Note that for a real game you might want to distinguish possible from playable.  e.g. in "impossible" I am specifically thinking about structural problems that might make end unreachable.  e.g. trivially:

    start                 end

More interestingly, we can consider locked doors (D#) and Keys (K#).  The "#" denotes a number to show which key fits which locks.  Initially locked doors that the player must open as part of sequencing the level are what I mean here.  Doors with other intents, say that you close and lock to keep safe from attack, have different semantics.

A door/key pair can make a level impossible:

    start -> D1 -> K1 -> end

because the key is behind the door.  Play proceed because there is no OOP that reaches end.  This is easily seen on this graph as the arrow from D1 to K1 shows that the latter is "after" the former.  However note that arrows are only informational (they let us know about expected ordering when a fragment is removed from the rest of the graph).  It is perfectly possible to add some other connection that allows the player around the door.  There can be a purpose to this, say if the route around D1 is very dangerous but once undertaken once you get the key and so can take the D1 short-cut in further journeys.  In that case the arrow between D1 and K1 should be reversed as the partial ordering has become K1 ---> D1:

    start -> X <- D1 <- K1 -> end
             |          ^
             v          |
            Obs   ->    Y

(Obs represents a generic obstacle.  J is just a junction...)  I've left the end where it was on this, which doesn't make total sense as the player has no need to return through D1, however whether a player exits as soon as they see the end depends on higher-level aspects of the game mechanic.  They may have reasons (maximising score) not to exit immediately.  Also, we can consider this as a mechanism for a level fragment that might make sense inside larger levels, in which case thinking of this as a "key acquisition" mechanism and inserting other D1s makes sense:

             D1 -> end
             ^
             |
    start -> X <- D1 <- K1
             |          ^
             v          |
            Obs   ->    Y

##Borromean Doors

Let's consider something more complexly wrong:

    start -> X -> D1 -> K2 -> end
             |
             v
             D1 -> K1

again this is impossible but not in any way that simple ab

###Triviality

###Difficulty

###Fun