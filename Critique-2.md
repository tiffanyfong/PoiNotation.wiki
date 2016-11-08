Critique by: Ross Wollman

Tiffany's continued thinking about how to choose terms to make their
Poi language accessible to both Poi-experienced users and beginners
is both important and valuable. Given a specific enough domain, the
issue of bridging standardized vocabulary and language accessibility
is amongst one of the most difficult challenges. Given Poi's specificity,
I think it is reasonable to incorporate standard terminology in your
domain, but fully document to the user what it's "verbose" meaning
is in terms of the more approachable terms.

> How specific should I be about counterclockwise/clockwise rotations?

Based on what you have described about Poi it seems that you need to have
enough levels of specificity in which you can describe the arm's spinning
direction from the handle's spinning direction as either none, counterclockwise,
or clockwise. As you mentioned, there are standardized terms for different 
handle and arm spinning combinations (like "anti-spin" and "in-spin"), so I think
it would be fair to incorporate those into your language as shortcuts for their
more verbose forms in which the arm and handle components are specified. With this,
I don't think your IR would need to change since specifying a move as "in-spin"
or "anti-spin" simply adjusts the two fields in the objects. For users who may
be unfamiliar with these terms, you could explain "in-spin" and "anti-spin"
in plain words as well as their underlying representation.

> How should I deal with OnePoiMoves and TwoPoiMoves in a choreography?

I think modifying your object hierarchy may simplify the logic here:

A `TwoPoiMove` is composed of two _`PhasedOnePoiMoves`_ and then choreography
is a sequence of `TwoPoiMoves` and `PhasedOnePoiMoves`. I'm not entirely sure
how the phasing works, so in next week's notebook entry if you could add a 
blurb about that I will be able to be more helpful.

> [D]oes the IR make sense to you?

The IR makes sense to me; however, I would change your use of `Int`s to specify
spin direction to be a different datatype that couples the word with it's meaning
more. Although you could create constants for `-1`, `0`, `1`, an enum-like type
may suit its use better limiting the options. Here is an example of enum's if you've
never encountered them before in Java: https://docs.oracle.com/javase/tutorial/java/javaOO/enum.html
and then another helpful link for more specifics in Scala: http://alvinalexander.com/scala/how-to-use-scala-enums-enumeration-examples

> As a non-poi person, do the spatial terms and representations make sense?

Yes&mdash;I think you've chosen simple enough units of movement that correlate to the
fields in your IR, that I&mdash;as a non-Poi person&mdash;could determine the meaning
of. The one major thing I'm confused about is how you determine if you are using your
left or right hand? I'm assuming a two poi move (or even a one poi move) have targeted
hands, but I don't see that in your IR. Perhaps you could add another field the move
object that specify this. If some move's don't require you to specify, this could
be an Optional value.