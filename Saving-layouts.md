# Saving layouts

Drag devices into place, optionally use **Tidy layout**, then press **Save layout**. Saving includes positions, orientation, grouping, link-label visibility, detailed/map-only view and whether the magnifier is enabled.

## Editable storage dashboards

On an editable storage dashboard, Save layout writes this card's configuration through Home Assistant's dashboard save mechanism. The arrangement is then available in other browsers using that dashboard.

When working in the card editor's preview, Save layout sends the positions to the matching editor draft. Press the editor's **Save** button to apply that draft to the dashboard.

A save requires the card to be identified uniquely. Use a unique `layout_id` for otherwise identical cards. Unsupported dashboard modes, generated dashboard strategies or failed dashboard writes produce a save error.

## YAML dashboards and manual transfer

1. Arrange the map and press **Copy** in the toolbar.
2. Open your existing card YAML.
3. Merge the copied fields into the card, replacing any existing fields with the same names.
4. Retain the card's `type`, `hub`, title and other configuration, then save or apply the dashboard changes.

The clipboard contains a **fragment**, not a complete card. It includes `magnifier`, `show_labels`, `map_only`, `orientation`, `group_by` and `layout_data`. It does not contain `type` or `hub`. Do not create duplicate YAML keys when pasting it.

Use the generated coordinates rather than inventing node IDs. Copy works in both detailed and map-only views; there is no separate layout-export section in the current card.

## Which positions take priority?

When a map loads, a compatible `layout_data` object in the card configuration takes priority over browser-saved coordinates. Browser storage is a fallback when no compatible configured layout exists. If neither is available, the card uses an automatic layout.

While the map is already running, refresh preserves current positions, including unsaved dragging, and the current viewport.

Browser layout identity includes dashboard path, hub, card name and `layout_id`, with separate layouts for orientation and area grouping. Changing any of those may select a different local layout. Clearing browser site data removes local layouts but does not remove coordinates saved in dashboard configuration.

To replace an arrangement, use Tidy, adjust positions and save again. Removing `layout_data` alone can reveal an older browser fallback.

## Save feedback

Successful Copy and Save actions show brief confirmations beside their buttons. Failures show an error. A browser copy may have been stored even if the dashboard save failed, so a layout that survives locally is not proof that it was saved for other browsers. Use Copy and merge the YAML if dashboard saving is unavailable.
