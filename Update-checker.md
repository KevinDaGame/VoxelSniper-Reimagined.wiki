## VoxelSniper Reimagined Update Checker

Starting from version 8.6.0, VoxelSniper Reimagined includes an update checker that alerts players with the proper permissions when new plugin updates are available.

By default, the update checker is enabled. To disable it, you need to find the `config.yml` file and locate the following line:

```yaml
update-checker-enabled: true
```
Change the value to false to disable the update checker. If the line is not present in the file, you can manually add it to the configuration file.