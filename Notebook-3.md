# Design notebook entry

## Last week's critique

Farhan gave good insight into my project. Following his suggestions, I implemented operator precedence (`*` has a tighter binding than `~`) and parentheses, which group operations together if they don't follow the "natural" order of operations. 

He also mentioned that there was some ambiguity in having a tuple represent a poi move, especially because the order of poi properties should not matter in describing a move. Thus, I changed my parser so that poi moves can be represented as JSON syntax. That way, each property has a clear key and value pair.

Farhan also suggested an "infinity" multiplier so that moves can be repeated continuously, but I won't do that because that should be the simulator's responsibility.


## Description

This week, I updated my grammar and parser to provide a more user-friendly syntax. I added operator preferences and now moves are described in JSON-like syntax (which is familiar to JavaScript developers who build simulators).

I also implemented a "Main" program for my DSL. Currently, it uses an EvalLoop (like in the Calculator external lab in class), but ideally I want a way to say ```sbt run SOMEFILEPATH```, instead of doing ```sbt run``` and then prompting the user for a file path.

Below is some sample syntax and output that describes two "extension" moves and one 4-petal antispin flower move.
```
SYNTAX
{extended: true, rotations: 1} * 2 ~ {extended: true, handle: antispin, petals: 4}

PARSED OUTPUT
List(OnePoiMove(true,CW,CW,1), OnePoiMove(true,CW,CW,1), OnePoiMove(true,CW,ANTISPIN,3))
```

My next task is converting my IR into syntax/code that can be used in poi simulators. Because my DSL is in Scala but the simulators use JavaScript, I can't directly incorporate my DSL with the simulator. However, one version of the [VisualSpinner3D](http://infiniteperplexity.github.io/visual-spinner-3d/composer.html) simulator can take in a JSON input and simulate those moves.

Below is a VisualSpinner3D JSON example. The most important part is the array of moves.
```
{
	"prop1": {
		"hand": {
    		"radius": 1,
    		"azimuth": "NINE"
  		},
  		"prop": {
    		"azimuth": "NINE"
  		},
  		"color": "blue",
  		"moves": [
    		{
      			"recipe": "extension"
    		},
    		{
      			"recipe": "extension"
    		},
    		{
     			 "recipe": "antispin",
     			 "name": "Four-Petal Anti-Spin Flower"
    		}
  		]
	}	
}
```

Because VisualSpinner3D simulates moves based on specific names and recipes, I can't simulate new moves (created by my DSL). Moreover, the easiest way to demo the simulator is to squish my IR into a single recipe (hard-coding). But the important takeaway is that my DSL can describe new moves and routines. And if simulators used my DSL, then users will have more freedom to describe poi moves instead of being forced to know the specific terminology.

One last thing: I don't think I will have time to implement variable declarations (`name = {rotations = 1}`) or TwoPoiMoves due to lack of time. I realize now that an internal DSL would make variable declarations much easier (plus there are existing json libraries), but this is doable with an external DSL / parser. I did ask Prof. Ben about the grammar of variable declarations, but it's quite complicated and I would rather focus on the semantics (transforming the IR into simulator syntax/input).


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I need to convert my IR into a raw JSON string. I know a Scala framework (Lift) that can easily make JSONs, but it seems like I have to pattern match my IR to output the correct name for a specific move. I don't like how it's hard-coded, but delving into the complicated simulator code would not be time-efficient (especially since I am a novice at JavaScript).

If time persists, I would like to incorporate other simulators or work on getting variable declarations into the grammar/parser.


**What questions do you have for your critique partners? How can they best help
you?**

How do I make my Scala program run through command-line like ```sbt run FILEPATH```? The Piconot homework can do this because it uses JFXApp, but I'm not sure if I need JFXApp otherwise (after all, I'm not displaying a piconot maze UI).

Other than that, I'm not sure what to ask for, because parsing variable declarations will drastically change my IR, and I don't know how much time I have for that. But my codebase is still relatively small, so feel free to make  suggestions about my code.


**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

8 hours
