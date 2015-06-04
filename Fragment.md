A life cycle inventory fragment is a piece of a life cycle inventory model.  A fragment  can be described as a set of nodes connected by links without any loops.
	Each node in a fragment is either a process, a sub-fragment, or an input or output flow that is exchanged with the external world.  A fragment has an implicit 
	"system boundary" defined by the nodes it contains.  Input or output flows cross the system boundary.


![Fragment Sankey Diagram](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/UOM-fragment.png)

**A Fragment showing the top level of the Used Oil Management LCI model.**

## Fragment Flows

This view displays fragment nodes and edges with a sankey diagram. Hover over a node to see a tool-tip displaying the node
 type and name.

### Node Types ###
<span style="background-color:#8da0cb">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
A **Process** node represents a unit process transforming input flows into output flows within the system boundary.
Click on a process node to navigate to the Process Instance view.

<span style="background-color:#66c2a5">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
A **Sub-Fragment** node represents another fragment within the current fragment. Click on a sub-fragment node to navigate to an
expanded view of the sub-fragment.

<span style="background-color:#fc8d62">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
An **InputOutput** node represents an input or output flow exchanged with the external world.

### Links ###

Sankey diagram links represent flows within the system. Hover over a link to see the flow name and its magnitude.
Flow direction is from left to right.

<span style="background-color:#e5c494">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Flows with positive magnitude.

<span style="background-color:#b3b3b3">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Flows with negative magnitude.




