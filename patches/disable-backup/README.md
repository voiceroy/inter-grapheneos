# Disable backup

Turns the SettingsProvider backup default off and clears the transport.

GrapheneOS sets both of these in `frameworks/base/packages/SettingsProvider/res/values/defaults.xml`:

- `def_backup_enabled` = `true`
- `def_backup_transport` = `com.stevesoltys.seedvault.transport.ConfigurableBackupTransport`

Commenting `PRODUCT_PACKAGES += Seedvault` out of the image does not change those defaults. Settings still tries to use a transport that is not installed.

This patch sets `def_backup_enabled` to `false` and clears `def_backup_transport`. It is applied by `apply_to_tree.sh` when `--disable-seedvault` is set. Run it on its own with:

```bash
./patches/disable-backup/apply.sh /path/to/grapheneos-source
```
