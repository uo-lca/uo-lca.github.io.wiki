
LCIA (Life Cycle Impact Assessment) is a phase of life cycle assessment where potential environmental impacts are calculated.

## LCIA Method

An LCIA method defines a methodology for assessing a particular type of potential impact, such as global warming. 
The impact category indicator and reference quantity specify how impact is quantified.

LCIA methods are activated in the Used Oil LCA tool by checking boxes in the **Active** column of the LCIA Methods 
table on the tool's default view (Home). LCIA methods are color coded by impact category as follows.

<span style="background-color:#efedf5">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Abiotic resource depletion

<span style="background-color:#edf8b1">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Acidification

<span style="background-color:#e0f3db">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Aquatic eco-toxicity

<span style="background-color:#e5f5e0">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Aquatic Eutrophication

<span style="background-color:#e5f5e0">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Biotic resource depletion
        
<span style="background-color:#fee0d2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Cancer human health effects

<span style="background-color:#ffeda0">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Climate change

<span style="background-color:#deebf7">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Ionizing radiation

<span style="background-color:#fff7bc">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Land use

<span style="background-color:#e5f5f9">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Non-cancer human health effects

<span style="background-color:#ece2f0">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Ozone depletion

<span style="background-color:#edf8b1">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Photochemical ozone creation

<span style="background-color:#f0f0f0">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Respiratory inorganics

<span style="background-color:#e5f5e0">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
Terrestrial Eutrophication

Click on an LCIA method name to navigate to the LCIA Method view.
This view displays important LCIA method attributes and characterization factors. 
To see the data source, an ILCD\* formatted XML file, 
click on the **ILCD Reference** LCIA Method Data Set link. 

\* ILCD : International Reference Life Cycle Data System, developed by the European Commission. 

### Characterization Factors

Characterization factors associate impact factors with elementary flows. 
An elementary flow is material or energy that is directly input to or output from the environment.

## LCIA Result

An LCIA result is impact measured in the common unit of the LCIA method's reference quantity. The result is computed by 
applying characterization factors to life cycle inventory analysis.
Life cycle inventory analysis is another phase of
life cycle assessment that 
compiles a list of quantified flows for a given fragment or process. 

### Fragment LCIA

The Fragment LCIA view contains waterfall charts showing LCIA results for a fragment and one or more scenarios. 
Scenario selection is constrained to those scenarios whose top-level fragment is the selected fragment.

Each active LCIA method has a panel containing waterfall charts for each selected scenario. A waterfall 
chart shows the cumulative LCIA result at each stage of the selected fragment's life cycle. 
Fragment stages form the vertical axis of each chart. The horizontal axis represents impact quantity. Its range is 
consistent across scenarios to facilitate comparison. 

### Process LCIA

The Process LCIA view displays LCIA results for one scenario selection and one process selection. 

Click on the **ILCD Reference** Process Data Set link to see information about the selected process. 

If the process **Data Source** is private, then Input and Output flows are not displayed, 
and only cumulative LCIA results are shown.

If the data source is not private, each active LCIA method with positive results has a bar chart showing positive impacts 
associated with
the selected process flows. In each bar chart, elementary flows are sorted in descending order by LCIA result. 
Positive results too small to display are grouped together as Aggregate flow.

Click on the Flow Details button to navigate to the LCIA Flow Details view.

### LCIA Flow Details

This view displays elementary process flows and scenario parameters that override default emission/dissipation factors. 
 







