# Installation

## Requirements

- InvenTree 1.7.0 or later, with plugins enabled. In Docker that means `INVENTREE_PLUGINS_ENABLED=True` in the container environment.
- Python 3.11 or later (whatever your InvenTree runs).
- No Node.js. The frontend bundle is prebuilt into the package (`inventree_scan_import/static`).

Package name: `inventree-scan-import`. Python module: `inventree_scan_import`. Plugin slug: `scan-import`.

The package is installed from the git repository.

## Option A: the InvenTree plugin manager

1. Sign in as a superuser. Open **Admin Center > Plugins** and click **Install Plugin** above the plugin table.
2. Fill in:

   | Field | Value |
   |---|---|
   | Package Name | `inventree-scan-import` |
   | Source URL | `git+https://github.com/smelting/inventree-scan-import.git` |
   | Version | leave empty |

   The Source URL must start with `git+https://`. A plain `https://` URL is treated as a package index, not a git repository, and the install fails.
3. Tick **Confirm plugin installation** and click **Install**. InvenTree installs the package with pip, records it in `plugins.txt`, reloads plugins and collects the plugin's static files.
4. Keep **Check Plugins on Startup** enabled in **Admin Center > Plugin settings**. In Docker the Python environment is rebuilt on every container start, and this setting reinstalls everything in `plugins.txt`.

The install fails with "plugin installation is disabled" when `INVENTREE_PLUGIN_NOINSTALL` is set, or when plugins are not enabled. Use option B or C then.

## Option B: `plugins.txt` (Docker)

1. Add one line to `plugins.txt` in the InvenTree data directory (the directory that holds `config.yaml`):

   ```text
   inventree-scan-import @ git+https://github.com/smelting/inventree-scan-import.git
   ```

   A built wheel placed in the data directory also works, for example `/path/to/data/inventree_scan_import-<version>-py3-none-any.whl`.
2. Restart the server and worker containers with **Check Plugins on Startup** enabled, or install right away:

   ```bash
   docker compose run --rm inventree-server invoke plugins
   ```

## Option C: pip (bare-metal install)

In the Python environment InvenTree runs in:

```bash
pip install git+https://github.com/smelting/inventree-scan-import.git
```

Then restart the InvenTree server and worker.

## Then, for every option

1. In **Admin Center > Plugin settings**, enable:
   - **Enable URL integration** (`ENABLE_PLUGINS_URL`)
   - **Enable interface integration** (`ENABLE_PLUGINS_INTERFACE`)
2. In **Admin Center > Plugins**, find **Scan & Import** and activate it.
3. Collect the plugin's static files. InvenTree copies them only for plugins that are already active, so a plugin that was installed first and activated afterwards has none yet:

   ```bash
   invoke static
   # in Docker:
   docker compose exec inventree-server invoke static
   ```

   Restarting the server and worker containers does the same while **Check Plugins on Startup** is enabled.
4. Reload the web page. **Scan & Receive** appears in the top navigation bar. The page lives at `/web/plugin/scan-import/receive`.

Next: [[DigiKey API Setup]].

## Pinning a version

To pin a version instead of tracking `main`, append a tag or commit hash to the URL:

```text
git+https://github.com/smelting/inventree-scan-import.git@<tag-or-commit>
```

## Upgrading

Reinstall with the same URL (or a newer tag), then run `invoke static` and restart. If the page does not load its script after an upgrade, `invoke static` is almost always the fix.

## Troubleshooting the install

| Symptom | Cause and fix |
|---|---|
| "Failed to load module: .../static/plugins/scan-import/ReceivePage.js" | Static files were not collected. Run `invoke static`. |
| No **Scan & Receive** item in the navigation bar | URL or interface integration is off, or the plugin is not active. |
| "plugin installation is disabled" | `INVENTREE_PLUGIN_NOINSTALL` is set, or plugins are not enabled. Use `plugins.txt`. |
| The plugin disappears after a container restart | **Check Plugins on Startup** is off, so `plugins.txt` was not reinstalled. |
