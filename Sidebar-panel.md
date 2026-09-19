# Sidebar panel

Enable **Show Wiser Zigbee in sidebar** under the Wiser integration’s **UI options** for each hub you want to include. The **Wiser Zigbee** entry uses a custom house-and-network icon.

## Hub tabs and sizing

The header shows hub-name tabs, including on single-hub installations. Switch tabs to view each hub’s map. The map uses the available width and height automatically; fixed map height is a dashboard-card option only.

## Panel settings

Administrators can open the header’s settings button to customise the panel. Settings and saved layouts are stored per hub in Home Assistant, separately from dashboard cards, and are shared across browsers.

Theme mode changes the map card only. The header and settings dialog retain Home Assistant’s theme. See [Configuration](https://github.com/andyblac/wiser-zigbee-card/wiki/Configuration) for the display options.

Use the toolbar’s Copy/Paste menu to transfer settings and positions between panels and dashboard cards. The destination hub remains unchanged. See [Saving layouts](https://github.com/andyblac/wiser-zigbee-card/wiki/Saving-layouts).

## Integration support

The panel is included in `wiser-zigbee-card.js`; sidebar registration, the custom icon and settings storage are supplied by the integration. Development testing requires matching integration support. Replacing only the card bundle does not install those backend features.
