## Section 0: Preliminary Reading
1. ["A Logic of Arbitrary and Indefinite Objects"](https://www.aaai.org/Papers/KR/2004/KR04-059.pdf) by Stuart Shapiro
    * This will outline the logic of SNePS. While we have transformed the grammar to be more like Python, the general concepts are necessary to understand.

2. ["An Introduction to SNePS 3"](https://cse.buffalo.edu/~shapiro/Papers/sneps3intro.pdf) by Stuart Shapiro 
    * This will explain the different semantic and syntactic types as well as the different inference methods (not written yet).

3. ["Visually Interacting with a Knowledge Base Using Frames, Logic, and Propositional Graphs"](https://cse.buffalo.edu/~shapiro/Papers/schsha2011b.pdf) by Daniel R. Schlegel and Stuart C. Shapiro
    * This paper gives the best working definitions for the various terms used in SNePS3. 

4. ["SNePS 3 USER’S MANUAL"](https://cse.buffalo.edu/sneps/Projects/sneps3manual.pdf) by Stuart Shapiro
    * Only use this for understanding the user commands. The pseudo-yacc file is defunct in Python_SNePS

## Section 1: Nodes

A node is a five-tuple, consisting of:
1. Name
2. Syntactic type
3. Down cableset
4. Up cableset
5. Docstring

## Section 2: Relations and Caseframes

A relation is a six-tuple, consisting of:
1. Name
2. Semantic Type
3. Adjust (expand, reduce, or none)
4. Limit
5. Path
6. Docstring

An arc connects two nodes.

___

The organization of classes here is, roughly:

Caseframe:
1. Name
2. Semantic Type
3. Docstring
4. List of paths (references)

Cable (Member of Cableset):
1. Syntactic type to which cable connects
2. Adjust (expand, reduce, or none)
3. Limit

Wire (Instance of Cable):
1. Node to which wire connects

## Section 2: Relations and Caseframes

A relation is a six-tuple, consisting of:
1. Name
2. Semantic Type
3. Adjust (expand, reduce, or none)
4. Limit
5. Path
6. Docstring

Relations can be thought of as instances of caseframes. The term "relation" is thus synonymous with "wire," relation/wire is a "frame" or "cable" with an individual path, and "caseframe" is synonymous with "cableset."

## Section 3: Syntactic Types

![Syntactic Types](https://raw.githubusercontent.com/acampbel-hamilton/Python_SNePS/master/assets/syntactic.svg)

## Section 4: Semantic Types

![Semantic Types](https://raw.githubusercontent.com/acampbel-hamilton/Python_SNePS/master/assets/semantic.svg)

## Section 5: Paths

## Section 6: Slots