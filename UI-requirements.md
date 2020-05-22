link-viz as a web-based application comprises 3 pages at a minimum:

* Landing
* Match selection
* Graph visualization

The user is first presented with the **landing page**, where they are to input a URL and datetime range for matching. The landing page holds the following UI elements:

* Heading
* About text
* Background artwork
* Match input
  * URL
  * Datetime range
  * Go button

After the user submits a URL and datetime range via the landing page, they are transferred to the **match selection page**, where they are to select one entry from the set of time-versioned snapshots for the URL they previously entered as well as select a graph depth. The user may alternatively edit the URL and datetime range and call up a new instance of the match selection page. The match selection page holds the following UI elements:

* Heading
* Match input (as in landing page)
* Match results
* Graph depth

After the user makes a selection and specifies a graph depth via the match selection page, they are transferred to the **graph visualization page**, where the graph is rendered. The graph visualization page holds the following UI elements:

* Heading
* Match input (as in landing page)
* Graph rendering and navigation area
  * Graph
  * Depth
  * Datetime slider
* Add-on panels
  * Vizors
  * Finders

The following shows the basic user interface flow:

![User interface flow diagram](https://github.com/arcalex/link-viz/raw/master/doc/ui-flow.png)