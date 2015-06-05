# View Navigation

**Used Oil LCA** is a single page web application with multiple views. When you first open the application, it automatically navigates to the home view. The main views are listed on the left side of the navigation bar at the top of the page. 
Select a view to navigate there. Each view contains links to other views.

## Navigation Routes

Whenever you navigate to a view, the route is appended to the web app URL after a hash mark `#`. For example, after navigating to the Fragment LCIA view, the web app URL will have `#/home/fragment-lcia` at the end. Sometimes, the route will contain numbers that identify components to be viewed. For example, when you click on a link for an LCIA method with identifier = 1, the end of the URL will be `#/home/lcia-method/1`. 

Route | View
----- | ----
#/home | Used Oil LCA Home          
#/home/fragment-lcia |  Fragment LCIA in top-level comparison mode
#/home/process-lcia | Process LCIA
#/home/fragment-sankey | Fragment Flows
#/home/fragment-sankey/fragment-lcia | Fragment LCIA in fragment navigation mode
#/home/fragment-sankey/process-instance/*identifier* | Process Instance
#/home/scenario/*identifier* | Scenario Detail
#/home/lcia-method/*identifier* | LCIA Method

A route may also include URL parameters providing additional information to the view. For example, the 
Process Instance route,
`#/home/fragment-sankey/process-instance/845?activity=2.2995555059771145e-9&scenarioID=1&fragmentID=55`, contains 3 URL parameters specifying the current fragment navigation activity level, scenario identifier, and fragment identifier.
