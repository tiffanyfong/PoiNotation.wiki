# PoiNotation

A domain-specific language (DSL) written in Scala for describing and choreographing poi moves.

## Introduction

Poi is a performing art that manipulates objects to create cool tricks, which often involve circular motions. However, it is difficult to describe moves without a visual demonstration. Moreover, there are many factors (body movements and positions) that distinguish one move from another. A DSL would make it easier to describe existing moves, create new moves, and build a choreography of poi moves. 

Specifically, simulator programmers can benefit from PoiNotation because they can translate the syntax into their simulator's representation of poi moves. Also, people who want to learn or create moves can use my DSL to understand how simple spatial motions affect these cool tricks.

Why a language and not a simulator? A language can build complex tricks from simple motions. On the other hand, poi simulators vary greatly and are typically hard-coded to animate specific moves. All simulators have some representation of poi moves, so a language can unify these poi simulators.

In my DSL, I make use of two simulators: [2D Poi Pattern Visualizer](https://rfong.github.io/poi/) and [VisualSpinner3D](https://infiniteperplexity.github.io/visual-spinner-3d/composer.html). The first simulator focuses on common flower patterns, while VisualSpinner3D has many features and can animate a variety of poi moves in 3D.


## Language Design

Users write programs in text files. Poi moves are represented as JSONs with spatial properties and are sequenced with `~` and `*` commands (see [Example Programs](#example-programs) for more syntax details). Because the syntax has no specific host language flavor, it is simpler and easier to use than a general-purpose programming language.

PoiNotation's computational model is data interpretation for poi moves. The only data structures in this DSL are JSONs and Scala's case classes. Users create individual poi moves in JSONs and build choreographies by concatenating these moves. Then, moves are converted into case classes (for the IR) and manipulated to work with existing poi simulators. Currently, the outputs include JSON inputs for VisualSpinner3D and URLs with embedded settings for 2D Poi Pattern Visualizer.

Parsing errors occur if users don't use the specific keywords for describing poi moves. The only accepted properties are `extended`, `rotations`, `armSpin`, and `handleSpin`. Furthermore, each property can only have specific values. An `armSpin` must be `cw`, `ccw`, or `none`, whereas `rotations` must be a nonnegative integer. Scala's failure methods communicate these parsing errors to the user via the command-line interface.

A more subtle error is not having enough information for a poi move. Moves in PoiNotation are built on top of a default move with pre-selected properties, so this won't cause explicit errors. However, the user may not expect the program's output, which attempts to fill in missing information according to default moves.

Most error checking is done through the parser, which can detect invalid properties and incorrect syntax. All current functionality is done through the command-line interface.

Apparently, [VisualSpinner3D](https://github.com/infiniteperplexity/visual-spinner-3d) has a DSL-y way to describe poi moves with "recipes" and "variants", which extend recipes. Most recipes have a name, spin (inspin or antispin), petals, and extend property. There are lots of other properties specifically for simulation. While PoiNotation was inspired by VisualSpinner3D, my DSL is much simpler and allows users to create choreographies of poi moves, whereas VisualSpinner3D is complex and is fine-tuned for individual moves.



## Example Programs

Poi moves are represented by JSONs containing spatial properties. A single poi move spans one circular arm rotation; in other words, it only contains motion for 360 degrees. Poi moves can be concatenated (`~`) or duplicated some number of times (`*`) to create choreographies. The order of operations is as follows: parentheses, `*`, `~`.

Currently, PoiNotation supports the properties below.

| Property     | Description                                   | Accepted Values                   | Default |
|--------------|-----------------------------------------------|-----------------------------------|---------|
| `extended`   | the arm's distance from the body              | `true, false`                     | `false` |
| `armSpin`    | the arm's rotational direction                | `cw, ccw, none`                   | `cw`    |
| `handleSpin` | the wrist's/handle's rotation direction       | `cw, ccw, none, inspin, antispin` | `cw`    |
| `rotations`  | number of handle rotations per 1 arm rotation | any nonnegative integer           | 0       |

Any unspecified property will use the default value. Thus, `{}` is equivalent to `{extended: false, armSpin: cw, handleSpin: cw, rotations: 0}`, which represents a non-moving poi.

Input 1: two extensions followed by a 3-petal antispin flower
```
{extended: true, rotations: 1} * 2 ~ {extended: true, handle: antispin, rotations: 2}
```

Input 2: clockwise extension (default direction is clockwise) followed by 3 counterclockwise extensions
```
{extended: true, rotations: 1} ~ 
{extended: true, armSpin: ccw, handleSpin: ccw, rotations: 1} * 3
```

Output 1.1: JSON input for [VisualSpinner3D](https://infiniteperplexity.github.io/visual-spinner-3d/composer.html) simulator.
```
{
  "prop1":{
    "hand":{
      "radius":1,
      "azimuth":"NINE"
    },
    "prop":{
      "azimuth":"NINE"
    },
    "color":"blue",
    "moves":[{
      "recipe":"extension"
    },{
      "recipe":"extension"
    },{
      "recipe":"triquetra"
    }]
  }
}
```


Output 1.2: URLs for [2D Poi Pattern Visualizer](https://rfong.github.io/poi). Each URL contains settings that simulate an individual move.
```
https://rfong.github.io/poi/#options={}&patterns=["extension","---"]&args=[null,null]

https://rfong.github.io/poi/#options={}&patterns=["extension","---"]&args=[null,null]

https://rfong.github.io/poi/#options={}&patterns=["n_petal_antispin","---"]&args=[[3,45,0],null]
```



## Language Implementation

I used Scala to implement PoiNotation because I am proficient in Scala and because case classes are good data structures for storing poi properties. Moreover, Scala's parsers and pattern matching features made the implementation easier. While the simulators are typically programmed in JavaScript, I am less familiar with it, so I would have spent much more time learning JavaScript instead of the language design. 

Both an internal or external DSL would suffice for PoiNotation. I chose an external DSL because I wanted a flexible syntax (should I change it in the future). Also, I didn't want to make Scala knowledge a requirement for using PoiNotation. However, an internal DSL would also work because there is no real need to remove all host language flavor since PoiNotation could benefit simulator programmers. Furthermore, I realized late in the semester that implementing variables in the syntax (i.e. `extension = {extended: true, rotations: 1}`) is much more difficult for an external DSL. But currently, an external DSL works for PoiNotation.

The architecture is split into three main components: front (syntax), middle (IR), and back-end (output for simulators). As mentioned [earlier](#example-programs), the syntax contains JSONs with spatial properties for poi moves.

The IR is a list of `OnePoiMove`s. Below is the case class declaration in Scala, with currently supported properties and their default values.

```scala
case class OnePoiMove(extended: Boolean = false, armSpin: Spin = CW, handleSpin: Spin = CW, rotations: Int = 0)
```

I represented the `armSpin` and `handleSpin` as a sealed trait with case objects. Similar to enumerations, this restricts the number of accepted values for spin properties.

```scala
sealed trait Spin { def name: String }
object Spin {
  case object CCW extends Spin { val name = "ccw" }
  case object CW extends Spin { val name = "cw" }
  case object NONE extends Spin { val name = "none" }
  case object ANTISPIN extends Spin { val name = "antispin" }
  case object INSPIN extends Spin { val name = "inspin" }
}
```

The backend converts the IR into simulator input, which is currently represented as Strings printed on the command line.

When a program runs, the syntax is parsed according to the grammar below. JSONs are parsed from scratch in order to ensure valid properties. 

```
num ∈ 𝒵^*
armSpin, bool, handleSpin ∈ regex

program ::= sequence
sequence ::= sequence "~" duplicateMove  |  duplicateMove
duplicateMove ::= duplicateMove "*" num  |  move
move ::= "(" sequence ")"  |  json "}"

json ::= json "," property  |  "{" property  |  "{"

property ::=
  "extended" ":" bool
  |  ("arm" | "armSpin") ":" armSpin
  |  ("handle" | "handleSpin") ":" handleSpin
  |  "rotations" ":" num
```

Since poi moves are built on top of a default `OnePoiMove`, each property the parser finds is added to the default move with Scala's `copy` method for case classes. The `~` and `*` commands appends poi moves to the list of `OnePoiMoves`, which is the final IR. 

Converting the IR into JSON inputs for VisualSpinner3D was straightforward since the JSON has a key-value pair for an array of poi moves. I used Scala's pattern matching to translate my IR into the name for a specific move. While this method is hacky, it is because of the simulator's dependence on specific names and not because of a flaw in the IR.

Converting the IR into URLs for 2D Poi Pattern Visualizer is slightly more difficult because the simulator is simple and can only animate one move. Thus, each move in the IR is translated to a URL (with Scala's pattern matching) for that specific move. Overall, the semantics of PoiNotation relies heavily on typical Scala programming.


## Evaluation

PoiNotation is much closer to a DSL than a general-purpose programming language because users are limited to constructing sequences of JSONs, which are converted into lists of a case class. The language lacks control flow or other complex structures, and it is specific to designing poi moves. On another note, the idea of concatenating JSONs is not unique to the poi domain, but limiting the accepted key-value pairs narrows the domain significantly.

The biggest strength is being able to create choreographies of various poi moves. Not only can users describe a specific move, but they can also chain moves together in a sequence. This is a feature that many poi simulators lack.

However, I see elements of computer science embedded in a DSL that is partially geared to non-programmers. Would non-programmers struggle with JSON and regular expression syntax (`*` to replicate and `~` to concatenate)? What about command-line and Scala's sbt? It is very likely. An ideal approach is to implement a user interface so that users don't need command-line or Scala knowledge to use my DSL, but this is left as future work.

I wrote parser tests in Scala early on, which was very useful since I never did test-driven development before (even though it is strongly encouraged). These tests made it easier to detect bugs when I changed the parser code but expected the same results.

User testing (with programmers) was also helpful in providing suggestions to my syntax. For example, one test user suggested having operator precedence (`*` for repeating moves has tighter binding than `~` for concatenating moves). This helped to create a "natural ordering" in my syntax operators.

I ran into trouble in allowing users to give names to poi moves for reuse (like variable names in programming). This would have been very easy as an internal DSL because most programming languages have this built-in functionality. However, for an external DSL, I would need to distinguish between literal poi moves and variable names. Furthermore, I need to keep track of which names correspond with which move. The implementation would drastically change the grammar, but the benefits of not having to repeat the same move would be worth the effort. PoiNotation is still a functional DSL, but variables would be the first idea to implement in the future.
