# Welcome to the DSE Merge wiki!

DSE Merge is a design-space exploration based merge algorithm that use operations and constraints to find applicable solutions that can be used as the result of the merge. The operations and constraints can easily extended by other domain-specific ones.

## Design space exploration
Rule-based design space exploration (DSE) aims at finding optimal solutions from the several design candidates which satisfy several structural and numeric constraints, and they are reachable from an initial model by applying a sequence of exploration rules. The input of a rule-based DSE includes (1)
the initial model used as the start of the exploration, (2) goals and constraints which need to be satisfied by solutions (3) the set of exploration rules and (4) further guidance for the exploration process.

## Overview of the approach
The architecture of our approach, which exploits design space exploration for model merge, is depicted below.

![Overview of the architecture](https://raw.githubusercontent.com/wiki/FTSRG/mondo-collab-mergespaceexploration/figures/input-output_arch.png)

In order to define three-way model merge as a DSE problem 

1. the initial model comprises of the original model and the difference models between local and original models ∆L as well as the remote and original models ∆R;

2. the main goal is that there are no executable changes left in ∆L and ∆R along a specific exploration path, which can be further refined by domain-specific constraints;

3. the operations are defined in accordance with create, delete, set, add, remove objects or values (and potentially domain-specific operators);

The output of the merge process derived by DSE is a set of solutions where each solution consists of (i) the merged model Original' derived by applying a (non-extensible and non-conflicting) subset of (local and remote) changes on the original model; (ii) the set of non-executed changes ∆L',∆R'; and (iii) the collection of the deleted objects stored in Cemetery. Each solution is derived along an exploration trajectory from the initial state to solution state.