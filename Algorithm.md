The algorithm consists of two phases:

1. Graph complexification -- Graph re-write rules are used to grow the graph in a way that preserves the topological sense of the level.  After each re-write the geometry of the graph is "relaxed" using forces between components to drive them to their desired separations.  Edges are lengthened and corners inserted as necessary.

2. Detailed geometry creation -- Circles for rooms and lines for corridors are replaced with walls and corners.  Relaxation of this produces the finished geometry.