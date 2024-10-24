# EfExDep Lite.jsx v1.0.1
**Phordan 2024**

_**This script catalogs effects used in the active project, and the composition(s) and layer(s) they are applied to. It also provides a full recursive dependency checker for single compositions.**_

## v1.0.1
- Fixed bug where layer index was NaN when displayed in the tree view
- Fixed bug where disabled effects weren't being excluded from the tree view
- Disabled layers/effects now display properly in tree view when "Show Disabled Layers/Effects" is enabled
    - disabled effects are still mishandled when in "group by comp" view, however
- "Show Disabled Layers/Effects" is now enabled by default

### Features (v1.0.0):
- displays the effects used in the project, grouped in a collapsible tree structure.
- option to use Effects or Comps as the top-level grouping
- option to search through all comps or only those selected in the *Project* panel. 
- shows unique and total effect instances per comp, effect, and layer
- status & summary at top & bottom of panel
- Separate Dependency Checker to focus on a single composition
    - Show direct fx dependencies AND nested dependencies from any comps within the target comp
    - Ensures disabled effects are excluded from dependencies, unlike the tree view

### Available settings:
    - show/hide disabled layers & effect instances
    - use effect's displayName or matchName
         - *when an effect uses multiple display names across the project (like if it was renamed), the matchName is always used*

### Known Issues:
    - `effect.displayName` in Tree View only uses the first `displayName` found in the project, not all of them
    - Disabled effects still create "Effect" node in tree view
    - Haven't implemented enabled/disabled instance count in summary yet

### TODO fix/features:
    - Add Sorting options
    - Add Filtering options like:
         - first/third party effects
         - Effect visibility toggle list populated from the effects found in project or selection
         - A similar manufacturer toggle list
         - A similar category toggle list
    - Option to hide Counts in tree labels
    - Ability to "expand all" or "collapse all" in tree
    - Effect/Comp/Layer details dialog when double-clicking an item in the effectsTree
    - Exporting effect reports to txt, csv, pdf, or json
         - Project-wide reports with full detail & totals
         - Reports optionally respect current view-filters
         - Reports of individual comps, effects, or layers