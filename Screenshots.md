4th November 2015 -- proof of concept for simple deployment of door/key pairs:

![Proof of concept for door/key pairs](http://s12.postimg.org/gh839j8gt/Screenshot_2015_11_03_23_35_04.png)

**Explanation:** Starting from start you need to pass door:1, but key:1 is behind door: 2...  going the other way you can only pass door: 4 after passing the "obstacle" to get key: 4.  Then you face doors 3 and 5.  You can overcome another "obstacle" to get key: 5 and opening that door gives you key: 3, which opens door: 3 and finally gives you key: 2...  that gives you key: 1 and you are done.

The point is to show that no doors are impossible (key behind them) or trivial (you can walk around them).

The former is solved here.  The latter is more side-stepped as there are no loop generators in this set of templates, but I believe a more powerful way of specifying the graph rewrites might cover that.

---

3rd November 2015 -- Experiment with "voids".  Nodes that do nothing except force holes in the layout.

![Experiment with holes](http://s8.postimg.org/ffwjw17z9/With_voids.png)