# Design notebook entry

## Last week's critique

Farhan mentioned a few aspects that could slow down the project or require a lot of time to create a good-enough language.

<b>Terminology</b>

There are some terms that are very familiar to the Poi community (i.e. flower, petals), and I have to think about how to use or exclude these terms in my DSL. However, many of my Poi friends don't have much time to test my DSL, so I will rely on testing with users relatively unfamiliar with poi.

For now, I will avoid using poi-related terms in the move properties but allow these terms to be names of a particular move. For example, "three-petal-antispin-flower" is a name of a poi move, but the IR properties will uses more generic terms like "rotations" and "armSpin" (see actual work on language design).


<b>Amount of detail in describing moves</b>

I want my poi moves to have enough description, but not require too much of the user. Part of it is choosing a few specific properties for each poi move; the other is potentially building on top of poi moves.

i.e. A poi move can be another poi move (flower) but with additional or overwritten properties.


<b>Slow to start</b>

Scala vs. JavaScript as the host language? External or internal DSL? I could spend weeks thinking about these two questions, and I know if I don't decide immediately, it's only going to hold me back even more. I decided just to pick the ones that seem relatively quick to implement just to get the ball rolling. I can always implement different versions of my DSL later (or in my own free time after the semester).



## Description

This week, I have been trying to come up with an internal representation (IR).

First, some physical definitions. The poi (ball, glowstick) hangs on a string attached to the hand. The hand is naturally attached to the arm's shoulder. So there are two possible circular movements: the arm/shoulder and the handle/hand. 

The IR is a `Move`. Each poi move only covers motion for one arm rotation. Meanwhile, the handle can rotate multiple times per one arm rotation, giving the appearance of fast moves.

- A `OnePoiMove` is a `Move` that uses only one poi. Its properties are:
  - extend: Int
    - describes how far the arm extends outward relative to the body's center
    - 0 or 1
  - armSpin: Int
    - describes which direction the arm is rotating
    - -1 (counterclockwise), 0 (no rotation), 1 (clockwise)
  - handleSpin: Int
  	- describes which direction the handle is rotating
  	- -1 (counterclockwise), 0 (no rotation), 1 (clockwise)
  - rotations: Int
  	- number of handle rotations per one arm rotation
  	- nonnegative integer
  - trace: String
  	- shape that the hand makes in the arm rotation
  	- "circle", "triangle", "square"

So, we could have something like this:

```
cwStatic = OnePoiMove(extend = 0, armSpin = 0, handleSpin = 1, rotations = 1, trace = "CIRCLE")

cwExtension = OnePoiMove(extend = 1, armSpin = 1, handleSpin = 1, rotations = 1, trace = "CIRCLE")
```

I want to extend or inherit poi moves, like a "four-petal-antispin-flower" can extend (or is) a "flower". So ideally, this will be incorporated in the IR.

```
cwFlower = OnePoiMove(extend = 1, armSpin = 1, handleSpin = 0, rotations = 0, trace = "CIRCLE")

three-in-spin-flower = flower.copy(handleSpin = 1, roations = 2)
```

I also want a default "still move", where the poi is not physically extended outward and is not spinning.

```
still = OnePoiMove(extend = 0, armSpin = 0, handleSpin = 0, rotations = 0, trace = "CIRCLE")
```

In addition, some move names only make sense when using two poi at once. Thus, a `TwoPoiMove` is a `Move` that combines the motions of two poi. In addition, where the poi are in relation to each other will also distinguish different moves. This can be represented as a starting phase.

```
case class TwoPoiMove(poi1: OnePoiMove, phase1: Int, poi2: OnePoiMove, phase2: Int)

butterfly = TwoPoiMove(poi1 = cwStatic, phase1 = 0, poi2 = ccwStatic, phase2 = 0)
cwBuzzsaw = TwoPoiMove(poi1 = cwStatic, phase1 = 0, poi2 = cwStatic, phase2 = 180)
```

^ You can search for butterfly, buzzsaw, and extension glowsticking moves on Youtube.

Lastly, a `choreography: List[Move]` will be the final result of the IR. I'm currently debating what will happen if different types of moves are mixed.




## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

<b>How specific should I be about counterclockwise/clockwise rotations?</b> Because most of the time, doing a move counterclockwise or clockwise doesn't really change the move, unless the directions are relative between the arm and the handle. In the poi community, "in-spin" means that both the arm and handle are moving counterclockwise or clockwise. "Anti-spin" means that the arm is moving counterclockwise while the handle is moving clockwise, and vice versa. If I were to include "in-spin" and "anti-spin" in my IR, what else do I need to change or remove?

<b>How should I deal with OnePoiMoves and TwoPoiMoves in a choreography?</b> Maybe implicitly convert OnePoiMoves to TwoPoiMoves but make the undefined poi disappear or be still.

I am also trying to figure out "default" moves/properties since that could make my syntax less verbose. Granted, I haven't fully thought of a syntax yet.


**What questions do you have for your critique partners? How can they best help
you?**

Basically the bolded questions above.

Also, does the IR make sense to you? As a non-poi person, do the spatial terms and representations make sense?

**How much time did you spend on the project this week?**

6 hours?

