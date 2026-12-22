<p align="center">
  <img src="imagens/banner.png" alt="NetShell Topology: network topology diagrams from CDP/LLDP and show outputs, on Windows" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/vicentenetwork-sys/NetShell-Topology-releases?label=version&color=0078d4&labelColor=202020" alt="Version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-202020?labelColor=1c1c1c" alt="Windows 10 and 11 (x64)">
  <img src="https://img.shields.io/badge/CDP%20%C2%B7%20LLDP%20%C2%B7%20Cisco-202020?labelColor=1c1c1c" alt="CDP, LLDP and Cisco outputs">
  <img src="https://img.shields.io/badge/export-Visio%20%C2%B7%20PDF-0078d4?labelColor=1c1c1c" alt="Exports Visio and PDF">
  <img src="https://img.shields.io/badge/portable-no%20install-202020?labelColor=1c1c1c" alt="Portable, no install">
  <img src="https://img.shields.io/badge/interface-English-202020?labelColor=1c1c1c" alt="Interface: English">
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Download the latest version</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#security-and-updates">Security</a>
</p>

**NetShell Topology** draws the topology of a network site for **network engineers** on Windows. Paste or drop the
CDP/LLDP and show-command outputs of the devices, add the device baseline (CSV or XLSX), and the app lays out the
drawing on its own: routers and firewalls on top, the core, the L3 and L2 buses, the access switches as a tree, with
port tags at both ends of every cable. Edit it by hand, keep every drawing version, and export **Visio (.vsdx) and PDF
in one click, with the included Visio stencils or your own**.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🧭 Automatic</h3>
      Reads CDP and LLDP neighbors, interfaces, port-channels, VLANs and HSRP/VRRP from Cisco IOS, IOS-XE, NX-OS and ASA, HPE ProCurve / ArubaOS-Switch, Aruba AOS-CX, H3C / HPE Comware / 3Com, Huawei, Juniper, FortiGate, FortiSwitch, Palo Alto, A10 and F5 BIG-IP outputs, and lays out the whole site.
    </td>
    <td width="33%" valign="top">
      <h3>📐 Your look</h3>
      The drawing uses the masters of the included Visio stencils, or of your own, on screen, in the PDF and in Visio. Card pictures, cable masters and model rules are yours to choose.
    </td>
    <td width="33%" valign="top">
      <h3>🔒 Yours</h3>
      Runs on your PC, with no cloud and no account. Projects stay in your folders; your own stencils and icons stay with you.
    </td>
  </tr>
</table>

## Features

