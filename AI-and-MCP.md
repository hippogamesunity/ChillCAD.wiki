# AI and MCP

ChillCAD's desktop app exposes modeling and UI tools through **MCP** (Model Context Protocol). An agent can inspect objects, edit parameters, organize groups, run Boolean operations, and save or export files.

## Connect

1. Keep ChillCAD running and open **Main menu → Settings → Connect AI agent**.
2. Turn on **Enable MCP server**.
3. In a local MCP client, choose **Streamable HTTP** and paste the displayed **Server address**. No authentication token is required.
4. Copy the **Connection prompt** into your agent, then describe the modeling task.

Use the displayed address: the port can change. The server accepts connections only from the same computer; a remote or cloud client cannot reach your `127.0.0.1` address directly. Closing the connection window keeps the server running; the toggle stops it.

## Agent workflow

| Task | Tools / resource |
| --- | --- |
| Inspect the session and instructions | `csg_get_state`, `csg://guide` |
| Discover shapes and parameters | `csg_list_shapes`, `csg_get_shape` |
| Inspect or change objects | `csg_list_objects`, `csg_get_objects`, `csg_create_objects`, `csg_update_objects` |
| Operate the interface | `csg_ui`; inspect fresh controls before acting |
| Verify and save | `csg_screenshot`, `csg_project`, `csg_export` |

Coordinates are **XYZ with Z up**, in millimetres. Long operations return jobs: poll `csg_job` until they finish before making another change. Files and paths refer to the computer running ChillCAD.

Ask the agent to preserve your existing project, verify dimensions and images, and save the result. Shape nesting uses hierarchy drag-and-drop through `csg_ui`; direct creation/reparenting into a primitive is not supported by the semantic tools.

MCP grants access to your model and local file operations. Connect trusted clients; any information they send to an AI provider is covered by that provider's policy. See [Privacy Policy](Privacy-Policy).
