# Razer Synapse Access

An NVDA add-on that improves access to Razer Synapse 4. Synapse is an Electron application, and many controls have missing or incorrect accessible names.

## Features

- Starts Synapse in focus mode and switches automatically to focus mode on sliders.
- Adds names to common unlabeled controls and lets you create your own names.
- Navigates controls that cannot be reached with Tab.
- Changes Synapse sliders and spin buttons with keyboard commands.
- Reads Razer device battery status from Synapse's tray log.
- Saves control inventories and battery diagnostics to Documents\RazerSynapseAccess.

Requires NVDA 2026.1 or later and Razer Synapse 4.

## Documentation

- [English](doc/en/readme.md)
- [Bulgarian](doc/bg/readme.md)
- [Turkish](doc/tr/readme.md)

The battery feature reads Synapse's local log; it does not communicate directly with devices. The log format is unofficial and may change with Synapse updates.
