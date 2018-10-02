# Version 1.0.1

Date Released: 10/2/2018

Released for the second day (Oct 3) of the October 1, 2018 study with Ptolemy's Alexander the Great.

## New Features:

* **Improved Template system** -- The template system can now define five aspects of the node and edge forms:

1. The form field *label*, e.g. "Notes" or "Signifcance"
2. The `type` *options* for both nodes and edges, e.g. "Person", 'Group", etc.
3. The *color* of the node type, e.g. red for "Person"
4. Whether the field should be shown or *hidden* on both the Node Panel and the Node Table and Edge Table views.
5. The *order* of the options fields are defined by the order they appear in the template.

* **Modified Fields** -- 
  * "Notes" has been renamed "Significance"
  * "Info" has been removed.
  * "Citation" has been moved ahead of "Significance"

## Bug Fixes:

* Group ID information has now been restored in the research logs.


---


# Version 1.0.0

Date Released: 9/30/2018

Released for the October 1, 2018 study with Ptolemy's Alexander the Great.

## New Features:

* **Template system** -- Define and load node types and edge types and colors via a template `.json` file.

* **Swap Source and Target** -- Added a "Swap Source and Target" button to Edge Editor.

* **Change Source/Change Target** -- Added buttons to change the existing source or target nodes for Edge Editor.

* **Edge Weight** -- Edge line weight is now determined by the number of links between nodes.

* **Sessions** -- Administrators can now define group login tokens.  Research data logging is tagged by group id.  Graphs are read-only until you log in.

* **Deep State** -- Data is now stored in a centralized database on the server.  Network IDs are now unique.

## Future Features:

* **Node Edit Locking** -- Nodes are not yet locked out when someone is editing them.  If two people edit a node at the same time, their changes will clobber each other.

---

# Version 0.1.0

Date Released: 8/28/2018

First major release of the tool for internal testing.

## Main Features:

* **Network Graph View** -- Network graph view rendered via D3 that supports zooming and panning.  Nodes may be selected directly by clicking.  Nodes may also be dragged to view relationships.

* **Search Field** -- Search for existing nodes by typing in a search field that will provide auto-complete suggestions.

* **Node Viewer** -- View and edit a single node's parameters along with all of the edges attached to the node.

* **Edge Viewer** -- View and edit edge data.  Edge views are collapsible to make it easier to see all of the edges attached to a node.

* **Node and Edge Tables** -- View all of the nodes and edges in the graph in a table list.  Nodes and edges can be selected for viewing and editing directly from the table.

* **Help** -- Rudimentary help button that shows simple help text.