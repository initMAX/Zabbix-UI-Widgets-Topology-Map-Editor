<div align="center">

<h1>mapMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>Draw your network on the dashboard, and let it show you the problems.</strong><br>
Zabbix maps live on their own page and are edited on another one. This widget puts the canvas inside the dashboard: drag hosts onto it, connect them, arrange them in layers, and save it with the rest of the board.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.5.2">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/free.svg" alt="FREE AGPLv3">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/mapmax/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/03-overview.png" width="880" alt="mapMAX on a Zabbix dashboard">

</div>

---

## Why mapMAX

A Zabbix map answers "what is connected to what". Getting one built means leaving the dashboard, opening the map editor, saving, going back and refreshing - and the picture then sits on a page of its own, next to the boards people actually watch.

**mapMAX** is the canvas, on the dashboard. Search for a host in the sidebar, drop it on the grid, draw the link, and press Save changes with everything else. The drawing is stored in the dashboard itself, so it travels with export, import and permissions like any other widget.

## What you can build

<table>
<tr>
<td width="50%" valign="top">

**Site and rack diagrams**
Hosts and groups dragged from the sidebar, arranged over a floor plan or a rack photo imported as PNG or PDF.

</td>
<td width="50%" valign="top">

**Layered network views**
Named layers with their own defaults and visibility - physical on one, logical on another, toggled while you look.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Annotated schematics**
Nodes, lines, text, comments and nine shapes, each with its own colours, border and label.

</td>
<td width="50%" valign="top">

**Reusable layouts**
Layer templates plus JSON export and import, so a standard site diagram is drawn once.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Live topology** &nbsp;<sub>PRO</sub>
Connections between any two objects, with labels, bend points and bridged crossings.

</td>
<td width="50%" valign="top">

**A board that alarms** &nbsp;<sub>PRO</sub>
Problem badges coloured by severity, trigger lists per element and maintenance state on the map.

</td>
</tr>
</table>

Canvas text can show live values using native Zabbix expression macros, for example `{?last(/Core switch/net.if.in[eth0])}`. Values follow the viewer’s item permissions and refresh without resetting the map. PRO also supports these expressions in connection labels, including aggregated links.

## Examples

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/01-regional.png" alt="Three sites with redundant links"><br><small><b>Regional network</b> · Follow 36 connections between 31 devices. Dashed lines mark backup links. Traffic values are illustrative.</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/02-compact.png" alt="Regional network with the toolbar hidden"><br><small><b>Compact view</b> · Hide the toolbar and use the arrow in the upper left to bring it back.</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/04-map.png" alt="Map editor"><br><small><b>Map editor</b> - Drag a monitored host from the sidebar to the canvas or reposition an existing device.</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/05-discovery.png" alt="Network discovery"><br><small><b>Network discovery</b> - Select a host group, choose LLDP or CDP neighbours and optionally include RX and TX on the links.</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/06-picker.png" alt="Switch selection"><br><small><b>Select switches</b> · Choose monitored switches with SNMP interfaces in the selected host group.</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/07-confirm.png" alt="Confirm template assignment"><br><small><b>Check the selection</b> · Review the switches and optionally request an immediate check.</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/08-traffic.png" alt="Live traffic"><br><small><b>Live traffic</b> - Each link shows the port pair and both traffic directions measured on the named switch. This example uses simulated measurements.</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/09-style.png" alt="Layer defaults"><br><small><b>Layer defaults</b> - Choose a layer and set defaults for its icons, shapes, connections and problem indicators.</small></td>
</tr>
</table>

## Configuration

Choose the map, name and refresh interval in the widget form. In dashboard edit mode, use the sidebar to add hosts or groups. In PRO, the layers panel controls which parts of the map are visible.

<p align="center"><img src="./.readme/screen/10-settings.png" width="440" alt="Widget settings in Zabbix"></p>

### Access to local Zabbix data

Both editions use the current Zabbix frontend session. You can search for hosts and groups and view permitted data with external API access disabled for your role. No API token is needed. A shared dashboard does not grant access to the hosts or metrics shown on it.

In PRO, saving host descriptions requires host configuration access and write permission on that host. Running a script requires the script execution permission and a script available to you on that host. Importing new icons and extending description slots on templates require the corresponding Super admin permissions.

### Map controls

