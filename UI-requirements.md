NOTE: What follows currently describes an early conception of the user interface flow that was later superseded by a design that combines match selection and graph visualization into one page.

link-viz as a web-based application comprises 3 pages at a minimum:

* Landing
* Match selection
* Graph visualization

The user is first presented with the **landing page**, where they are to input a URL and datetime range for matching. The landing page holds the following UI elements:

* Heading
* About text
* Background artwork
* Match inputs:
  * URL
  * Datetime range

After the user submits a URL and datetime range via the landing page, they are transferred to the **match selection page**, where they are to select one entry from the set of time-versioned snapshots for the URL they previously entered as well as select a graph depth. The user may alternatively edit the URL and datetime range and call up a new instance of the match selection page. The match selection page holds the following UI elements:

* Heading
* Match inputs (as in landing page)
* Match results
* Graph depth

After the user makes a selection and specifies a graph depth via the match selection page, they are transferred to the **graph visualization page**, where the graph is rendered. The graph visualization page holds the following UI elements:

* Heading
* Match inputs (as in landing page)
* Graph rendering and navigation area:
  * Graph
  * Depth and navigation
  * Datetime slider
* Add-ons:
  * Vizors
  * Finders

The following shows the basic user interface flow:

![User interface flow diagram](https://github.com/arcalex/link-viz/raw/master/doc/ui-flow.png)

In summary, the match selection page lists available snapshots of a URL given input received from the landing page or elsewhere. Selecting an item on the match selection page transfers to the graph visualization page, where the graph is rendered. Controls on the graph visualization page cause the graph to re-render.

A rendered graph always has a single node in focus. Upon initial rendering of a graph, the node representing the match URL is focused. Another node in the graph may then be selected to be put in focus instead. Graph controls are **navigation and depth** for controlling what and how much of the graph is in the viewport, **datetime slider** for transitioning the graph across the time dimension, and **[vizors and finders](https://github.com/arcalex/linkgate-use-cases/wiki/Vizors-and-finders)** (to be implemented as add-ons) for exploring the graph.