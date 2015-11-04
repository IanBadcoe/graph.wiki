#Theory (WIP)

##Representation

I shall be representing playable game levels as graphs.  Obviously this suits some sorts of levels better than others.  "Big open field" is a bad fit for a graph, but "selection of rooms linked by corridors is a good fit.

    Start -> End

is the simplest possible level graph.

"Start" represents the player's entry point.  Multiple entry points are not considered here but you might adapt these ideas in several simple ways to give some degree of multiple entry, without having to design a class of completely general graphs that make equal sense from multiple different starts.

"End" is the player's exit point.  This is the primary objective of the level.  Multiple exit points are easily extended from what is discussed here because they have similar properties to secondary objectives, which we will consider.

"->" indicates a connection between the entry and exit points.  Note that the connection is not one way.  The arrow merely indicates which way is "forwards" (or "deeper" or "away from the entrance).  Note that idea here is not to indicate distance of any sort but merely a partial ordering to the sequence in which the player can visit the locations.  "->" is a "directed edge" on the graph

##Locations

"Start" and "end" and any other words or letter I put between arrows are "locations" or equivalently "nodes".  Note that I say nothing about the size of locations "the broom closet", "London" and "Parallel Universe 47" can all be single nodes.  All that matters is, however much action/travel/plot/content there is inside them, the design of the level permits only certain journeys between them.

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

###Possibility

###Triviality

###Difficulty

###Fun