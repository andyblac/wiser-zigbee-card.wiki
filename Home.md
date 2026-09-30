# Wiser Zigbee Card

See how your Wiser devices connect to their hub in Home Assistant. The card displays the network with product images, room labels and real parent/router connections. Tap a device for its Zigbee details, group devices by area, and save an arrangement that suits your dashboard.

Reviewed on **30 September 2026** against the local **3.0.5-beta.2-dev.1** build. This is a development build; features may differ from the release bundled with your Wiser integration. Older builds may have different controls, labels or layout-saving behaviour.

![Wiser Zigbee Card showing a network grouped by Home Assistant area](https://raw.githubusercontent.com/wiki/andyblac/wiser-zigbee-card/images/wiser-panel-2026-09-30.png)

*The unified Wiser panel’s Zigbee tab, with area grouping, the optional Home Assistant connection, and a device routed through a smart plug. Screenshot supplied on 30 September 2026.*

## Start here

1. [Install the card](https://github.com/andyblac/wiser-zigbee-card/wiki/Installation).
2. Open **Wiser → Zigbee** in the unified sidebar panel, or add a dashboard card and choose its **Wiser Hub** in the visual editor.
3. [Configure the view](https://github.com/andyblac/wiser-zigbee-card/wiki/Configuration) and explore the [map controls](https://github.com/andyblac/wiser-zigbee-card/wiki/Using-the-map).
4. Arrange devices and [save your layout](https://github.com/andyblac/wiser-zigbee-card/wiki/Saving-layouts).

## Guides

| Page | What you will find |
| --- | --- |
| [Installation](https://github.com/andyblac/wiser-zigbee-card/wiki/Installation) | Requirements, resource setup and upgrades |
| [Sidebar panel](https://github.com/andyblac/wiser-zigbee-card/wiki/Sidebar-panel) | Unified Wiser panel, hub selection, automatic sizing and panel settings |
| [Configuration](https://github.com/andyblac/wiser-zigbee-card/wiki/Configuration) | YAML reference and ready-to-use examples |
| [Using the map](https://github.com/andyblac/wiser-zigbee-card/wiki/Using-the-map) | Toolbar, gestures, device information and signal colours |
| [Areas and layouts](https://github.com/andyblac/wiser-zigbee-card/wiki/Areas-and-layouts) | Orientation, area grouping and map sizing |
| [Saving layouts](https://github.com/andyblac/wiser-zigbee-card/wiki/Saving-layouts) | Dashboard and panel saves, browser storage and Copy/Paste |
| [Troubleshooting](https://github.com/andyblac/wiser-zigbee-card/wiki/Troubleshooting) | Loading, missing details and persistence problems |
| [Development](https://github.com/andyblac/wiser-zigbee-card/wiki/Development) | Build, tests, demo and documentation maintenance |

The card includes English (US and British), German and French text and follows your Home Assistant profile language. Other languages use US English for card-specific text; native Home Assistant labels follow Home Assistant translations. Map and detail labels use Home Assistant device and area names, removing a leading **Wiser** prefix and redundant area names where appropriate.

[Source code](https://github.com/andyblac/wiser-zigbee-card) · [Report an issue](https://github.com/andyblac/wiser-zigbee-card/issues)
