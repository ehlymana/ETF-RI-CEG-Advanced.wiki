# Test Derivation Module

The test derivation module is the most complex part of the software tool. It contains the implementation of [our proposed algorithm](https://ieeexplore.ieee.org/document/9964211) based on the forward-propagation of cause values through the logical relations in order to obtain the resulting effect node values. Dependency constraints are used before and after the propagation, in order to reduce the processing time of the algorithm and eliminate infeasible combinations of cause and effect values.

## Forward-propagation algorithm

In order to demonstrate the usage of the forward-propagation approach, its usage will be described with a simple example defined in the image below. 

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/test_derivation_ceg.png?raw=true)

This CEG specification contains the following logical relations and dependency constraints:

* AND(C1, C2) -> I1
* OR(C3, C4) -> I2
* DIR(I1) -> E1
* OR(I1, I2) -> E3
* DIR (I2) -> E2
* REQ(C4, C3)
* MSK(E1, E3)

The example CEG contains four cause nodes, resulting in a total of 2^4 = 16 test cases. All combinations of cause values are shown in the table below.

<table>
<thead>
  <tr>
    <th></th>
    <th>T1</th>
    <th>T2</th>
    <th>T3</th>
    <th>T4</th>
    <th>T5</th>
    <th>T6</th>
    <th>T7</th>
    <th>T8</th>
    <th>T9</th>
    <th>T10</th>
    <th>T11</th>
    <th>T12</th>
    <th>T13</th>
    <th>T14</th>
    <th>T15</th>
    <th>T16</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C2</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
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
    <td>C3</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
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
    <td>C4</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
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
    <td>E1</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>E2</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>E3</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
</tbody>
</table>

In the first step of the algorithm, all dependency constraints defined on cause values are used to eliminate infeasible combinations. In this example, only a single such constraint is defined: REQ(C4, C3). This constraint marks all combinations where C4 = 1 and C3 = 0 as infeasible. These combinations are then removed from the table, resulting in a total of 12 remaining test cases shown in the table below.

<table>
<thead>
  <tr>
    <th></th>
    <th>T1</th>
    <th>T2</th>
    <th>T3</th>
    <th>T4</th>
    <th>T5</th>
    <th>T6</th>
    <th>T7</th>
    <th>T8</th>
    <th>T9</th>
    <th>T10</th>
    <th>T11</th>
    <th>T12</th>
    <th>T13</th>
    <th>T14</th>
    <th>T15</th>
    <th>T16</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C2</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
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
    <td>C3</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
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
    <td>C4</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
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
    <td>E1</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>E2</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>E3</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
</tbody>
</table>

The next step of the algorithm comprises of calculating results of the defined logical relations. Due to the fact that intermediate nodes can be used both as cause and effect values of different logical relations, logical relation results are calculated in the following order: {C -> I, E} , {C,I -> I},{I -> I}, {I -> E}. This ensures that values of all intermediate nodes which will be used as causes of logical relations are definite before further calculations are made.

In the example above, results of logical relations are calculated in the following manner:

* AND(C1, C2) -> I1 (I1 = 1 only in combinations where C1 = C2 = 1, otherwise I1 = 0)
* OR(C3, C4) -> I2 (I2 = 0 only in combinations where C3 = C4 = 0, otherwise I2 = 1)
* DIR(I1) -> E1 (E1 = 1 in combinations where I1 = 1)
* OR(I1, I2) -> E3 (E3 = 0 only in combinations where I1 = I2 = 0, otherwise E3 = 1)
* DIR (I2) -> E2 (E2 = 1 in combinations where I2 = 1)

Applying the logical relations results in test suite values shown in the table below.

<table>
<thead>
  <tr>
    <th></th>
    <th>T1</th>
    <th>T3</th>
    <th>T4</th>
    <th>T5</th>
    <th>T7</th>
    <th>T8</th>
    <th>T9</th>
    <th>T11</th>
    <th>T12</th>
    <th>T13</th>
    <th>T15</th>
    <th>T16</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C2</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C3</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C4</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>E1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>E2</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>E3</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
</tbody>
</table>

The final step of the algorithm consists of applying all dependency constraints defined on effect nodes. In this example, only a single such constraint is defined: MSK(E1, E3). This constraint marks all combinations where E1 = 1 and E3 = 1 as infeasible. These combinations are then removed from the table, resulting in a total of 9 remaining test cases shown in the table below.

<table>
<thead>
  <tr>
    <th></th>
    <th>T1</th>
    <th>T3</th>
    <th>T4</th>
    <th>T5</th>
    <th>T7</th>
    <th>T8</th>
    <th>T9</th>
    <th>T11</th>
    <th>T12</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>C1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C2</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>C3</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>C4</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr>
    <td>E1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
  </tr>
  <tr>
    <td>E2</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td>E3</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
</tbody>
</table>

This is the final test suite containing all feasible test cases derived by using the defined CEG specification.

The user can use ETF-RI-CEG-Advanced to obtain the previously defined test suite. After drawing (or importing) the desired CEG specification, by using the cause-effect graph specification module, the user needs to click on the **Create table** button on the left bottom side of the main UI. This will result in the opening of a new form containing the desired test suite. An example of this feature is shown below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/forward_propagation.gif)

The new UI shows the following information:

* **Total number of variables (N)**, describing the sum of cause, intermediate and effect nodes.
* **Total number of combinations**, describing the full size of the test case table before eliminating combinations (the initial number of combinations is always equal to 2^{number of cause nodes}).
* **Number of feasible test cases**, describing the total number of test cases after applying all dependency constraints.
* **Minimum number of test cases**, describing the number of test cases obtained by performing test case minimization, which will be explained in detail in next subsections.
* **Test cases without active effects**, describing the number of test cases from the test suite which do not contain a single effect node with the value of 1 (e.g. E1 = E2 = E3 = 0).
* **Time spent on table generation**, describing the time (in milliseconds) required to obtain the feasible test suite by using the forward-propagation approach.

Optionally, the **Export test cases** feature can be used by checking the check-box below the button for creating the test case table, which will allow the user to choose the desired folder for saving the test case suite in the *testCases.txt* file. An example TXT file containing the previously described test suite is shown below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/test_cases.png?raw=true)

## Basic minimization

...

## Optimized minimization