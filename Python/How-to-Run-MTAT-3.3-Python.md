# How to run the MTAT 3.3 Python engine

MTAT opens in your web browser and runs on your computer. You need **Python 3.9 or newer** and a browser. The ZIP includes the VMware SDK, so you can start MTAT without installing PowerCLI or running `pip install`.

## Windows

1. Download **MTAT-3.3-Python-Source-20261209.2.zip** from the release. Right-click it in File Explorer and select **Extract All**.
2. Open the extracted folders until you **see the folder named `PythonEngine`**. Stay at that level.
3. Click the File Explorer address bar, type `cmd`, and press **Enter**. This opens Command Prompt in the right folder.
4. Run this command.

   ```bat
   py -3 PythonEngine\entry.py
   ```

If Windows says `py` is not recognized, try `python --version`. If it shows Python 3.9 or newer, run `python PythonEngine\entry.py`. If neither command finds a suitable Python installation, install Python 3, open a new Command Prompt, and repeat step 4.

## macOS or Linux

1. Download and extract **MTAT-3.3-Python-Source-20261209.2.zip**. On macOS, double-click the ZIP in Finder. Open the extracted folders until you see `PythonEngine`.
2. Open Terminal in the folder **containing** `PythonEngine`. On macOS, you can type `cd` followed by a space, drag the containing folder from Finder into Terminal, and press **Return**.
3. Run this command.

   ```sh
   python3 PythonEngine/entry.py
   ```

If the command is unavailable, install Python 3.9 or newer and reopen Terminal. You can check the installed version with `python3 --version`.

## Once MTAT starts

The terminal prints **(Python engine) is running at** followed by a local address such as `http://127.0.0.1:8600/`. Your browser opens MTAT automatically. If it doesn't, copy the exact address printed in your terminal into your browser. The port can vary.

Keep the terminal window open while you use MTAT. When you finish, click **Exit Engine** in MTAT or press **Ctrl+C** in the terminal.

**If Python says it can’t open `entry.py`**, go back to the folder where `PythonEngine` is visible and run the launch command there. Keep the extracted folder structure together.
