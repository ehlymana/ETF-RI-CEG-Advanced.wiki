# Cause-Effect Graph (CEG) Specification Module

When the software tool is executed, the CEG specification module is shown on the screen (image shown below). This module allows the user to create a new cause-effect graph by adding all desired elements to the cause-effect graph specification.

// image CEG_specification_module.png

## Cause-effect graph elements

### Graph nodes

Cause-effect graph nodes represent events that describe system requirements. There are three types of nodes - causes (colored in pink), effects (colored in green), and intermediates (colored in blue). Causes are used to describe input parameters of the systems, effects are used to describe outputs of the system, whereas intermediates are used to capture results of relations which are needed as inputs for other relations. All values of nodes must be binary (0 - not activated/false, 1 - activated/true), therefore system requirements must be elicited in a way that allows for such interpretation of graph node values.

Consider the following example:

> If there is no movement in the house and the sound level is below 50%, the alarm system will send an "OK" email.

In this example, the following system nodes can be immediately identified:

- C1: *Movement in the house* (cause)
- C2: *Sound level below 50%* (cause)
- E1: *Send "OK" email* (effect)

The identified nodes will be used in the following descriptions for describing the entire CEG specification process. For now, system intermediates will not be introduced, as they are usually identified during the creation of logical relations and dependency constraints.

### Logical relations

Logical relations are cause-effect graph elements which are used to describe how the activation of system inputs affects the activation of system outputs. For this purpose, six different relations can be used. Two relations (DIR and NOT) are unary, meaning they contain only a single cause node. Other four relations (AND, OR, NAND, and NOR) are n-ary, meaning they contain *n* cause nodes (n ≥ 2). All logical relations contain only a single effect node.

<table>
<thead>
  <tr>
    <th rowspan="2">Name</th>
    <th rowspan="2">Symbol</th>
    <th rowspan="2">Type</th>
    <th colspan="3">Truth table</th>
  </tr>
  <tr>
    <th>C1</th>
    <th>C2</th>
    <th>E</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">Direct</td>
    <td rowspan="2">DIR (-)</td>
    <td rowspan="2">unary</td>
    <td>0</td>
    <td rowspan="2"></td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">Negation</td>
    <td rowspan="2">NOT (~)</td>
    <td rowspan="2">unary</td>
    <td>0</td>
    <td rowspan="2"></td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="4">Conjunction</td>
    <td rowspan="4">AND (˄)</td>
    <td rowspan="4">n-ary</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="4">Disjunction</td>
    <td rowspan="4">OR (˅)</td>
    <td rowspan="4">n-ary</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="4">Negated conjunction<br>(Sheffer stroke)</td>
    <td rowspan="4">NAND (⊼)</td>
    <td rowspan="4">n-ary</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="4">Negated disjunction<br>(Pierce arrow)</td>
    <td rowspan="4">NOR (⊽)</td>
    <td rowspan="4">n-ary</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0</td>
  </tr>
</tbody>
</table>

Let's go back to the previous example:

> If there is no movement in the house and the sound level is below 50%, the alarm system will send an "OK" email.

It is important to note that the previously chosen description of C1 is "movement in the house". The system requirements require no movement to be activated, which means that before using the n-ary operation to capture the relationship between C1, C2 and E1, the negation unary operation NOT is required to invert the value of the movement sensor: ~C1 → I1. This way, the intermediate node I1 is introduced into the graph, and it will be used for further relations where negated values of C1 are required.

The relationship between C1, C2 and E1 in this case can be captured by using the conjunction logical relation: I1 ˄ C2 → E1. If we look at the truth table for the AND logical relation, we can see that the effect E will be activated only when all cause nodes are activated, which is exactly what the system requirements describe - the "OK" email will be sent only if both the movement sensor is not activated, and the sound level is below 50%.

### Dependency constraints



## Drawing a new CEG specification on the UI panel

## Import-export feature

# Feasibility Analysis Module
