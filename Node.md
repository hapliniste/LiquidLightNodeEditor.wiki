# Node definition

- Administrators will use the admin dashboard to create and manage nodes.
- This will involve specifying the inputs, outputs, and internal functions of the node using JavaScript code.
- Rendering methods will also be available to the JS code, so it display HTML inside the node.
- Once defined, the node will be available for use by end users in the node editor.
- End users will be able to create node graphs by dragging and dropping the defined nodes onto the canvas and linking them together.
- The node editor will provide tools for configuring the node inputs and outputs, as well as testing and running the node graph.
- The node graph will be executed by the backend, with the output data being routed through the nodes according to the links between them.


# Node rendering

- The code inside the node will have access to a rendering library that provides methods for displaying HTML within the node.
- This will allow the node to display rich, interactive content within the node editor interface, such as charts, tables, or other visualizations.
- The rendering library will be provided as part of the node definition process, and the administrator will be able to specify which methods and options are available to the node code.
- The node code will be executed by the backend, and the resulting HTML will be rendered and displayed within the node editor.
