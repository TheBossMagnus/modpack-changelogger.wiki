# Customizing Changelog Appearance

You have the flexibility to tailor the appearance of the generated changelog using a JSON configuration file. Follow these steps to create and customize the configuration:

## How to Create a Config File

1. Run the following command to generate a new configuration file in the script directory:

    ```bash
    MrpackChangelogger -c new
    ```

    This will create a new configuration file that you can modify according to your preferences.

2. Open the generated config file in a text editor to customize the options.

## Config Options

The default configuration looks like this:

```python
DEFAULT_CONFIG = {
    'check': {
        'added_mods': True,
        'removed_mods': True,
        'updated_mods': True,
        'loader': True,
        'mc_version': False
    },
    'format': {
        'style': 'bullet',
        'header':{
            'header': True,
            'size': 2,
            'Name': 'Auto',
            'Show Old version': False,
            'Show New version': True
        }
    }
}
```

### check

This section defines what changes should be checked.

- `added_mods`: A boolean value. If `true`, the program will check for added mods. Default is `true`.
- `removed_mods`: A boolean value. If `true`, the program will check for removed mods. Default is `true`.
- `updated_mods`: A boolean value. If `true`, the program will check for updated mods. Default is `true`.
- `loader`: A boolean value. If `true`, the program will check for changes in the mod loader. Default is `true`.
- `mc_version`: A boolean value. If `true`, the program will check for changes in the Minecraft version. Default is `false`.

### format

This section defines the format of the output.

- `style`: A string value. Defines the style of the output. Currently, only 'bullet' style is supported. Default is 'bullet'.
- `header`: A dictionary that defines the format of the header.
  - `header`: A boolean value. If `true`, a header will be included in the output. Default is `true`.
  - `size`: An integer value. Defines the size of the header. Default is `2`.
  - `Name`: A string value. Defines the name of the modpack. If set to 'Auto', the name will be automatically detected. Default is 'Auto'.
  - `Show Old version`: A boolean value. If `true`, the old version of the modpack will be included in the header. Default is `false`.
  - `Show New version`: A boolean value. If `true`, the new version of the modpack will be included in the header. Default is `true`.

### Applying Config Options

After customizing the configuration file, run the following command to generate the changelog using your specified options:

```bash
MrpackChangelogger -c path/to/config [other args]
```