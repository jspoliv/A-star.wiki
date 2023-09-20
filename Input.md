# [A-star] Input file formatting

The input is made through a .txt file divided in two parts:  
A number(N), followed by a NxN map(matrix), each position in the map being a node with it's own traversal cost (represented as a char).  

The values implemented are as follows: 'V':1, 'W:2', 'X':1, 'O':10000, '#':10000.  
'O' is the starting position, 'X' the target for pathfinding, '#' a pseudo-wall (a value far higher than the others available to act as an almost definitive obstacle).

Input file example:
```
5
#####
#VWX#
#VWW#
#WWW#
#OWW#
#####
```
