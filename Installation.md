# Installation

## Requirements

- A working Home Assistant instance and Wiser integration with your hub configured.
- The integration must provide the `wiser/hubs` and `wiser/zigbee` WebSocket commands used by the card.
- For development testing only: access to dashboard resource configuration and the Wiser integration’s `frontend` directory.

This card displays the network supplied by the Wiser integration. It does not discover or pair Zigbee devices itself. The visual editor uses native Home Assistant controls.

## Release installation

Release versions of Wiser Zigbee Card are included with the [wiserHomeAssistantPlatform](https://github.com/asantaga/wiserHomeAssistantPlatform) integration. Install or update the integration to receive the bundled card; no separate card download or manual bundle replacement is needed.

Add **Wiser Zigbee Card** to your dashboard, open the visual editor and select **Wiser Hub**. For manual card configuration:

```yaml
type: custom:wiser-zigbee-card
hub: your_hub_name
```

Use the discovered hub name in place of `your_hub_name`.

## Testing a development build

1. Build the development bundle using the [development guide](https://github.com/andyblac/wiser-zigbee-card/wiki/Development). A local build produces `dist/wiser-zigbee-card.js`.
2. Replace the integration’s `frontend/wiser-zigbee-card.js`, normally at `/homeassistant/custom_components/wiser/frontend/wiser-zigbee-card.js` (or `config/custom_components/wiser/frontend/wiser-zigbee-card.js`, depending on how you access the configuration directory).
3. Update the existing dashboard JavaScript module resource to the version of the development build you installed, for example:

   ```yaml
   url: /wiser/wiser-zigbee-card.js?v=3.0.0-dev.65
   type: module
   ```

4. Reload Home Assistant in the browser.

Keep a single resource entry for the card. The `/wiser/` route is provided by the integration; no `/local/` resource is needed. An integration update may replace the development bundle with its included release version.

Each card displays one hub. Add a separate card for each additional hub.

Product images are embedded in the bundle; no separate image directory or external image service is required.

## Updating

For release versions, update the [wiserHomeAssistantPlatform](https://github.com/asantaga/wiserHomeAssistantPlatform) integration.

For development testing, replace the bundle again and change the existing resource’s version query string to match the new build. Reload Home Assistant in each browser that uses the dashboard. Keep the card configuration unless you intend to change it. If old controls remain visible, see [Troubleshooting](https://github.com/andyblac/wiser-zigbee-card/wiki/Troubleshooting).
