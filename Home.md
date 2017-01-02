Welcome to the EclairMax wiki!

This is a small school project I did in my 2nd year to prepare for competitive exams. Given a vector or discretized representation of a road this program computes an optimal disposition of lights, meaning that all the road area is lit and the ratio between the total illuminated area and the area of the road is maximal.

This is a proof of concept so this ignores the limitations of the electrical grid (although we can imagine the lamps are powered by solar energy) and it assumes the lamps cast light uniformly so the lit area is circular. However, this can be easily upgraded by changing the distance used (here the classic, cartesian one) by a less orthodox one to model elliptic lit areas (or even more complex geometries using more exotic metric spaces).

I first programmed it in Python during my school project but more recently when I discovered Haskell I realised it would be a good idea to write it in this language because I made an extensive use of recursion that sometimes caused problems with Python and its recursion limit.

I first built a circuit from scratch to test the program on it, it is made from several different types of curves (elliptic, sine, catenary, hyperbolic), and here is the result 

![](http://img15.hostingpics.net/pics/482944figure1.png)

You can see how the ratio between the total illuminated area and the area of the road evolves and the result for the radius which maximizes the ratio. 

We then tested the algorithm on random cubic Bezier curves :

 ![](http://img15.hostingpics.net/pics/491090figure2.png)

Cubic Bezier curves are nice because we can easily generate a lot of them randomly and if we join them while aligning the control points, the resulting curve has G1 geometric continuity (basically the direction of the curve is continuous) which is a meaningful characteristic if you want to model realistic roads. 