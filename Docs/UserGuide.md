# NsSpyglass User Guide

## Purpose

NsSpyglass shows the plugins of a project as a graph in an editor tab. Each node is an enabled plugin. Each line goes from a plugin to a plugin that its `.uplugin` file names in its `Plugins` list. The layout moves under forces, and you can drag nodes, pan, and zoom.

NsSpyglass is an editor tool only. It does not change plugins, it does not read module dependencies from `Build.cs` files, and it adds nothing to a game build.

[![The Spyglass graph of an example project, with one plugin under the cursor](Showcase/img/dependencygraph.png)](Showcase/DependencyGraph.html)

## Setup

1. Copy the `NsSpyglass` folder into the `Plugins` folder of your project.
2. Open the project and enable NsSpyglass in Edit > Plugins.
3. Restart the editor.

The plugin has one editor module. It builds for Win64 and Linux only. You do not add a module dependency, and no project settings are necessary.

## Quick Start

### Editor

1. Select Window > Spyglass > Plugin Dependency Viewer.
2. Wait for the nodes to appear. The nodes with the most links come first.
3. Move the cursor onto a node. The panel on the right shows the data of that plugin.

### Blueprint

The plugin has no Blueprint nodes for the graph. Use the Window menu to open the tab.

`Get Settings` is a static Blueprint function on `NsSpyglassSettings`. It is in an editor module, so only an editor-only Blueprint, such as an Editor Utility Blueprint, can call it. The settings fields are not visible to Blueprint, so the returned object gives no values.

### C++

The tab has the id `SpyglassTab`. An editor module that depends on `Slate` can open it.

```cpp
#include "Framework/Docking/TabManager.h"

// Opens the Spyglass tab, or brings it to the front
FGlobalTabmanager::Get()->TryInvokeTab(FName(TEXT("SpyglassTab")));
```

The NsSpyglass module must be loaded first, because its startup registers the tab.

## Common Tasks

### Find what a plugin needs

1. Open the Spyglass tab.
2. Move the cursor onto the node of the plugin.
3. Read the thick lines with arrowheads. They go to each plugin that it needs, and on to the plugins that those plugins need.

### Find what needs a plugin

1. Move the cursor onto the node of the plugin.
2. Read the thin, dim lines. They come from each plugin that needs it, directly or through other plugins.

### Read the data of a plugin

1. Move the cursor onto the node.
2. Read the panel on the right: the name, the description, the author, the modules, and the **Depends on** list.
3. If the plugin has a docs URL, click **Documentation** to open it in the web browser.

In the module list, a `Runtime` module is blue. All other module types are yellow.

### Move the view

| Input | Effect |
|---|---|
| Left drag on a node | Moves the node. The forces do not move it while you hold it |
| Left drag on empty space | Pans the view |
| Right drag | Pans the view |
| Mouse wheel | Zooms at the cursor, from 0.2 to 10 times |

The view starts at a zoom of 0.75. The node labels fade when the zoom is below 1.

### Change the layout

1. In the Spyglass tab, change **Repulsion**, **Center Force**, or **Attraction Scale**.
2. The graph uses the new value at the next frame.

The tab saves each change to your user settings at once.

### Show a new plugin in the graph

1. Enable the plugin.
2. Close the Spyglass tab and open it again.

The graph reads the plugin list one time, when the tab opens.

## Rules

- Use the tab in the editor only. A game build does not contain the plugin.
- Expect only `.uplugin` references in the graph. A module dependency in a `Build.cs` file does not make a line.
- Give each plugin a `Category` in its `.uplugin` file. The graph colors the nodes by category. A plugin with no category goes into `Misc`.
- Give each plugin a `DocsURL` if you want the **Documentation** link in the panel.

## Settings

Open Edit > Editor Preferences > Plugins > Ns Spyglass Settings. The same three values are in the panel of the Spyglass tab. The values go into `EditorPerProjectUserSettings`, so each user and each project keeps its own values.

| Setting | Default | Effect |
|---|---|---|
| **Repulsion** | 1000 | The push between each two nodes. The layout multiplies it by 100. The tab slider goes from 100 to 1000. A typed value can go down to 0 |
| **Center Force** | 0.05 | The pull of each node toward the middle of the view. The tab slider goes from 0 to 1 |
| **Attraction Scale** | 1 | The pull along each line, when the line is longer than 140 units. The tab slider goes from 0.1 to 2 |

The default of **Repulsion** is also the maximum of the tab slider.

## Debug

The plugin has no console commands, no console variables, and no log category. The graph itself is the debug view.

- A node with a light color comes from the engine. Other nodes have the full color of their category.
- The tooltip of the graph shows the name of the node under the cursor.

## Limits

- The graph reads the enabled plugins only when the tab opens. No button builds the graph again.
- The graph does not save node positions. Each new tab starts with a new layout.
- The layout runs one step each frame while the tab is visible. It never stops, also when the nodes are still.
- The push between nodes checks each pair of nodes, so the cost grows with the square of the plugin count.
- The intro fade and the background stars run in `Tick`, not in `NsTween`.
- The colors, the node sizes, the line widths, the star count, the zoom limits, and the layout constants are values in C++. No setting changes them.
- The category colors use a hue step that overflows after the sixth category. Thus a seventh category and the next ones can get colors close to other categories.
- The tab panel reads the settings only when the tab opens. A change in Editor Preferences moves the graph, but the tab sliders show the old value.
- The settings class and the widgets have no export macro. Other modules cannot call them in C++.
- The module builds for Win64 and Linux only. It does not build on Mac.
- The Window menu entry stays after the module shuts down, because the entry has no menu owner.
