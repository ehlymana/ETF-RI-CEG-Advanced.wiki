# Cause-Effect Graph (CEG) Specification Module

When the software tool is executed, the CEG specification module is shown on the screen (image shown below). This module allows the user to create a new cause-effect graph by adding all desired elements to the cause-effect graph specification.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/CEG_specification_module.png?raw=true)

The central part of the screen is taken up by the UI panel, whereas the buttons on the left side of the screen (Nodes, Logical relations and Constraints) group boxes are used for performing the desired operations. The lower left part of the screen contains the buttons for black-box testing and feasibility predictions, which will be explained in the corresponding sections.

## Drawing a new CEG specification on the UI panel

ETF-RI-CEG-Advanced is based on ETF-RI-CEG, which can be found at the following link: [ETF-RI-CEG-Graphical](https://github.com/ehlymana/ETF-RI-CEG-Graphical). You can also find the descriptions of the steps necessary for creating cause-effect-graph specification in this repository, however demonstrations of the usage of this feature, which is very important for other functionalities of the tool, will also be described in the following paragraphs.

To draw a new node on the UI panel, you need to drag-and-drop the desired node type onto the panel, as shown below. The nodes can be moved on the panel freely. You can also delete any number of nodes you want at any moment. It is important to note, however, that deleting a node also deletes all logical relations and dependency constraints which contain the given node.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/nodes.gif?raw=true)

To add a new logical relation, you need to click on the desired logical relation type and then start selecting the nodes which are part of the relation. Every logical relation has only one effect node, and it should always be selected the last. Causes and intermediates can act as relation causes. Intermediates and effects can act as relation effects.

An example of adding multiple logical relations (unary and n-ary) are shown below. This example also includes demonstration of deleting a logical relation, which can be done at any moment.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/relations.gif?raw=true)

If the user makes a mistake and selects the wrong type of nodes, they can drop the operation at any time, and if they break the rules and add an incorrect relation, a message will appear warning the user of their mistake.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/relations_mistake.gif?raw=true)

Adding a new dependency constraint is done in the same way as adding logical relations. The only difference is the order of the nodes to which dependency constraints can be applied, as some constraints include only cause nodes, whereas other constraints include only effect nodes. Constraints cannot be applied on intermediates, because a single intermediate node can act as both cause and effect in different logical relations, which would defeat the purpose of using the given constraint (which cannot be applied on both types of nodes). An example of adding multiple constraints for cause and effect nodes are shown below, including the feature of deleting constraints and changing their visibility on the panel.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/constraints.gif?raw=true)

## Import-export feature

After a cause-graph specification is successfully created, it can be exported to a TXT file. The import/export feature can be accessed at the lowest right part of the screen. The user needs to specify the folder, and the CEG specification is exported in the file *exportedData.txt*, as shown below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/export.gif?raw=true)

An example TXT file containing the previously exported CEG specification is shown below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/ceg_txt.png?raw=true)

Any exported CEG specification can be imported at any moment, by using the import feature accessed from the same location on the screen, as shown in the example below. Afterwards, the specification can be modified and reused, other features of the tool can be used. Alternatively, the panel can be reset to an empty CEG specification, as shown in the same example.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/import.gif?raw=true)

# Feasibility Analysis Module
