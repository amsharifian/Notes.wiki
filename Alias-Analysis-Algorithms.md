# Alias Analysis Algorithms

## Andersen’s Points-To Analysis:

Andersen’s points-to analysis was proposed by Lars Ole Andersen in 1994 [[1](#reference1)]. It is inter- procedural, flow-insensitive and context-insensitive. The fundamental idea is to transform pro- grams into sets of subset constraints, and solve these constraints for the points-to results. The transformation from program to constraint is defined in the following table.


| Constraint type | Assignment    | Constraint  |
| :-------------: |:-------------:| -----:|
| Base            | a = &b        | \alpha |
| Simple          | a = b         |   $12 |
| Complex         | a = *b        |    $1 |
| Complex         | *a = b        |    $1 |


---
### References:
<a name="reference1">[1]:</a> L. Andersen. Program Analysis and Specialization for the C Programming Language. Master’s thesis, DIKU, University of Copenhagen, Copenhagen, Denmark, 1994.
