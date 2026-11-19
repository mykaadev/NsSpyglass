# NsSpyglass Technical Documentation

## Architecture

### Modules

| Module | Type | Loading phase | Platforms | Content |
|---|---|---|---|---|
| `NsSpyglass` | Editor | Default | Win64, Linux | The tab spawner, the Window menu entry, the graph widget, the plugin info widget, the settings class |

The `.uplugin` sets `CanContainContent` to true, but the `Content` folder is empty. `Config/FilterPlugin.ini` lists no extra files. `Resources` holds the icon, the banner, and the README pictures.

### Folders

| Folder | Content |
|---|---|
| `Source/NsSpyglass/Public` | `NsSpyglass.h` (module), `Settings/NsSpyglassSettings.h`, `Widgets/SNsSpyglassGraphWidget.h`, `Widgets/SPluginInfoWidget.h` |
| `Source/NsSpyglass/Private` | The implementations. `NsSpyglass.cpp` builds the tab, and `SNsSpyglassGraphWidget.cpp` holds the layout, the paint, and the mouse input |
| `Docs/Showcase` | The graph picture and its HTML page |

### Main Classes

| Type | Responsibility |
|---|---|
| `FNsSpyglassModule` | Registers the nomad tab `SpyglassTab` and the Window menu entry. Builds the tab content in `OnSpawnPluginTab` |
| `UNsSpyglassSettings` | A `UDeveloperSettings` class with `Config=EditorPerProjectUserSettings`. It holds `Repulsion`, `CenterForce`, and `AttractionScale`. `GetSettings` returns the class default object |
| `SNsSpyglassGraphWidget` | A Slate widget. It holds the nodes, runs the layout in `Tick`, paints the stars, the lines, and the nodes in `OnPaint`, and handles the mouse |
| `FPluginNode` | One plugin: its name, the `IPlugin` pointer, the position, the velocity, the color, the links, the dependencies, the dependents, and the intro state |
| `FBackgroundStar` | One star of the background: position, alpha, target alpha, and fade speed |
| `SPluginInfoWidget` | The panel that shows the data of one plugin. `SetPlugin(nullptr)` clears it |

### Data Flow

`SNsSpyglassGraphWidget::BuildNodes` reads `IPluginManager::Get().GetEnabledPlugins()`. It makes one `FPluginNode` for each plugin. The category of the `.uplugin` gives the color, and an empty category becomes `Misc`. Each new category gets the next hue, in steps of 50, with `FLinearColor::MakeFromHSV8`. Then each enabled entry of the `Plugins` list of a descriptor adds a link, if the plugin manager knows that plugin:

- `Links` gets both ends. The layout uses these undirected links.
- `Dependencies` of the plugin and `Dependents` of the target get the directed link. The paint and the highlight use them.

The nodes start on a circle with a radius of 200.

`Tick` calls `RunForceAtlas2Step` once each frame. The name says ForceAtlas2, but the step is a plain force model:

1. **Mass**: 1 plus the link count of the node.
2. **Repulsion**: For each pair of active nodes, `Repulsion * 100 * MassA * MassB / Distance²`. The distance is at least 25.
3. **Attraction**: For each link, `(Distance - 140) * AttractionScale`, only when the distance is more than 140.
4. **Gravity**: `-Position * CenterForce * Mass`, toward the origin.
5. **Integration**: The velocity gets `Force / Mass * DeltaTime * 40` (60 while you drag a node), then a damping of 0.9, then a limit of 1000. A held node does not move.

`OnMouseMove` finds the node under the cursor. When it changes, the widget sets its tooltip and calls `OnNodeHovered`. `FNsSpyglassModule` binds this delegate to `SPluginInfoWidget::SetPlugin`.

`OnPaint` walks the `Dependencies` of the node under the cursor to get all downstream nodes, and the `Dependents` to get all upstream nodes. Downstream lines are 4 units wide with full alpha. Upstream lines are 2 units wide with an alpha of 0.3. Only these lines get arrowheads. All other lines are gray with an alpha of 0.05.

The spin boxes in the tab write to the mutable class default object and call `SaveConfig` on each value change. `Tick` reads the settings each frame, so the layout uses a new value at once.

## Lifetime

- `FNsSpyglassModule::StartupModule` registers the nomad tab spawner with the menu type `Hidden`. It also adds a startup callback to `UToolMenus` that extends `LevelEditor.MainMenu.Window` with the section `SpyglassMenu` and the entry `OpenSpyglass`.
- When the tab opens, `OnSpawnPluginTab` makes the graph widget, three spin boxes, and the info widget. The spin boxes read the settings one time, here.
- `SNsSpyglassGraphWidget::Construct` sets the zoom to 0.75, builds the nodes, and starts the intro. Each node starts inactive. The nodes, sorted by link count, get a delay of 0.02 seconds each, and fade in over 0.25 seconds. An inactive node takes no part in the layout or the hit test.
- `Tick` limits the frame time to 0.05 seconds. Slate ticks the widget only while the tab is visible. The layout has no rest state.
- `OnPaint` builds the nodes again if the list is empty. It makes 250 stars when the widget size changes.
- When the tab closes, Slate destroys the widgets. The node positions and the view are lost.
- `ShutdownModule` calls `UToolMenus::UnregisterOwner(this)` and removes the tab spawner. The menu entry has no owner scope, so the call does not remove it.
- The plugin has no editor-time ticker, no world objects, and no runtime part. It has no effect on play in the editor or on pause.

## Extension Points

The widgets have no virtual functions for projects, and no class has an export macro. Thus a project can change only these values without a change to the plugin:

- **Layout forces**: `Repulsion`, `CenterForce`, and `AttractionScale` in Editor Preferences or in the tab.
- **Node color**: The `Category` field of each `.uplugin`.
- **Panel content**: The `FriendlyName`, `Description`, `CreatedBy`, `DocsURL`, `Modules`, and `Plugins` fields of each `.uplugin`.

To change more, change the plugin code:

- **A rebuild button**: `SNsSpyglassGraphWidget::RebuildGraph` and `RecenterView` are public, but no code calls them. A button in `OnSpawnPluginTab` can call them. `RebuildGraph` does not start the intro again.
- **A new setting**: Add a `Config` property to `UNsSpyglassSettings`, set its default in the constructor, and read it through `GetSettings` in `Tick` or `OnPaint`.
- **Other callers in C++**: Add `NSSPYGLASS_API` to the classes that other modules must call.

## Dependencies

| Dependency | Kind | Why |
|---|---|---|
| Core | Public | Base types |
| CoreUObject, Engine | Private | Reflection and the settings class default object |
| DeveloperSettings | Private | The base class of `UNsSpyglassSettings` |
| Projects | Private | `IPluginManager`, `IPlugin`, and the plugin descriptors |
| Slate, SlateCore, InputCore | Private | The widgets, the paint, and the mouse keys |
| ToolMenus | Private | The Window menu entry |
| UnrealEd | Private | Editor module support |

The `.uplugin` lists no plugin dependencies.

## Performance

- The layout step is O(n²) in the count of active nodes. It runs each frame while the tab is visible, also when the nodes are still.
- Each step allocates two arrays of node count size: `Mass` and `Force`.
- Each paint draws 250 stars, one line for each dependency, and one rounded box and one or two text elements for each node. It measures the text of each node and makes a brush for each node.
- While the cursor is on a node, each paint walks the dependency and dependent lists and fills three sets.
- The info panel builds its module and dependency lists again only when the node under the cursor changes.
- The plugin is an editor module, so a game or Shipping build has no cost from it.

## Networking

The plugin is editor only and local. It does not replicate.
