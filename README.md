# Mycelium-Templates

Example Grasshopper definitions for the [Mycelium](https://github.com/SustainableUrbanSystemsLab/Mycelium) plugin.

The **Mycelium Templates** component syncs this repository automatically — click **Select Template** on the canvas to browse and insert any file below.

## Branches

One branch per plugin release, matching the version in the plugin's `manifest.yml` exactly (e.g. `0.1.0.0`). The `main` branch tracks the current development version.

## Templates

| File | Description |
|---|---|
| [`Massing/quick_start.ghx`](Massing/quick_start.ghx) | Minimal Massing Generator setup: boundary, building configs, and metrics wired up. |
| [`Massing/dataset_export.ghx`](Massing/dataset_export.ghx) | Dataset-ready massing setup with morphology metrics and the versioned JSON case manifest wired to panels. Right-click the manifest panel and use **Stream Contents** to write one sidecar file per case. |
