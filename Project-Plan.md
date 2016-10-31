# Project plan

## Language evaluation

My audience should at least have some knowledge about poi and circular motions. Nevertheless, this project will be successful if both poi experts and learners can use PoiNotation to create a choreography of moves. Specifically, through an easy-to-use syntax, the users' input is parsed into an internal representation with enough detail so that it can be utilized in existing/new poi simulators.

In addition to user feedback on the syntax, I will examine various poi simulators to see which properties of circular motions are necessary to create different moves. A high quality language design will contain the necessary information to describe different moves.

As for the implementation, I will try to avoid working with simulators for as long as possible so that I can focus on the language (and not systems) aspects. Much of the language implementation will involve parsing syntax and storing the input into an internal representation. I haven't chosen a host language yet, but Scala's case classes look useful for my language. JavaScript is another potential host language, but I need to research what useful data structures it (easily) provides.

## Implementation plan

Most of the language work is towards the beginning, whereas incorporating simulators is very much a systems aspect. Even while working on the systems part, I might find something to improve on the language side, so I'm not completely abandoning the language work at the end of the semester.

| Week        | Deliverable    |
| ------------- |-------------| 
| 10/31	| create list of potential host languages, <br> choose (tentative) essential properties of poi moves, <br> find poi simulators for inspiration | 
| 11/07	| design IR and syntax (try with all potential host languages) |
| 11/14	| choose host language, <br> build parser (if it wasn't clear, I choose external DSL) |
| 11/21	| get user feedback on language syntax and revise accordingly, <br> if time permits, incorporate DSL with poi simulators |
| 11/28	| incorporate DSL with more poi simulators |
| 12/05	| extra time in case of backlog? <br> if the simulator fails, fake something for the demo :D |


## Contingency plan

My language needs to have sufficient information so specific moves can be clearly defined; however, requiring too much detail might be tedious on the user. Finding the perfect balance will be challenging, and choosing the right terminology may be even more difficult because not everyone in the poi community uses the same terms. Thus, I can see myself getting stuck with the language design right at the beginning.

Making my IR work with the simulators is also a challenge. I have to clone and edit the simulator code, figure out how to inject my DSL's information into the scripts, and ensure that there is enough information for the simulators to run properly. Whether it's lack of time or difficulty of the systems, I may not be able to incorporate my DSL with the simulators by the end of the semester. If so, I will want to fake something for the final presentation.