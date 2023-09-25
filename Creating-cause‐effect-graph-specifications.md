# Cause-Effect Graph (CEG) Specification Module

When the software tool is executed, the CEG specification module is shown on the screen. This module allows the user to create a new cause-effect graph by adding all desired elements to the cause-effect graph specification.

## Cause-effect graph elements

### Graph nodes

Cause-effect graph nodes represent events that describe system requirements. There are three types of nodes - causes (colored in pink), effects (colored in green), and intermediates (colored in blue). Causes are used to describe input parameters of the systems, effects are used to describe outputs of the system, whereas intermediates are used to capture results of relations which are needed as inputs for other relations. All values of nodes must be binary (0 - not activated/false, 1 - activated/true), therefore system requirements must be elicited in a way that allows for such interpretation of graph node values.

Consider the following example:

> If there is no movement in the house and the sound level is below 50%, the alarm system will send an "OK" email.

In this example, the following system nodes can be identified:

- C1: *Movement in the house* (cause)
- C2: *Sound level below 50%* (cause)
- E1: *Send "OK" email* (effect)

The identified nodes will be used in the next descriptions for describing the entire CEG specification process. For now, system intermediates will not be introduced, as they are usually identified during the creation of logical relations and dependency constraints.

### Logical relations

Logical relations are cause-effect graph elements which are used to describe how the activation of system inputs affects the activation of system outputs. For this purpose, six different relations can be used:


- DIR (direct): unary,
- NOT (negation): unary,
- AND (conjunction): n-ary,
- OR (disjunction): n-ary,
- NAND (negated conjunction): n-ary,
- NOR (negated disjunction): n-ary

### Dependency constraints

...

## Drawing a new CEG specification on the UI panel

## Import-export feature

# Feasibility Analysis Module
