# Running Modpack-Changelogger
## PIP package
> **Note:** Ensure that Python 3.10+ and pip are installed.
1. Install the package 
```bash
pip install modpack-changelogger 
```
2. Run it (you might need to restart the shell)

```bash
modpack-changelogger --old_path path/to/old/pack --new_path path/to/new/pack
```

>[!TIP]
> ## You can also run ModpackChangelogger in your Python script!
 ```python
# Import the main functionality
from modpack_changelogger.main import generate_changelog
# Example usage
generate_changelog("path/to/old_pack", "path/to/new_pack", "path/to/config.json", "output.md")
 ```


## .Py Script

> **Note:** Ensure that Python 3.10+ is installed.

1. Download the .zip or .tar.gz file from the [latest release](https://github.com/TheBossMagnus/Modpack-Changelogger/releases/latest).

2. Extract the archive and open a terminal in the 'src' folder inside it.

3. Install the dependencies with:

    ```bash
    pip install -r requirements.txt
    ```
4. Execute the script.

    ```bash
    python ModpackChangelogger.py [args]
    ```

    **Example:**

    ```bash
    python ModpackChangelogger.py --old_path path/to/old/pack --new_path path/to/new/pack
    ```


### On Windows exe wrapper

1. On GitHub, Navigate to the [latest release](https://github.com/TheBossMagnus/Modpack-Changelogger/releases/latest).

2. Download the Windows build from the release tab.

3. Open PowerShell or Command Prompt.

4. Change the directory to where the downloaded file is located.

    ```powershell
    cd \path\to\downloaded\file
    ```

5. Execute the program.

    ```powershell
    .\ModpackChangelogger.exe [args]
    ```