Use the mouse wheel over the map to zoom. In dashboard edit mode, hold **Ctrl** while scrolling so you can still scroll the dashboard. On Safari, pinch over the canvas to zoom around the pointer. The reset button restores the viewport. In edit mode, use an element’s padlock to keep it in place. Press **Enter** or **Space** on a focused padlock to toggle it.

### PRO editor

Choose **Fit map to window** next to **+** to center the visible layers, labels and links in the available space. This works in view and edit mode and leaves the saved view unchanged. To resize a host label independently of its icon, right-click the host in edit mode and choose **Appearance → Text formatting → Font size**.

Turn on **Keep labels readable when zooming out** next to **Fit map to window** to enlarge icon labels as you zoom out. The available space between devices limits the adjustment. Your browser remembers the setting for this widget. Other viewers keep their own preference.

In view mode, select the **star** to remember your zoom and map position for this widget and account in the current browser. With **Fit map to window** selected, the map adapts to the available space. Deselect the star to use the dashboard default next time. Use the **chevron** to hide or restore the toolbar. This choice is remembered independently. Editing always shows the tools and leaves your personal view unchanged.

For precise zoom, enter a percentage from 1 to 300 and press **Enter**. Press **Esc** to cancel or double-click the percentage to reset to 100%. Hover over a question mark in **Style** or **Generate network topology** for help. Click it to keep the explanation open while you read. **Esc** closes the explanation without changing the setting.

Use **Layers** to choose what is visible. Open **Style** to change defaults for the active layer. Expand one section to inspect its controls or turn its switch on to apply them. Save changes on the dashboard to keep the settings. Use the magnifier to locate an element by name or address.

To try the editor without monitored devices, open an empty PRO widget in dashboard edit mode. Choose **Generate → Load example map**. The seven nodes and six links are editable examples. They use no live host IDs or metrics. Save the dashboard to keep the drawing. Existing maps are preserved.

For automatic layout, open the widget actions in dashboard edit mode and choose **Generate**. Choose Zabbix infrastructure or network topology. Narrow the scope to a host group before selecting a data source. With no group selected, the network generator considers all monitored hosts visible to you. Expand **Options** for layout, matching rules and exclusions. Discovery uses existing monitoring data and the current user's permissions.

### Discover neighbours and show traffic in PRO

1. Open **Generate → Generate network topology**. If Zabbix already collects compatible LLDP or CDP items, skip to step 3. Otherwise choose **Install template** or **Download YAML**. Both use the export selected by the Zabbix frontend. Install only one.
   - **Zabbix 6.0, 6.2 and 6.4** use the 6.0 export. Native SNMP `discovery[]` rules find LLDP and CDP neighbours hourly. Zabbix then reads individual port and neighbour OIDs every five minutes by default. No `walk[]` item is required.
   - **Zabbix 7.0, 7.2, 7.4 and 8.0** use the 7.0 export. Four SNMP `walk[]` items supply the dependent rules and items, including neighbour counts.
   - For a manual import, open **Configuration → Templates** on 6.0/6.2 or **Data collection → Templates** on 6.4 and later. Choose **Import** and select the downloaded YAML. Both exports have the same template UUID and item keys for matching links. Upgrading Zabbix does not replace an installed template.
2. **Install template** creates **initMAX Network topology by SNMP** in **Templates/initMAX**. This requires an administrator with access to Templates and write permission for the group. A super administrator can create the group during installation. A matching UUID or current or previous name prevents another import. Installing the widget alone leaves templates and hosts unchanged.
   - Choose **Link template** or continue in the wizard after installation. Select a host group and up to 50 monitored switches with an SNMP interface and write access. Check the names and confirm. Existing links are preserved. Closing the wizard before confirmation leaves the installed template available without changing hosts.
   - Enable LLDP or CDP on the devices and allow SNMP access to the neighbour tables. **Execute now** requests the two discovery rules or the four master items per switch according to the installed template and your permissions. Leave the generator open. After 90 seconds it checks newly linked switches for missing neighbour data and requests a retry where needed. If discovery started late, dependent items may need one more sample after another 90 seconds. Direct SNMP items still follow their own polling interval.
   - The counter reports accepted requests. Use **Refresh sources** and check neighbour and port names under **Latest data**. To repeat a check, select linked devices in **Link template** and choose **Execute now**.
