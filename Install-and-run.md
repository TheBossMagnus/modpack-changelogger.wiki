# Running Modpack-Changelogger
## PIP package
>  Ensure that Python 3.10+ and pip are installed.
1. Install the package 
```bash
pip install modpack-changelogger 
```


> ## You can also run ModpackChangelogger in your Python script!
 ```python
# Import the main functionality
from modpack_changelogger import generate_changelog
# Example usage
generate_changelog("path/to/old_pack", "path/to/new_pack", "path/to/config.json", "output.md")
 ```


## Portable windows exe
> [!TIP]
> Python is not required for running this, it is fully portable.


1. On GitHub, Navigate to the [latest release](https://github.com/TheBossMagnus/Modpack-Changelogger/releases/latest).
>  [!IMPORTANT]
> False dections form antivirus, expecially windows defender, software is common. 
>See [The issue](https://github.com/TheBossMagnus/modpack-changelogger/issues).

2. Download the Windows exe from the release tab.

3. Open PowerShell or Command Prompt.

4. Change the directory to where the downloaded file is located.

    ```powershell
    cd path\to\downloaded\file
    ```

5. Execute the program.

    ```powershell
    .\ModpackChangelogger.exe [args]
    ```

