# Project description

## Motivation

Poi is a performing art that features cool tricks (many involving circular motions) with object manipulation. However, it is difficult to describe moves in a systematic way because there are many factors that distinguish one move from another. A domain-specific language (DSL) would make it easier to describe existing moves and create new moves that can be broken down into simple motions. 

Why a language and not a simulator? A language can help express my idea because it can combine small motions (building blocks) into complex tricks. On the other hand, poi simulators vary greatly and are typically hard-coded to animate specific moves. What they have in common is that there is some representation of poi moves, so a language can be the common thread among poi simulators.

## Language domain

The domain is creating notation for poi moves. This domain is useful because many simulators rely on some representation of poi moves and because poi moves are generally hard to describe without a visual demonstration. Simulator programmers can benefit since they can use my DSL to translate syntax into their simulator's representation of poi moves. In addition, people who want to learn or create moves can use my DSL to understand how simple circular motions are organized to create cool tricks.

I found a few poi simulators online. These are more on the systems side rather than the language side, and the available moves are limited to what has already been pre-made. Still, they are good at animating individual moves.

[Flower Simulator](http://www.rationalpeople.us/double.html) is a great tool for visualizing a specific move (flower) in 2D. I can't find the source code though.

[Poi Compound Circle Patterns](http://stevecj.github.io/html-js-recreations/poi-spinning-simulation.html) has the fewest features and is the most limited in terms of variety of moves.

[2D Poi Simulator](https://rfong.github.io/poi/) is another simulator focusing on flower patterns. 

[VisualSpinner3D](http://www.spinmorepoi.com/theory/) (may not work on Chrome if it blocks iFrames) is the most influential simulator for me because it the most expansive one I have found. Also, from looking at the source code, there is a DSL-like representation of poi moves. These "recipes" are designed specifically for this simulator, but I like how they represent poi moves. My implementation will likely be reminiscent of these "recipes", though my goal is to create a language for all simulators (and real people).

## Language design

In one sentence, my DSL design would be: data interpretation to translate text (in my syntax) into an internal representation for describing poi moves.

A program in my language would parse the syntax and create a notation for poi moves based on the properties of circular motions. In addition, a program should be able to create a choreography of poi moves by arranging moves on a time scale. For now, I have been thinking that the input could be a text file with the syntax. The output could be another text file containing the intermediate representation, or in the future, this internal representation can be used with poi simulators. Since many poi simulators use JavaScript, it might be helpful to use JSONs in my design (I haven't decided on a host language yet, but JavaScript is one possibility).

Some errors might be the user not providing enough info for a single motion. This is a problem because I want the motions to have enough information to be unambiguous. In this case, I would have to display error messages that state exactly what information is missing. In addition, this DSL could create a choreography that is physically impossible to perform. However, I will choose to not throw errors for impossible moves because I want to simulate motions, not physics.
