# Blairpath Dev Tools Tutorial

## Activating dev tools

While on the map page, press `T` to toggle dev tools. This lets you view and edit two object types: vertices and edges.

## Instructions for all object types
- Click an object to activate it.
  - **Note:** Temporary edges (edges connected to places) cannot be activated.
- Press `BACKSPACE` or `DELETE` to delete the active object.
- Click the active object again to deactivate it.

## Vertices
Blairpath's vertices are further divided into 3 subtypes, each displayed with a different shape and created through a different method.
| Subtype | How it's displayed | How to create it |
| --- | --- | --- |
| Place | Place name (portables also have a red rectangle) | Must be added through text in `data.json` |
| Path | Circle | Press `P` to add at the cursor |
| Border | Square | Press `B` to add at the cursor |

## Edges
You can create an edge as follows:
1. Activate a vertex. This becomes the first endpoint.
2. Activate another vertex. This becomes the second endpoint and creates an edge.

## Transformations
1. Activate the vertex you want to transform.
2. There are 2 possible transformations:
    1. **Translations (path/border vertices only):** Press `W`/`A`/`S`/`D` to shift up/left/down/right.
    2. **Rotations (portables only):** Press `[` or `]` to rotate counterclockwise or clockwise by 1 degree.

## Saving
1. Press `C` to copy all map data to your clipboard.
2. Paste the map data into `/assets/data.json` under Blairpath's repository. Submit a pull request if you'd like to propose a change.