| Feature | What it does |
|---|---|
| 📥 **Import outputs** | Paste text or drop files with Cisco (IOS, IOS-XE, NX-OS, ASA), HPE ProCurve / ArubaOS-Switch, Aruba AOS-CX, H3C / HPE Comware / 3Com, Huawei, Juniper, FortiGate, FortiSwitch, Palo Alto, A10 and F5 BIG-IP outputs, including NetShell Bulk Execution exports. A Commands window lists what to collect. |
| 📋 **Baseline** | The device list from a CSV or XLSX (NSD layout included) fills names, IPs, models, serials, CPD and department. |
| 🗺️ **Automatic layout** | Layered drawing with L3 and L2 buses, access switches as a tree under their parent, port tags as pills in the cable colour, port-channel rings, dashed redundant links and dotted wireless links. |
| ✏️ **Edit by hand** | Drag cards (their lines follow), lines and circuit boxes, and lock them so Re-layout keeps them; lines with right angles, straight (Shift: steps of 45°) or curved, one or several at once; line labels horizontal or vertical; add or remove devices, links and notes, draw rectangles, ellipses, lines and arrows, Undo/Redo, Tidy lines, rulers and guides as in Visio. Your edits win over new imports. |
| 🔎 **Find** | Ctrl+F finds a device by name, IP, model or serial, centres it and outlines it in orange. |
| 🧾 **Inventory and Links** | Every device with its ports (up and free), port-channels and VLANs; every link with ports, speed and media, editable. Export to Excel, change the inventory there and bring it back with a preview. |
| 🏭 **Industrial rings** | Cisco REP segments drawn as a numbered ring, with the blocked port and any failure marked. |
| 🔁 **Redundancy and departments** | HSRP/VRRP, VSX, MCLAG and firewall HA frames, CPD frames and department bands with a legend. |
| 🏢 **CPDs and DMZ** | A site with two or more CPDs: each one on its side with its own buses, and the cables between them. DMZ switches between the routers and the firewalls. |
| 🚦 **Link alerts** | Warns when the two ends of a cable disagree on speed, duplex or port-channel, or when only one end announces it. |
| 🔗 **Same device** | Joins two records of one device, such as the baseline's and a neighbor's, and can separate them again. |
| ✅ **Collection** | What was read from each device and what is missing, with the missing commands ready to copy, and the date of each device's outputs, with a warning for old ones. |
| 🔐 **Password check** | Finds passwords, communities and keys in the outputs and takes them out before they go into the project. |
| 🛟 **Recovery copy** | Keeps a copy of unsaved work and offers it back if the app or the PC stops. |
| 🧽 **Sanitize outputs** | Takes names, addresses, serials and passwords out of command outputs before you send them to someone. |
| 🧩 **Stencil and icons** | Five Visio stencils included; add your own .vssx, pick each card's picture, add rules by model, import icons from a PowerPoint deck. |
| 📤 **Visio and PDF** | Save writes the project, the .vsdx and the PDF of the current drawing version; Save new version never overwrites. The cards can carry the device data (IP, model, serial) as Shape Data. Footer with object labels, L3 VLANs and the revision history. |
| 🕓 **Versions** | Every drawing version (v1.0, v1.1…) is kept with its project, Visio and PDF. Compare two versions: what is new, removed or changed. |
| 📡 **Radio and dark fiber** | Point-to-point radios with a dish and an IP on each side, and spare fibers with their place on the patch panel. |
| 🔀 **Several brands** | Choose links from CDP and LLDP, LLDP first or LLDP only, so CDP passing through another brand's switch draws no false link. |
| 📑 **Pages** | Split a big site into pages, by CPD, by department or with the devices you choose. A cable that leaves the page ends in a tag that takes you to the other one, also in the Visio, PDF and draw.io files. |
| 🎨 **Appearance** | NetShell's ribbon look, light and dark themes (System follows Windows); the drawing page stays white. |
| 📖 **User Guide** | Built in: Documentation (F1). |

## Install

### 🎒 Portable (no installation)

1. Open the [latest version](../../releases/latest) and download `NetShellTopology-<version>-win-x64.zip`. Open the
   file's **Properties** and check **Unblock**.
2. Extract it to a folder of your own (Documents, another drive or a USB stick) and run `NetShellTopology.exe` inside
   `NetShell Topology`.
3. Your settings, stencil choices and icons are in `%APPDATA%\NetShell Topology`; your projects are in the projects
   folder you choose (by default `Documents\Topologies`).

> Windows 10 or 11, 64-bit. Visio is not needed to export: the .vsdx is written by the app. The program is not
> code-signed yet. If Windows shows "Windows protected your PC", click **More info › Run anyway**.

## Security and updates

- **Automatic updates:** NetShell Topology checks this page when it opens and once a day (and in **About › Check for
  updates**). **Update now** downloads the new zip, checks its **SHA-256** (GitHub's digest and `SHA256SUMS.txt`),
  closes, replaces its files in the same folder and opens again. If the new version does not start, the previous one
  is put back by itself. Your projects, settings, stencils and icons are never touched. The check can be turned off.
- **Nothing leaves your PC:** the update check only asks GitHub for the latest release. The app has no telemetry and
  no account.
- **Manual check:** every version has a `SHA256SUMS.txt` with the SHA-256 of its files. See [all versions](../../releases).
