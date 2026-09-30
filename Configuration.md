# Configuration

Use the visual editor for everyday settings. YAML exposes the same settings plus layout identity and saved coordinates.

## Minimal card

```yaml
type: custom:wiser-zigbee-card
hub: your_hub_name
```

Select the hub in the editor to obtain its exact name. The editor displays the first discovered hub when no hub is configured; explicitly selecting a hub makes the intended network clear.

## Options

Defaults below apply to a new card without saved browser preferences.

| Option | Default | Meaning |
| --- | --- | --- |
| `type` | Required | `custom:wiser-zigbee-card` |
| `hub` | Select in editor | Wiser hub name; one hub per card |
| `name` | Translated “Zigbee network” | Custom title; `""` hides the title |
| `theme_mode` | `auto` | `auto` follows Home Assistant; `dark` or `light` overrides the map card’s appearance |
| `auto_update` | `true` | Refresh when the integration sends a Wiser update event |
| `orientation` | `vertical` | `vertical`, `horizontal` or `pie` |
| `group_by` | `none` | `none` or `area` |
| `map_height` | Auto | Omit or use `null` for Auto; a number from 100 to 2000 sets map height in pixels |
| `map_only` | `false` | Hide title, counts and expandable sections; retain map and toolbar |
| `show_device_list` | `true` | Show the expandable devices and connections section in detailed view |
| `show_home_assistant` | `false` | Show Home Assistant above the Wiser hub with a link coloured from the hub's reported Wi-Fi quality |
| `show_labels` | `false` | Show compact link labels |
| `link_status` | `links` | Colour `links`, `icons`, `both` or `none` using reported signal categories |
| `layout_id` | Unset | Unique identity for otherwise identical cards on the same dashboard |
| `layout_data` | Unset | Saved node coordinates; generate using Copy or Save layout |
| `layout_view` | Unset | Saved map centre (`position.x`, `position.y`) and positive zoom `scale`; generate using Copy or Save layout |

The editor's **Show detailed view** switch is the inverse of `map_only`. It is not a separate YAML option. Explicit `show_labels` and `map_only` values override browser-saved preferences.

**Show Home Assistant connection** adds Home Assistant as the root of the map and connects it to the Wiser hub. Its colour and optional label use the hub's reported Wi-Fi quality; this is a network/Wi-Fi connection, not Zigbee LQI. Tap either endpoint for the hub's available Wi-Fi RSSI, quality, SSID and IP details.

## Theme mode

Choose **Auto**, **Dark**, or **Light** in the card or panel settings, or set `theme_mode: auto`, `dark`, or `light` in YAML. The selected mode applies to the Zigbee map card. The sidebar header and panel settings dialog keep Home Assistant’s theme. Copy/Paste includes the selected mode.

Panel maps use the available width and height automatically. **Map height** is only available in dashboard card settings. See [Sidebar panel](https://github.com/andyblac/wiser-zigbee-card/wiki/Sidebar-panel).

## Detailed network grouped by area

```yaml
type: custom:wiser-zigbee-card
hub: your_hub_name
name: Wiser downstairs
orientation: vertical
group_by: area
auto_update: true
show_labels: true
link_status: both
show_device_list: true
map_height: 500
```

## Compact map

```yaml
type: custom:wiser-zigbee-card
hub: your_hub_name
map_only: true
orientation: pie
map_height: 340
link_status: links
```

For an automatically sized Sections card, omit `map_height` and set the card's rows using Home Assistant's Layout settings.

## Two cards for the same hub

Give otherwise identical cards different `layout_id` values, such as `overview` and `room-detail`. Browser layouts are scoped by dashboard path, hub, card name, layout identity, orientation and grouping.

The magnifier is a toolbar-only control. Its enabled state is temporary and is not a YAML/editor setting or part of saved or copied layouts. The browser still remembers lens size and magnification.

## Legacy configuration

Use `orientation` and `group_by` in current configurations. Legacy `layout_orientation` and `layout_group_by` guards are accepted on input but removed on save; incompatible guarded coordinates are discarded. The removed `show_layout_export` and `magnifier` settings are also stripped on save. Incompatible legacy layout guards clear both coordinates and the saved viewport. Use the toolbar's **Copy** action for layout YAML.

`layout_seed` and `log_seed` remain in the TypeScript interface but are not read by the current card implementation. They are not needed in new configurations.
