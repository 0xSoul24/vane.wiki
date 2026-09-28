## Updating to v1.22.0

v1.22.0 is a large update: vane was rewritten in Kotlin, and all config and data keys were renamed from snake_case to PascalCase/camelCase (e.g. `resource_pack.force` → `ResourcePack.Force`). Your existing files are migrated automatically, but read this section before updating.

### Requirements

- **Paper 26.2** and **Java 25**.
- **[ServiceIO](https://github.com/TheNextLvl-net/service-io)** instead of Vault, if you use `economy` as the region currency provider in vane-regions. Without it, vane falls back to material currency.

### Steps

1. **Back up** your world folders and all `plugins/vane-*` folders (and `plugins/vane-velocity` on your proxy). The migration backs up config and storage files, but not world data.
2. Stop the server and delete the old vane jars from `plugins/`.
3. Copy the new jars from the [release page](https://github.com/0xSoul24/vane/releases/latest) into `plugins/`. `all-plugins.zip` contains all server plugins. `vane-velocity` goes on your Velocity proxy, and `vane-geyser-extension` goes into Geyser's `extensions/` folder.
4. Start the server. Each plugin logs a line like this for every file it migrates:
   ```
   [vane-core] Migrating legacy keys in 'config.yml' (backup: 'config.yml.pre-1.22.bak')
   ```
5. Check the log for errors, then have your players accept the new resource pack when they join. Custom items use a new format, so the old pack no longer works.

### What is migrated

- Every plugin's `config.yml`. All your settings are kept, and the file is rewritten with the new key names.
- Every plugin's `storage.json`: permission groups, vouches, region groups and auth multiplexer mappings.
- Portals and regions stored in your worlds. They are converted when loaded, and saved in the new format the next time they change.
- vane-velocity's `config.toml` on your proxy.

Each migrated `config.yml`, `storage.json` and `config.toml` is first copied to `<file>.pre-1.22.bak` next to it. The migration only runs once; later starts leave the files alone.

Customized `lang-*.yml` files are replaced by the bundled ones, as on every language update. Keep a copy if you edited them and copy your changes over again.

### Going back to an older version

Once the server has saved in the new format, older vane versions cannot read the migrated data. To downgrade, restore the world and `plugins/vane-*` folders from the backup you made in step 1. The `.pre-1.22.bak` files alone are not enough, because portals and regions in world data are not included.

### If you installed v1.22.0 before 08:30 UTC on September 28, 2026

The first v1.22.0 builds did not migrate old files. If you ran one of them on an existing server, restore your world and `plugins/vane-*` folders from a backup before starting the current build. If you started fresh with one of them, updating is safe, but your `WorldRebuild` settings reset to their defaults, because they moved back under `HazardProtection`.

## Updating in general

Updating vane works as follows:

1. Delete current vane jars from `plugins/`
2. Copy new jars from the release page into `plugins/`

Start the server and see if any configuration updates have to be done.
If so, you will receive an error message like the following and the server will shut down again:

![](https://raw.githubusercontent.com/0xSoul24/vane/Kotlin/docs/wiki/config_update_errors.png)

### Updating config files

If you are sure that you haven't edited the config file previously, you can simply delete both the old and the new file,
and a fresh one will be generated automatically. You could also replace the old `config.yml` with the new `config.yml.new`.

On the other hand, if you have edited the config file, or are not sure, you can now open
both files in an editor of your choice, and copy your changes from the old `config.yml` into the new
`config.yml.new`. When you are done, save the file and replace the old `config.yml` with the new `config.yml.new`.

If you have resolved all issues, start your server again.