3. Choose a host group and **LLDP / CDP neighbour items**. To add measured rates, select **Show RX and TX on links**. The option starts off. It needs a monitored, supported pair of numeric `net.if.in[...]` and `net.if.out[...]` items for the same interface with matching rate units. The neighbour template supplies topology data only. Keep your interface monitoring template linked as well.
4. Choose **Generate** and save the dashboard. The label names the device whose port receives (RX) and sends (TX) the traffic. Zabbix refreshes values under each viewer's permissions. If neither endpoint has a unique pair of items, the link keeps its port names. To see separate rates for parallel links, enable **One link per port pair**.
5. Run the generator again after topology changes. It updates generated links and retains manually drawn connections. Refreshing the widget updates readings without generating a new map.

### Export, import and transfer

In PRO open **Actions → File** and in FREE open **Actions → Extended actions** to export the drawing as **JSON**, an **XLSX** inventory or **SVG** for Visio. JSON is the format for restoring the map; XLSX and SVG are exports. **Print to PDF (All)** prints the whole canvas, optionally including trigger details. Switch the dashboard to **Edit** mode before importing JSON. The layers panel also has a separate JSON export/import for named layers and their defaults. PNG and PDF files can be placed on the canvas as background drawings.

For transfer between Zabbix instances, export JSON from the source, import it into the target and check the host/group references and expression host names before saving. Host IDs are local to each instance: a missing host or an ID with a different name becomes a plain node, keeping its position and connections. Rebind it to the target host to restore monitoring. Icons can be matched by name or included in the backup; creating missing Zabbix icons requires Super admin permissions.

## Install

Both **FREE** and **PRO** ship as **GPG-signed `deb` / `rpm` packages** for native installations and **RSA-signed Alpine `apk` packages** for Docker frontends, from the initMAX repository. Use `apt` / `dnf` / `zypper` for native installation and updates. Same flow for both editions; PRO just adds your personal repo token.

Running the Zabbix frontend in Docker? The **Docker** tab of the Portal installer prepares the Dockerfile block and build command for your edition. Alpine APK is the recommended method; DEB/RPM are also available for matching base images, or use a manual ZIP installation in a persistent volume. For package updates, rebuild your frontend image and recreate the container.

### Easiest way - the guided installer on the Portal

Open the product page, pick your **OS** and **edition**, and copy the ready-made command. FREE is fully public (no login); PRO fills in your token once you sign in. There's a feedback box right there too.

<div align="center">
<a href="https://portal.initmax.com/catalog/zabbix-mapmax#how-to-install"><img src="./.readme/screen/portal-installer.png" width="100%" alt="Guided installer on the initMAX Portal - click to open"></a>
</div>

<p align="center"><a href="https://portal.initmax.com/catalog/zabbix-mapmax#how-to-install"><strong>→ Open the installer on the Portal</strong></a></p>

**Already using Topology Map Editor?** Back up the Zabbix database and module directory first. Keep the module enabled. The package is now called `zabbix-module-mapmax`. The Zabbix module ID stays the same, so existing dashboards keep their maps and custom widget titles.

- **Debian and RPM systems** - Refresh your repository indexes and allow updates that install dependencies. On PRO frontends, check that the PRO repository is enabled before updating. Debian keeps an empty compatibility package that you can remove after verifying the upgrade.
- **Alpine and Docker** - Use the new package name from the Portal in your Dockerfile and rebuild your image. Existing Alpine installations can also upgrade using the previous name.
- **Manual ZIP installations** - Replace the contents of the existing module directory with the matching build. Update every frontend in an HA cluster during the same maintenance window.

