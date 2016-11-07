# Language design and implementation overview

## Language design

Users write programs via text file or command-line. The programs contains information about poi moves and a choreography connecting the poi moves in a time sequence. 

My DSL is primarily data interpretation. Most of the data structures lie in the internal representation. Since I'm using Scala, I will use case classes to describe Poi `Move`s. The user creates data by creating moves and listing them in a choreography. There isn't much of a control flow, since my DSL is merely describing poi moves and organizing them.

Programs can go wrong if users don't use the specific keywords for describing poi moves (i.e. something along the lines of "unicorn = 42" with result in a parsing error). Parsing errors can be communicated to the user via Scala's failure methods. 

In addition, users may not provide enough information for a poi move. But my plan is to have users build upon a default `still` move, so this won't cause errors, per se. However, the user may not expect the program's output, which attempts to fill in missing information according to default moves.

I am programming my DSL in Scala, which has parsing and testing libraries with error-checking features. Moreover, it can handle command-line and text file input. The tricky part would be connecting to existing poi simulators, which are written in JavaScript, but that's for the later weeks.

I didn't realize this earlier, but [VisualSpinner3D](https://github.com/infiniteperplexity/visual-spinner-3d) has a DSL-y way to describe poi moves. From looking at the source code, it seems to have recipes and variants (which extend recipes). Most recipes have a name, spin (inspin or antispin), petals, and extend property. There are lots of other properties, but that's specifically for simulation. I am slightly worried that my DSL is taking too much inspiration from VisualSpinner3D, but hoping making a choreography will influence my design in a way that is different from VisualSpinner3D, which does not combine different pois together in one cohesive move.


## Example computations

I put several example "IR computations" in my notebook, but that is mainly for describing various examples of poi moves within the IR. 

This isn't directly syntax, but the idea is to describe single-poi moves, combine them to create two-poi moves, and create a choreography (which may contain one-poi and two-poi moves). However, I am considering a json input, since it has close ties with JavaScript and Scala has libraries that can handle jsons. 

```
cwStatic {
	extend: 0,
	armSpin: 0,
	handleSpin: 1,
	rotations: 1,
	trace: CIRCLE
}

ccwStatic {
	extend: 0,
	armSpin: 0,
	handleSpin: -1,
	rotations: 1,
	trace: CIRCLE
}

butterfly {
	poi1: cwStatic,
	phase1: 0,
	poi2: ccwStatic,
	phase2: 0
}

buzzsaw {
	poi1: cwStatic,
	phase1: 0,
	poi2: cwStatic,
	phase2: 180
}

choreography {
	buzzsaw,
	butterfly,
	butterfly,
	butterfly   // or butterfly * 3?
}
```

## Language implementation

At this stage, my DSL could be internal or external. Because I see my DSL as a way to help implement simulators (which use programming languages), so it may not be necessary to remove the language flavor completely. But for now, I will let it be external so that I can be more flexible with my syntax, which isn't fully developed at this current time. Honestly, either way could work. 


I chose Scala as my host language mainly because I am familiar with it and it allows me to organize my DSL easily. Although the target language is JavaScript (which create the poi simulators), I would spend significantly more time dealing with JavaScript and not the language design itself. 


The notebook has more details of my thoughts, but my architecture is essentially an internal representation for poi moves. Each `Move` for a single poi has properties about the circular motions or the positions of the arm and handle. Moreover, there are moves that only make sense when two poi are moving at once, so I will have `TwoPoiMove`s to represent that. Lastly, the choreography is a `List[Move]` that creates a time sequence of the given poi moves.


