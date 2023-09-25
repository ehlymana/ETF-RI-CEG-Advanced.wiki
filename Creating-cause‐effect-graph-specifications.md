# Cause-Effect Graph (CEG) Specification Module

When the software tool is executed, the CEG specification module is shown on the screen. This module allows the user to create a new cause-effect graph by adding all desired elements to the cause-effect graph specification.

## Cause-effect graph elements

### Graph nodes

Cause-effect graph nodes represent events that describe system requirements. There are three types of nodes - causes (colored in pink), effects (colored in green), and intermediates (colored in blue). Causes are used to describe input parameters of the systems, effects are used to describe outputs of the system, whereas intermediates are used to capture results of relations which are needed as inputs for other relations. All values of nodes must be binary (0 - not activated/false, 1 - activated/true), therefore system requirements must be elicited in a way that allows for such interpretation of graph node values.

Consider the following example:

> If there is no movement in the house and the sound level is below 50%, the alarm system will send an "OK" email.

In this example, *Movement in the house* and *Sound level below 50%* are input parameters (system causes). *Send "OK" email* is the system output (system effects). The identified nodes will be used in the next descriptions for describing the entire CEG specification process.

### Logical relations

...

### Dependency constraints

...

## Drawing a new CEG specification on the UI panel

## Import-export feature

# Feasibility Analysis Module
