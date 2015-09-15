DRAFT - in progress

This page describes how to use the Used Oil LCA tool to construct new scenarios to model differences in used oil management.  For the most part, these changes are implemented by modifying fragment flow parameters in just a few processes; however any kind of parameter can be added.  The focus in this walkthrough is on creating a *template scenario* that contains all the changes of interest.  The template scenario can then be *cloned* multiple times, with the parameters edited separately in each clone.

## Getting Started

Access the app with a valid [[authorization code | Authorization]] enabling you to create scenarios.  

![Authorize](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/walkthrough-auth.png)

Create a clone of the "Model Base Case" scenario.  Give it a descriptive name, like "Template Scenario".

![Clone the Base Case Model](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/clone-scenario.png)

![New Scenario](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/template-scenario.png)

This process should take between 5-15 seconds, depending on server load.  At the end, the new scenario should appear at the bottom of the list.

## Tagging Material Flow parameters

Next, visit the "Used Oil Management" fragment, making sure the newly created scenario is current.

![Visit Top Level Fragment](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/click-on-fragment.png)

The material flow parameters for the scenario are determined in just a few places.  In each case, navigate to the process and tag all desired parameters by clicking the "copy default value" button:

 * The "UO Management Splitter" process inside the Used Oil Management fragment specifies the total quantity of collectable used oil, used oil collected via formal management, used oil to landfill, and water content of the collected used oil.  The balance of these values is used oil that is handled via informal management.

 * The "Scenario" process inside the Used Oil Collection sub-fragment specifies the disposition routes of the oil collected through formal management, including distillation, re-refining, export, RFO, and other fates such as waste treatment.

 * The "UO Export Splitter" process inside the UO_Exports fragment determines the transportation requirements and fate of used oil exported from California.

1. Visit the "UO Management Splitter" process instance:

  ![Used Oil Management](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/uom.png)

  ... and select the material flow parameters by clicking the "copy" button (omitting the coproduct accounting flow).  Be sure to "apply changes" afterwards!:

  ![Used Oil Management](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/uom-params.png)

2. Return to the Used Oil Management fragment, and navigate to UO Formal Management subfragment, and then Used Oil Collection subfragment.  Click on the "Scenario" Process to visit the process instance.

  ![Scenario Process](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/scenario.png)

  ... and select all relevant flows as parameters by clicking the "copy" button.  be sure to "apply changes" afterwards:

  ![Scenario Parameters](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/scenario-params.png)

3. Navigate back up to UO Formal Management, and then UO Exports.  Click on the "UO Export Splitter" process to visit the process instance.  Continue to select relevant parameters there, remembering to "apply changes" when finished.

  ![Export Parameters](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/export-params.png)

4. You're done creating the template! If you return to the home page and view the details of "Template Scenario", you will see all your selected parameters:

  ![Template Scenario](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/finished-template-scenario.png)

5. You may now clone the template scenario as many times as you like, changing the scenario name and parameter values each time to develop alternative used oil management scenarios.  Then you can view the results in the "Scenario LCIA Results" view.

  ![2015 Scenario](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/2015-scenario.png)

  ![2015 Scenario](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/edit-2015-scenario.png)

  ![2015 Scenario Results](https://github.com/uo-lca/uo-lca.github.io/blob/master/img/2015-results.png)

Note that all of the parameters we selected in this walk-through were dependency parameters, meaning they will not affect any individual process emissions, used oil composition, or LCIA factors.  If you want to add these types of parameters to the template scenario, you can do so- ensuring that all scenarios created by cloning the original will include the same parameters.
