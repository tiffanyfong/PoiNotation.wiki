# Preliminary Evaluation

<b>Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?</b>

My critique group tested my DSL design. I drew a picture of what one move would look like (and did arm motions); then, they tried to describe that move using my DSL. I specifically wanted to try this on users who aren't poi experts but have a basic knowledge of spatial motions. After I told them about how my syntax works, they seemed to understand how to create programs with my DSL. 

Although I haven't tested with poi experts, I think they would understand how to create individual moves since they would be familiar with the terms used in my DSL. 

The only evaluation I lack is someone who doesn't know computer programming. Variable declarations might not be as readily understandable. Furthermore, my DSL is based on JSON and regular expression syntax, which is often used in computer science.


<br><b>What works well? What are you particularly pleased with?</b>

The biggest strength is being able to create choreographies of various poi moves. Not only can users describe a specific move, but they can also chain moves together in a sequence. This is a feature that many poi simulators lack.


<br><b>What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?</b>

As mentioned earlier, I see many elements of computer science embedded in my DSL, which would make it less accessible to non-programmers. An ideal approach is to build a user interface so that users don't need command-line or Scala knowledge to use my DSL. However, this would require more complex implementation.

I could also try using JSON libraries instead of parsing raw JSON strings and hard-coding the keys of a JSON. For handling a small selection of poi properties, parsing JSON strings from scratch is adequate, but if I wanted to grow my language, incorporating JSON libraries would be beneficial.



<br><b>Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?</b>

I wrote parser tests in Scala early on, which was very useful since I never did test-driven development before (even though it is strongly encouraged). These tests made it easier to detect bugs when I change the parser code but expect the same results.

User testing was also helpful in providing suggestions to my syntax. For example, one test user suggested having operator precedence (`*` for repeating moves has tighter binding than `~` for concatenating moves). This helped to create a "natural ordering" in my syntax's operators.


<br><b>Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?</b>

The biggest struggle so far is incorporating variable declarations in my syntax. Ideally, I want users to define moves with meaningful names and then use those names to create choreographies (so users don't have to duplicate long JSONs). Although I have a general idea of how to implement this, it is quite complicated using parsers (as a result of implementing an external DSL). This would have been a lot easier with internal DSLs because many programming languages already have this functionality. I am not sure if I will be able to implement variable declarations by the end of the semester, but the current DSL is still functional.


<br><b>What's left to accomplish before the end of the project?</b>

The syntax is mostly finalized (unless I implement variable declarations, which is significant work). 

My next crucial task is using my DSL in existing poi simulators. I cannot directly access the simulators because my DSL uses Scala and the simulators use JavaScript (which I'm not familiar with). However, I can try to convert my internal representation into syntax/input for these simulators.


