# Basic terms in Alias Analysis:

## Field-Sensitivity:
Field-sensitivity is the strategy that governs the way alias analysis models fields in built-in or user defined data structures.  There are three approaches:

- field-sensitive
- field-insensitive
- field-based

**Example:**
     struct { int a, b; } x, y;

- Field-sensitive approach models each field of each struct variable:
```
x.a, x.b, y.a, y.b
```
- Field-insensitive approach models each struct variable, but does not model their fields:
```
x.* , y.*
```
- Field-based approach models each field without modelling the struct variables:
```
\*.a, \*.b
```

## Intra-Procedural v.s. Inter-Procedural:
An intra-procedural alias analysis analyses the bodies of each functions. It does not consider how each function interact with other functions. Specifically, intra-procedural alias analysis does not handle pointer parameter passing or functions that return pointers. On the contrary, inter- procedural alias analysis deals with the pointer behaviours due to function calls.

## Context-Sensitivity:
Context-sensitivity governs how function calls are analysed. This property yields two types of alias analyses context-sensitive and context-insensitive alias analyses.

- Context-sensitivity: Context-sensitive analysis considers the calling context (caller) when analyzing the target of a function call (callee).
A context-sensitive alias analyzer needs to have a way to create an abstract description for function-f so that every time it is called, the analyzer can apply the calling context to the abstract description.

## Flow-Sensitivity
Flow-sensitivity is the principle that governs whether or not an analysis takes the order of code into account. There are flow-sensitive and flow-insensitive analyses. A flow-sensitive analysis computes alias information at every point of the program.
