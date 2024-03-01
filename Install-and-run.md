Certainly! Here's a revised version with improved wording and clarity while retaining the headers and sections:

# Running Modpack-Changelogger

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
    python ModpackChangelogger.py --old_path path/to/old/version --new_path path/to/new/version
    ```

>[!TIP]
> You can also run ModpackChangelogger in your python script!

```python
from ModpackChangelogger import main

# Your code
main(old_path, new_path, config_path, changelog_file)  # Last two are optional
```

## Prebuilt Release

### On Windows

1. Navigate to the [latest release](https://github.com/TheBossMagnus/Modpack-Changelogger/releases/latest) on GitHub.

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

### On Linux (Deprecated - use the py script)

1. Visit the [latest release](https://github.com/TheBossMagnus/Modpack-Changelogger/releases/latest) on GitHub.

2. Download the Linux build from the release tab.

3. Open a terminal.

4. Navigate to the directory containing the downloaded file.

    ```bash
    cd /path/to/downloaded/file
    ```

5. Grant execute permissions.

    ```bash
    chmod +x ModpackChangelogger
    ```

6. Run the program.

    ```bash
    ./ModpackChangelogger [args]
    ```


