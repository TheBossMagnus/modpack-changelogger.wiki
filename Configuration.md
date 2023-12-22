## Customizing Changelog Appearance

You have the flexibility to tailor the appearance of the generated changelog using a JSON configuration file. Follow these steps to create and customize the configuration:

### How to Create a Config File

1. Run the following command to generate a new configuration file in the script directory:

    ```bash
    MrpackChangelogger -c new
    ```

    This will create a new configuration file that you can modify according to your preferences.

2. Open the generated config file in a text editor to customize the options.

### Config Options

The default configuration looks like this:

```json
{
    "check": {
        "added_mods": true,
        "removed_mods": true,
        "updated_mods": true,
        "loader": true,
        "mc_version": false
    },
    "format": {
        "style": "bullet"
    }
}
```

#### Check Section

- `added_mods`: If set to false, added mods won't be listed in the changelog.
- `removed_mods`: If set to false, removed mods won't be listed in the changelog.
- `updated_mods`: If set to false, updated mods won't be listed in the changelog.
- `loader`: Check if the mod loader has been changed or updated.
- `mc_version`: Check if the Minecraft version has been changed or updated.

#### Format Section

- `style`: Choose between four different styles:
  - **bullet:**
    ```markdown
    ### Added:
    - Added_Mod 1
    - Added_Mod 2
    ### Removed:
    - Removed_Mod
    ### Updated:
    - Updated_Mod 
    ```
  - **comma:**
    ```markdown
    - **Added:** Added_Mod_1, Added_Mod_2
    - **Removed:** Removed_Mod
    - **Updated:** Updated_Mod
    ```
  - **ind_bullet:**
    ```markdown
    ## Changes:
    * Added Added_mod_1
    * Added Added_mod_2
    * Removed Removed_mod
    * Updated Updated_mod
    ```
  - **ind_comma:**
    ```markdown
    **Changes:** Added Added_Mod_1, Added Added_Mod_2, Updated Updated_Mod, Removed Removed_Mod_1
    ```

### Applying Config Options

After customizing the configuration file, run the following command to generate the changelog using your specified options:

```bash
MrpackChangelogger -c path/to/config [other args]
```

Replace `path/to/config` with the path to your customized configuration file, and provide any other necessary arguments.

Feel free to experiment with different configurations to achieve the desired changelog format.