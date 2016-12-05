Critique by: Farhan

During today's critique session we went through the improvements and changes we would make to improve the DSL.  There were two things that Tiffany brought up: 

1. Improved error handling for moves that are valid in the IR but not valid in the simulator.  Currently there's only "CANNOT BE SIMULATED" for 2d pattern poi visualizer and there's no error for VisualSpinner3D with the invalid moves simply dropped.  

2. Expanding what users can describe. Simply, it would be nice if there are more moves supported in the DSL.  

We discussed that the first improvement could be executed given the time remaining.  Since it outputs JSON, it is still possible to output some simple string that alerts the user of an error.

The second improvement could go on for an indefinite amount of time.  There will always be moves to add, and at this point Tiffany doesn't plan on any more to the DSL.  A lot of the basic, essential moves are supported thus far and I think that's the current scope of the DSL is appropriate for the project.  

I installed your DSL on my computer and ran it with the `test.bot` file.  It ran successfully, and it's a very simple and easy install and run process.  From my limited understanding of Poi, the simulations do seem to make sense.  I don't quite see or understand what `extension` does; however, the rest of the spin movements do match what I expected the code to do.  One thing that doesn't quite match is the repetition of movements.  It seems that the movements continue infinitely in the simulator, so it's difficult to see the significance of the `*` repetition operator.  I believe we had this discussion earlier in the semester and it's a limitation of the simulator more than an issue with the language.