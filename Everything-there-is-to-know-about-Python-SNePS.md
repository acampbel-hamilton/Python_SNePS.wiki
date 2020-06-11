## Section 0: Preliminary Reading
1. ["A Logic of Arbitrary and Indefinite Objects"](https://www.aaai.org/Papers/KR/2004/KR04-059.pdf) by Stuart Shapiro
    * This will outline the logic of SNePS. While we have transformed the grammar to be more like Python, the general concepts are necessary to understand.

2. ["An Introduction to SNePS 3"](https://cse.buffalo.edu/~shapiro/Papers/sneps3intro.pdf) by Stuart Shapiro 
    * This will explain the different semantic and syntactic types as well as the different inference methods (not written yet).

3. ["Visually Interacting with a Knowledge Base Using Frames, Logic, and Propositional Graphs"](https://cse.buffalo.edu/~shapiro/Papers/schsha2011b.pdf) by Daniel R. Schlegel and Stuart C. Shapiro
    * This paper gives the best working definitions for the various terms used in SNePS3. 

4. ["SNePS 3 USER’S MANUAL"](https://cse.buffalo.edu/sneps/Projects/sneps3manual.pdf) by Stuart Shapiro
    * Only use this for understanding the user commands. The pseudo-yacc file is defunct in Python_SNePS.

5. ["Types in SNePS 3"](https://cse.buffalo.edu/~shapiro/Talks/TypesInSneps3.pdf) by Stuart Shapiro
    * Clearly explains the relationship between caseframes and slots (called relations in the paper)

## Section 1: Nodes

A node is a tuple, corresponding to a syntactic type, consisting of:
1. Name
2. Semantic type
3. Down cableset (array of frames)
4. Docstring

and sometime:

5. Up cablesets

Nodes serve as fillers in frames.

Nodes are typecast to syntactic types. That is all syntactic types are.

![Syntactic Types](https://raw.githubusercontent.com/acampbel-hamilton/Python_SNePS/master/assets/syntactic.svg)

## Section 2: Caseframes

Caseframe:
1. Name
2. Semantic Type
3. Docstring
4. Ordered list of slots

Frame:
1. Caseframe to which this corresponds
2. Ordered list of fillers
    * Some slots may have multiple fillers

## Section 3: Slots

Slots are relations.

Slot:
1. Name
2. Docstring
3. Semantic Type for fillers
4. Positive adjustment rule (reduce to min, unlimited reduce, none)
5. Negative adjustment rules (expand to max, unlimited expand, none)
6. Minimum number of fillers
7. Maximum number of fillers
8. Path

## Section 5: Semantic Types

![Semantic Types](https://raw.githubusercontent.com/acampbel-hamilton/Python_SNePS/master/assets/semantic.svg)