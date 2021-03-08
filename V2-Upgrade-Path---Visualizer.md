# V2 Upgrade Path - Visualizer

webG v1 was put together quickly to serve a specific purpose.
The need for visualisation and tagging tools in the graph-data/ML community has skyrocketed. 
The need for a tool to visualize and tag elements in a web page has increased.
webG needs to support a bunch of new features in order to be that tool.
Unfortunately version 1 was not written with extensibility in mind.
These growing needs necessitate a complete revamp of webG.


## Major Upgrades

- React.js-based front-end
- (Back-end) A comprehensive flask API for graph processing
- New visualization library ([vis.js](https://visjs.github.io/vis-network/docs/network/)) replacing v1's El Grapho
- A two-column layout that renders the web page in one column and the (DOM) graph in another
- Increased/Improved user interaction with graph


## Essential Features

- Multiple graph layouts that reveal useful patterns
- Network Filtering: Custom Filter Logic (eg: nodes with more than 2 children)
- Node collapse and expand
- Combine similar nodes through user interaction
- Support for multiple modes
  - Overlay Mode: Graph overlayed on top of the web page
  - (default) Split Mode: Common state between column 1 and 2
    - Highlight nodes in column 1 when user hovers over elements in column 2
    - Partially render elements in column 2 based on selected nodes in column 1
    - Select multiple elements in column 2
  - Comparison Mode: Compare 2 web pages
    - Highlight difference between graphs
    - Switch to graph-mode
  - Full Page Mode: Use the entire page space to display graph or web page
    - Option to switch modes


### Fancy Features

- Edit Mode: Duplicate/Delete/Edit nodes/DOM elements
- Node-type-specific icons to represents nodes in DOM graph (eg: :framed_picture: to represent image element)










