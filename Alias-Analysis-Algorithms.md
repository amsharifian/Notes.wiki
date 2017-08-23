# Alias Analysis Algorithms

## Andersen’s Points-To Analysis:

Andersen’s points-to analysis was proposed by Lars Ole Andersen in 1994 [1]. It is inter- procedural, flow-insensitive and context-insensitive. The fundamental idea is to transform pro- grams into sets of subset constraints, and solve these constraints for the points-to results. The transformation from program to constraint is defined in the following table.<sup>[1](#myfootnote1)</sup>


<a name="myfootnote1">1</a>: Footnote content goes here
