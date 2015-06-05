# View Navigation

**Used Oil LCA** is a single page web application with multiple views. When you first open the application, it automatically navigates to the home view. The main views are listed on the left side of the navigation bar at the top of the page. 
Select a view to navigate there. Each view contains links to other views.

## Navigation Routes

Whenever you navigate to a view, the route is appended to the web app URL after a hash mark `#`. For example, after navigating to the Fragment LCIA view, the web app URL will have `#/home/fragment-lcia` at the end. Sometimes, the route will contain values that identify components to be viewed. For example, when you click on a link for an LCIA method with identifier = 1, the end of the URL will be `#/home/lcia-method/1`

Route | View
----- | ----
#/home | Used Oil LCA Home          
`  `/fragment-lcia |  Fragment LCIA
`  `/process-lcia | Process LCIA
`  `/fragment-sankey | Fragment Flows
`  `/scenario/*identifier* | Scenario Detail
`  `/lcia-method//*identifier* | LCIA Method
  