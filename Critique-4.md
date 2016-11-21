Critique by: Ross Wollman

Tiffany's new syntax that looks like JSON with some syntactic sugar to capture
move rotations and sequences of moves is a clean looking change from the 
previous syntax. As Tiffany mentioned, I agree that variable names would be be nice to
avoid writing long strings of moves (especially in choreography with repeated
moves), but due to time this will not be implemented.

> How do I make my Scala program run through command-line like `sbt run FILEPATH`? The Piconot homework can do this 
> because it uses JFXApp, but I'm not sure if I need JFXApp otherwise (after all, I'm not displaying a piconot 
> maze UI).

I'm not an `sbt` expert, but I believe if you add a rule to your sbt build file you can give it an entry point into your project similarly to a Makefile. In other words, you can tell it which class/function to run first. Here's a tutorial to check out: https://www.safaribooksonline.com/library/view/scala-cookbook/9781449340292/ch18s10.html Alternatively, if you don't want to deal with sbt but want an automated build, you could write a Makefile or shell script. In fact, at the end of your project, you will likely need this to string
together the different components of your project.

As we discussed in class, the simulator does not allow you specify generic properties and it only lets you describe specific named moves. This will likely pose a challenge in being able to compile your DSL into JSON that is fully compatible with the simulator. Looking through the source code of the simulator, it looks like the authors specify their named moves in the exact properties you have chosen to include in your DSL, so with some
minor(?) hacking on the simulator backend, perhaps you could make it more compatible. 

I imagine a high-level workflow:

1. Parse external DSL into your IR.
2. Reformat IR and output it in JSON format.
3. Feed it to a JavaScript utility script that has the simulator lib available to it. Produce the moves in the JS.
4. Run the simulator.
