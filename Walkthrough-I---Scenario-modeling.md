DRAFT - in progress

This page describes how to use the Used Oil LCA tool to construct new scenarios to model differences in used oil management.  For the most part, these changes are implemented by modifying fragment flow parameters in just a few processes; however any kind of parameter can be added.  The focus in this walkthrough is on creating a *template scenario* that contains all the changes of interest.  The template scenario can then be *cloned* multiple times, with the parameters edited separately in each clone.

## Getting Started

Access the app with a valid [[authorization code | Authorization]] enabling you to create scenarios.  Create a clone of the "Model Base Case" scenario.  Give it a descriptive name, like "Template Scenario".

This process should take between 5-15 seconds, depending on server load.  At the end, the new scenario should appear at the bottom of the list.

## Tagging Material Flow parameters

Next, visit the "Used Oil Management" fragment, making sure the newly created scenario is current.

The material flow parameters for the scenario are determined in just a few places.  In each case, navigate to the process and tag all desired parameters by clicking the "copy default value" button:

 * The "Used Oil Management" process inside the Used Oil Management fragment specifies the total quantity of collectable used oil, used oil collected via formal management, used oil to landfill, and water content of the collected used oil.  The balance of these values is used oil that is handled via informal management.

 * The "Scenario" process inside the Used Oil Collection sub-fragment specifies the disposition routes of the oil collected through formal management, including distillation, re-refining, export, RFO, and other fates such as waste treatment.

 * The "UO Export Splitter" process inside the UO_Exports fragment determines the transportation requirements and fate of used oil exported from California.