Prefer a plain archive? Every release also ships as a **ZIP** - FREE [straight from the repo](https://repo.initmax.com/zabbix/free/zip/mapmax/), PRO with your repo token - handy for offline or manual installs.

The module is enabled automatically during the package installation - verify it in **Administration → General → Modules**. Done.

## FREE vs PRO

The FREE edition is a real editor: place, arrange, layer, save, reload and edit. The build includes the additional editor tools and their assets only in PRO.

| Feature | FREE | PRO |
| ---------------------------------------------------------- | :----: | :----: |
| Draw a topology straight on the dashboard - hosts, groups, nodes, shapes, text, comments | ✅ | ✅ |
| Named layers with per-layer visibility, defaults and Z-order | ✅ | ✅ |
| Pan, zoom and a resettable viewport | ✅ | ✅ |
| Host and host-group search, and a tag filter, in the sidebar | ✅ | ✅ |
| PNG / PDF images placed, moved, rotated and locked on the canvas | ✅ | ✅ |
| Live Zabbix expression values in canvas text | ✅ | ✅ |
| Bind the editor to a Zabbix map | ✅ | ✅ |
| Layer templates, export and import | ✅ | ✅ |
| One package for Zabbix 6.0 - 8.0 | ✅ | ✅ |
| Localised into all Zabbix display languages | ✅ | ✅ |
| High availability ready | ✅ | ✅ |
| **Problem badges on elements, coloured by severity** | ❌ | ✅ |
| **Severity filter and a custom severity palette** | ❌ | ✅ |
| **Trigger lists per element, connection and shape** | ❌ | ✅ |
| **Maintenance state shown on the map, with problems optionally hidden** | ❌ | ✅ |
| **Connections between any two map objects, with labels** | ❌ | ✅ |
| **Live Zabbix expression values in connection labels** | ❌ | ✅ |
| **Line style, width, colour and transparency** | ❌ | ✅ |
| **Bend points, polylines and bridged crossings** | ❌ | ✅ |
| **Parallel connections aggregated into one line** | ❌ | ✅ |
| **Layer styles, icon library, thresholds and dashboards** | ❌ | ✅ |
| **Find hosts, focus a path and fit the map** | ❌ | ✅ |
| **Personal zoom, map position and collapsible toolbar** | ❌ | ✅ |
| **Quick connect, junctions, curved and orthogonal routes** | ❌ | ✅ |
| **Bind values, colour thresholds and show hosts inside shapes** | ❌ | ✅ |
| **Generate Zabbix infrastructure and network topologies** | ❌ | ✅ |
| **LLDP and CDP neighbour discovery with optional RX and TX on links** | ❌ | ✅ |
| Licence | AGPLv3 | [Commercial](./LICENSE-PRO.md) |

## Requirements

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| **Zabbix**   | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 - one package covers all |
| **PHP**      | 7.4 or newer                                                 |
| **OS**       | Debian/Ubuntu · RHEL/Rocky/Alma/Oracle/Amazon · SUSE; Alpine APK for Docker frontends |
| **Editions** | FREE (public repo) · PRO (token-gated repo)                  |
| **Background images** | PNG and PDF (first page, converted to PNG in the browser), up to 6 MiB and within PHP's `upload_max_filesize` / `post_max_size`. Stored in the Zabbix database as background images (`images` table), so nothing on the frontend disk needs to be writable. Backgrounds uploaded by an older release are moved into the database automatically the first time the widget is shown |
| **Languages** | All 27 Zabbix display languages - the widget follows each user's own language setting |
| **High availability** | Ready. The drawing is stored in the Zabbix database as widget fields and its background images as Zabbix images; there is no server-side component and no local state, so install it on every frontend node of an HA cluster and any node can serve it |

### One package, every supported version

Zabbix 6.0 and 6.2 accept only version 1 of the module manifest and 6.4 and newer only version 2, so the package carries both module trees and the installer deploys the one your frontend can load. The markup, the client, the stylesheet and the stored field names are the same code either way, so a topology drawn on 6.0 opens unchanged after an upgrade to 8.0, and the configuration dialog offers the same field, with the same label, in the same place on all seven supported versions.

Two limits of the older frontends are worth knowing before you install. Neither is a knob that does nothing - the widget simply behaves within what the frontend allows:

- **Map storage follows the local Zabbix schema.** Elements, connections and layers each use up to 1,024 numbered widget fields. The editor uses the dashboard API character limit and also caps each part at 65,535 UTF-8 bytes. Older maps load with their original boundaries and are repacked on save. Request size limits still apply.
- **The Map picker is a "Select" popup on 6.2**, not the type-ahead multiselect the other versions draw, because Zabbix 6.2 has no map multiselect field. It picks the same maps and stores the same value.

## Support &amp; links

- [Installation and setup](https://www.initmax.com/wiki/mapmax/) and [mapMAX product page](https://www.initmax.com/product/mapmax/)
- **Give us feedback** - open the widget settings and follow the link below the Map field. The Portal selects mapMAX for you.
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **Source code (FREE, AGPLv3)** - included in every package and published as a [source archive](https://repo.initmax.com/zabbix/free/zip/mapmax/) on repo.initmax.com
- **[support@initmax.com](mailto:support@initmax.com)**

---

<div align="center">
<sub>FREE: <a href="https://www.gnu.org/licenses/agpl-3.0.html">AGPLv3</a> &nbsp;·&nbsp; PRO: <a href="./LICENSE-PRO.md">commercial</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
