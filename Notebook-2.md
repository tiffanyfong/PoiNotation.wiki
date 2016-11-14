# Design notebook entry

## Last week's critique

Ross was very helpful in clarifying what terms he understood in my IR, especially since I am a "domain expert" but he isn't. He did mention that enumerations could limit the IR options more (to get fewer unexpected inputs). Instead of `armSpin = 1, -1, or 0` (integers), I could have `armSpin = CW, CCW, NONE` to represent clockwise, counterclockwise, or no spin. So I made "enumerations" using Scala's case objects. I chose to use case objects instead of Scala's enumerations because I wanted to use pattern-matching in my code.

There is some ambiguity about what a `TwoPoiMove` is, and I'm not even sure what it should represent. My idea was that a `TwoPoiMove` consists of two poi moving at the same time, but not necessarily the same motions. The individual `OnePoiMoves` might have different motions, or potentially two poi could indivudally be doing the same motion, but are "staggered" in their starting position and motion. In this [buzzsaw](https://youtu.be/qoFNNzOERDo?t=2m14s) video, the two poi have the same trajectory and spinning direction, but the two poi are on opposite sides on the circle.

Ross also suggested having `PhasedOnePoiMoves` extend from `OnePoiMoves` and then make the `TwoPoiMoves` consist of two `PhasedOnePoiMoves`. I'm currently debating whether I should just add a `phase` property to `OnePoiMoves`, especially since I have default values.

One thing I won't specify clearly is the left and right hand of the poi, at least not in the syntax (maybe in the IR I can label things as `leftPoi` and `rightPoi`). This is because many poi simulators represent the human body as a single point in space (thus, there is no distinction of hands).

## Description

This week, I came up with a syntax and wrote a parser for some of the syntax. After talking with Prof. Ben, I decided to focus on the most complex simulator ([VisualSpinner3D](http://infiniteperplexity.github.io/visual-spinner-3d/demo.html)) and ensure that everything in my IR can be represented in the simulator. For that reason, I am temporarily (or permanently) not considering `trace` as a property in my IR, since it isn't useful in the simulator.


<b>IDEAL SYNTAX - for one poi</b>

```
// declarations
cwExtension = (clockwise, extended, inspin, 1-rotation)
ccwExtension = (counterclockwise, extended, inspin, 1-rotation)
cwStatic = (clockwise, no-extend, 1-rotation)
3cwExtension = (cwExtension * 3)
choreography = 3cwExtension ~ ccwExtension ~ cwStatic  // (describes 3 clockwise extensions then 1 counterclockwise extension then 1 clockwise static spin)

// the last "name" (on its own line) is the result that will be simulated
choreography
```


<b>IDEAL SYNTAX - for two poi</b>

Moves that use two poi at once are more complex because they involve phases (of a circle). Some two-poi moves are called different names depending on if the two poi are moving together or staggered. But ideally:

```
cwStatic = (cw, no-extend, 1-rotation)
ccwStatic = (ccw, no-extend, 1-rotation)
butterfly = (cwStatic, phase 0) + (ccwStatic, phase 0)
cwbuzzsaw = (cwStatic, phase 0) + (cwStatic, phase 180)
choreography = butterfly ~ cwbuzzsaw

choreography
```

For now, I will focus on single-poi moves and these functionalities: `,` (add properties to one move) and `~` (concatenate moves in time order), followed by `*` (concatenate same move some number of times). I won't go into declarations until later.

My relevant code is found here: [IR](https://github.com/tiffanyfong/PoiNotation/blob/master/src/main/scala/poinotation/ir/IR.scala) and [Parser](https://github.com/tiffanyfong/PoiNotation/blob/master/src/main/scala/poinotation/parser/Parser.scala). As Ross suggested, I incorporated "enums" for describing [Spin](https://github.com/tiffanyfong/PoiNotation/blob/master/src/main/scala/poinotation/ir/Spin.scala). 

Below is the ideal and current grammar for my parser. Right now, it only considers `OnePoiMoves`. 

```
-------------
Ideal Grammar
-------------

program ::= declarations name
declarations ::= dec declarations  |  dec
dec ::= name "=" move

name ::= sequence

// and everything else in the current grammar

---------------
Current Grammar
---------------

num ∈ 𝒵 (non-negative integer)

program ::= sequence
sequence ::= sequence "*" num  |  move "~" sequence  |  move
move ::= "(" move  |  property "," move  |  property ")"  |  ")"

property ::= spin | dir | rotations | extended
spin ::= "inspin" | "antispin"
dir ::= "cw" | "clockwise" | "ccw" | "counterclockwise" | "none"
rotations ::= num "-petal" | num "-rotation"
extended ::= "extend" | "extended" | "no-extend"
```


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

My pressing issues revolve around grammar and parsing, since I would like to polish `OnePoiMoves` before implementing `TwoPoiMoves` and variable declarations.

<b>Operator precedence?</b><br>
My grammar is a little messy, but operator precedence is ambiguous, particularly for `~` and `*` (also, my parentheses are somewhat sketchy). If you have a statement like `3petalflower ~ 4petalflower * 2`, would you expect a tighter binding on `*`, `~`, or neither? A 3-petal flower followed by two 4-petal flowers or a sequence of 3,4,3,4-petal flowers?

<b>Property precedence?</b><br>
Currently, move properties are calculated from right to left (the rightmost properties are added before the leftmost properties). However, I recently found out that `(extended, antispin, ccw)` and `(extended, ccw, antispin)` produce different moves based on my parsing and IR (antispin means that the handleSpin is opposite of the armSpin, which is denoted by ccw). Ideally, both should represent the same move, but now I'm considering changing my IR to incorporate antispin vs. inspin instead of just counterclockwise and clockwise directions...


**What questions do you have for your critique partners? How can they best help
you?**

See bolded above. But now that I'm getting into the code, feedback on the grammar or IR would be nice. Next week, I plan to revise my syntax/IR and incorporate `TwoPoiMoves` or declarations. 


**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

10 hours

