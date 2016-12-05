# Design notebook entry

## Last week's critique

Ross had good insight on his critique, but I ended up using none of his ideas. I found out that `sbt` does allow arguments (`arg` array) just as in other programming langauges like Java and C++. So I didn't need to build a Makefile (as per Ross' suggestion) to allow users to type `sbt "run XXX"`, which runs the program given a text file `XXX`.

For converting my IR to JavaScript JSONs, Ross suggested feeding my IR into a JavaScript utility script that has the simulator library and then running the simulator from there. However, I didn't want to deal with JavaScript, so I created raw JSON strings instead. Then, users would go to the simulator page and input the JSONs directly. It's not the smoothest way to simulate poi moves, but it gets the job done.

## Description

This week, I updated the README with information on using the DSL and writing valid DSL syntax. I also wrote functions that converted the IR into JSON input for VisualSpinner3D and URLs for 2D Poi Pattern Visualizer so that DSL poi moves can be simulated on existing simulators. Specifically, I used pattern matching to convert the IR into specific moves in the simulator. Much of this was "hard-coded" in that I knew which moves correspond to which IRs.

However, because the simulators are limited, not all moves in my DSL can be animated. For [VisualSpinner3D](https://infiniteperplexity.github.io/visual-spinner-3d/composer.html), I do not display errors to the user; instead, an un-simulated move is simply dropped from the list of poi moves in the JSON. For [2D Poi Pattern Visualizer](https://rfong.github.io/poi), I explicitly print "CANNOT BE SIMULATED", since this simulator configures settings via URLs and has minimal error-handling itself. 

Both simulators appear to only simulate clockwise-moving moves. My current solution is to completely ignore the general direction, and just simulate the moves if all the other properties align.

The drawback for both error-handling methods is that it is difficult to pinpoint exactly which move cannot be simulated, especially if the choreography is long. One idea is to convert the IR back to DSL syntax in order to pinpoint moves, but that seems completely off track from the intended purpose of a DSL.

On another note, I also removed the ability to write `petals` to replace `rotations` in the DSL syntax. This is because I do not distinguish `petals` and `rotations` in my IR, and they have different meanings depending on the `handleSpin` (particularly in-spin vs. anti-spin). To make it simple, I decided to throw out `petals` for now.


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I will document future goals and ideas in my repository.

But error-handling seems to be minor enough to work on, especially when dealing with the simulators. I should also add documentation in general.


**What questions do you have for your critique partners? How can they best help
you?**

From now on, I intend to only make minor code changes (if any). Nevertheless, I would like you to try installing and running my DSL to evaluate the output. Are the README and output instructions clear? Does the simulation make sense with the DSL syntax (ignoring that it only simulates clockwise moves)?


**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

10 hours this week, 4 over Thanksgiving

