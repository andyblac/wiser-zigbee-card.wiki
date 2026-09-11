# Installation

## Requirements

- A working Home Assistant instance and Wiser integration with your hub configured.
- The integration must provide the `wiser/hubs` and `wiser/zigbee` WebSocket commands used by the card.
- Access to dashboard resource configuration and the Wiser integration’s `frontend` directory.

This card displays the network supplied by the Wiser integration. It does not discover or pair Zigbee devices itself. The visual editor uses native Home Assistant controls.

## Manual installation

1. Obtain the built `wiser-zigbee-card.js` bundle from the project's [releases](https://github.com/andyblac/wiser-zigbee-card/releases), if available, or build it using the [development guide](https://github.com/andyblac/wiser-zigbee-card/wiki/Development). A local build produces `dist/wiser-zigbee-card.js`.
2. Replace the card bundle at `/homeassistant/custom_components/wiser/frontend/wiser-zigbee-card.js`.
3. Set the dashboard JavaScript module resource to `/wiser/wiser-zigbee-card.js?v=3.0.0-dev.65`. If resources are managed in YAML, the entry is:

   ```yaml
   url: /wiser/wiser-zigbee-card.js?v=3.0.0-dev.65
   type: module
   ```

4. Reload the browser, edit your dashboard and add the Wiser Zigbee Card. You can also add a manual card:

   ```yaml
   type: custom:wiser-zigbee-card
   hub: your_hub_name
   ```

5. Open the visual editor and select **Wiser Hub**. Use the discovered hub name in place of `your_hub_name`.

Each card displays one hub. Add a separate card for each additional hub.

Product images are embedded in the bundle; no separate image directory or external image service is required.

## Updating

Replace `/homeassistant/custom_components/wiser/frontend/wiser-zigbee-card.js` with the updated bundle. Change the resource's query string to identify the installed build, for example:

```text
/wiser/wiser-zigbee-card.js?v=3.0.0-dev.65
```

Reload Home Assistant in each browser that uses the dashboard. Keep the existing resource path and card configuration unless you intend to change them. If old controls remain visible, see [Troubleshooting](https://github.com/andyblac/wiser-zigbee-card/wiki/Troubleshooting).
