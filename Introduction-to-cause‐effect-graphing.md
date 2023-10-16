Cause-effect graphs (CEGs) are a popular way of describing system requirements using a set of nodes, logical relations and dependency constraints. The purpose of cause-effect graphing is to enable the usage of a variety of algorithms for converting the cause-effect graph specifications created by the user into test case tables which contain test suites. These test suites describe the full sets of system inputs and outputs for black-box testing the system, without the knowledge of its internal implementation. All cause-effect graph elements will be described in detail in the following sections.

# Cause-effect graph nodes

Cause-effect graph nodes represent events that describe system requirements. There are three types of nodes - causes (colored in pink), effects (colored in green), and intermediates (colored in blue). Causes are used to describe input parameters of the systems, effects are used to describe outputs of the system, whereas intermediates are used to capture results of relations which are needed as inputs for other relations. All values of nodes must be binary (0 - not activated/false, 1 - activated/true), therefore system requirements must be elicited in a way that allows for such interpretation of graph node values.

Consider the following example:

> If there is no movement in the house and the sound level is below 50%, the alarm system will send an "OK" email.

In this example, the following system nodes can be immediately identified:

- C1: *Movement in the house* (cause)
- C2: *Sound level below 50%* (cause)
- E1: *Send "OK" email* (effect)

The identified nodes are shown on the image below and they will be used in the next subsections for describing the entire CEG specification process. For now, system intermediates will not be introduced, as they are usually identified during the creation of logical relations and dependency constraints.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/CEG_nodes.png?raw=true)

# Logical relations

Logical relations are cause-effect graph elements which are used to describe how the activation of system inputs affects the activation of system outputs. For this purpose, six different relations can be used. All information about logical relations, including their truth tables, are shown in the table below. Two relations (DIR and NOT) are unary, meaning they contain only a single cause node. Other four relations (AND, OR, NAND, and NOR) are *n*-ary, meaning they contain *n* cause nodes (n ≥ 2). All logical relations contain only a single effect node.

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

It is important to note that the previously chosen description of C1 is "movement in the house". The system requirements require no movement to be activated, which means that before using the n-ary operation to capture the relationship between C1, C2 and E1, the negation unary operation NOT is required to invert the value of the movement sensor: **~C1 → I1**. This way, the intermediate node I1 is introduced into the graph, and it will be used for further relations where negated values of C1 are required.

The relationship between C1, C2 and E1 in this case can be captured by using the conjunction logical relation: **I1 ˄ C2 → E1**. If we look at the truth table shown below for the AND logical relation, we can see that the effect E will be activated only when all cause nodes are activated, which is exactly what the system requirements describe - the "OK" email will be sent only if both the movement sensor is not activated, and the sound level is below 50%.

<table>
<thead>
  <tr>
    <th></th>
    <th>Case 1</th>
    <th>Case 2</th>
    <th>Case 3</th>
    <th>Case 4</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>I1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>C2</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>E1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
  </tr>
</tbody>
</table>

The final cause-effect graph specification for the defined system requirements is shown in the image below and can be accessed by using [Example 1](https://github.com/ehlymana/ETF-RI-CEG-Advanced/tree/main/examples/example1.txt).

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/CEG_logical_relations.png?raw=true)

# Dependency constraints

Dependency constraints are cause-effect graph elements which are used to describe which combinations of node values are forbidden in the system. These combinations of values can never be found at the input/output of the system, so they need to be considered as infeasible and not included into the test suite. For this purpose, five different constraints can be used. All information about dependency constraints, including their truth tables, are shown in the table below. Four constraints (EXC, INC, EXC Δ INC, and REQ) are applied to causes, whereas the fifth constraints (MSK) is applied to effects. Three constraints (EXC, INC, and EXC Δ INC) are *n*-ary, meaning they are applied on *n* nodes (n ≥ 2). Other two constraints (REQ and MSK) are binary, meaning they are applied on exactly two nodes.

<table>
<thead>
  <tr>
    <th rowspan="2">Name</th>
    <th rowspan="2">Symbol</th>
    <th rowspan="2">Type</th>
    <th rowspan="2">Node type</th>
    <th colspan="3">Truth table</th>
  </tr>
  <tr>
    <th>C1</th>
    <th>C2</th>
    <th>Feasibility</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4">Exclusion</td>
    <td rowspan="4">EXC (E)</td>
    <td rowspan="4">n-ary</td>
    <td rowspan="4">causes</td>
    <td>0</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>No</td>
  </tr>
  <tr>
    <td rowspan="4">Inclusion</td>
    <td rowspan="4">INC (I)</td>
    <td rowspan="4">n-ary</td>
    <td rowspan="4">causes</td>
    <td>0</td>
    <td>0</td>
    <td>No</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td rowspan="4">Mutual exclusion<br>and inclusion</td>
    <td rowspan="4">EXC INC (O)</td>
    <td rowspan="4">n-ary</td>
    <td rowspan="4">causes</td>
    <td>0</td>
    <td>0</td>
    <td>No</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>No</td>
  </tr>
  <tr>
    <td rowspan="4">Required</td>
    <td rowspan="4">REQ (R)</td>
    <td rowspan="4">binary</td>
    <td rowspan="4">causes</td>
    <td>0</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>No</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td rowspan="4">Masking</td>
    <td rowspan="4">MSK (M)</td>
    <td rowspan="4">binary</td>
    <td rowspan="4">effects</td>
    <td>0</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>0</td>
    <td>1</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>No</td>
  </tr>
</tbody>
</table>

No dependency constraints can be identified in the previous example, because activation of the movement sensor and the sound level are not mutually connected. However, consider the case where the following cause nodes are identified:

- C1: *Sound level below 25%*
- C2: *Sound level below 50%*
- C3: *Sound level equal to or above 50%*

In this case, it is impossible for the sound level to simultaneously be below 25% and equal to or above 50% (C1 and C3 cannot be true at the same time). It is also impossible for the sound level to simultaneously be below 50% and equal to or above 50% (C2 and C3 cannot be true at the same time). However, it is possible for the sound level to simultaneously be both below 25% and below 50% (e.g. the sound level is 0% - it is both below 25% and below 50%). At least one of these three statements has to be true, because sound level is always between 0% and 100%. This brings a complicated system of identifying dependency constraints for the given set of system requirements:

- EXC(C1, C3)
- EXC(C2, C3)
- INC(C1, C2, C3)

The resulting feasibility of test cases is shown in the table below.

<table>
<thead>
  <tr>
    <th></th>
    <th>Case 1</th>
    <th>Case 2</th>
    <th>Case 3</th>
    <th>Case 4</th>
    <th>Case 5</th>
    <th>Case 6</th>
    <th>Case 7</th>
    <th>Case 8</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C2</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C3</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Result</td>
    <td>Infeasible</td>
    <td>Feasible</td>
    <td>Feasible</td>
    <td>Infeasible</td>
    <td>Feasible</td>
    <td>Infeasible</td>
    <td>Feasible</td>
    <td>Infeasible</td>
  </tr>
  <tr>
    <td>Sound level</td>
    <td>/</td>
    <td>&gt;= 50%</td>
    <td>25% &lt;= x &lt; 50%</td>
    <td>/</td>
    <td>&lt; 25%</td>
    <td>/</td>
    <td>&lt; 50%</td>
    <td>/</td>
  </tr>
</tbody>
</table>

The cause-effect graph specification containing the previously defined dependency constraints is shown in the image below and can be accessed by using [Example 2](https://github.com/ehlymana/ETF-RI-CEG-Advanced/tree/main/examples/example2.txt).

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/CEG_dependency_constraints.png?raw=true)