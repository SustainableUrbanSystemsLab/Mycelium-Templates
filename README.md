<p align="center">
  <img src=".github/logo.png" alt="Mycelium logo" width="140"/>
</p>

# Mycelium-Templates

Example Grasshopper definitions for the [Mycelium](https://github.com/MyceliumGH-Dev/Mycelium)
plugin.

The **Mycelium Templates** component syncs this repository automatically — click **Select
Template** on the canvas to browse and insert any file below. Files are downloaded on
demand and cached under `%AppData%/Mycelium/Templates/GitHub`.

## Branches

One branch per plugin release, matching the version in the plugin's `manifest.yml` exactly
(e.g. `0.1.0.4`). The `main` branch tracks the current development version.

Version branches are created automatically by `template-branch-sync.yml` in the plugin repo
on every push to `pre-release` and `release`. A user whose version has **no** matching
branch falls back to `main`, so `main` has to stay loadable — it is not a scratch branch.

## Layout

One folder per area of the plugin. Folder and file names appear verbatim in the component
menu, so **keep them stable** once a template ships.

| Folder | Contents |
|---|---|
| [`Massing/`](Massing/) | The Massing Generator: parcel in, city block out |
| [`StreetNetwork/`](StreetNetwork/) | One definition per street-network family, plus a batch sweep |
| [`Terrain/`](Terrain/) | Procedural ground from the Terrain Generator |
| [`Trees/`](Trees/) | Vegetation density, sizing, and courtyard placement |
| [`FullWorkflow/`](FullWorkflow/) | Every component on one canvas, end to end |

Each folder's `README.md` lists what it holds and what is still to be authored.

## Templates

| File | Description |
|---|---|
| [`Massing/quick_start.ghx`](Massing/quick_start.ghx) | Minimal Massing Generator setup: boundary, building configs, and metrics wired up. |
| [`Massing/dataset_export.ghx`](Massing/dataset_export.ghx) | Dataset-ready massing setup with morphology metrics and the versioned JSON case manifest wired to panels. Right-click the manifest panel and use **Stream Contents** to write one sidecar file per case. |

## Contributing a template

1. Prefer `.ghx` (XML) over `.gh` (binary) — it diffs, and the integrity checks read it.
2. Save with the plugin version you are targeting installed, so the archived component
   GUIDs and ports match that release.
3. Run the drift check from the plugin repo before committing:

   ```bash
   dotnet run --project tools/TemplateSync.Cli -- --fix
   ```

   It repairs port labels and stale component GUIDs in place. A port **count** mismatch it
   will only report — that one needs the template opened and re-saved in Grasshopper.

`template-integrity.yml` in the plugin repo runs the same checks in CI, weekly and on
component changes.
