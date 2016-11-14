Critique by: Farhan

In today's class we went over the prototype and simple demo exercise.  We wrote an example program to represent an "extension" move in Poi.  

Given the example syntax in your notebook, it was straightforward to come up with the solution.  Overall, the user experience was organized and intuitive.  I like that each move is declared as a variable, and each of these moves can be chained as part of a choreography or used repetitively.  This is intuitive and keeps the code organized and readable. 

The biggest issue that I saw with the current syntax is the heavy dependence on the parameters, and therefore the importance of the ordering of the parameters.  While it was easy to successfully create the move when looking at example code, new users may be confused with the order that parameters get passed. Does `clockwise` or `counterclockwise` always come before `inspin`?  Are these parameters always required? These are some questions a new user would have to deal with, and having the memorize the order parameters get passed in is not ideal.  We talked about potentially having key-value pairs to more clearly indicate what each parameter is changing/what it does. You mentioned this as a problem when `(extended, antispin, ccw)` and `(extended, ccw, antispin)` had different results, so this is something that should be addressed.  

Something else to consider is potentially supporting continuous or infinite movements.  Currently, it seems that movements occur a finite number of times, defined by the `*` operator or by the `x-rotations` parameter.  We talked about how it'd be nice to have some way to have a movement continue indefinitely in the simulator.  It seems that simulators do support this behavior, so that would be something nice to support in the DSL.

In terms of operator precedence, my intuition would be that `*` would take precedence over `~`.  In your example `3petalflower ~ 4petalflower * 2`, I'd expect this to show a 3petalflower followed by two 4petalflowers.  I wonder if you'd want to implement support for parentheses to make precedence more clear for your users, as you brought up two precedence issues in this week's notebook. 

Overall, I think you have made great progress on your syntax with some minor tweaks to be made.  Nice job!