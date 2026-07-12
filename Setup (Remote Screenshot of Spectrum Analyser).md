1. Extract WinPython
	Extracted directory contains a folder named `python-3.x.x.amd64` (or similar), with `python.exe`.

2. Select the WinPython Interpreter in VS Code
	- Open the **Command Palette**.
	- Type and select: `Python: Select Interpreter`.
	- Click **Enter interpreter path...** -> **Find...**.
	- Navigate to your WinPython folder and select the `python.exe` inside the `python-3.x.x.amd64` directory:

3. Install PyVISA packages
	- Create a temporary folder (e.g., `offline_pkgs`).
	- Open Command Prompt or Terminal, navigate to that folder, and run:
	```
	pip download pyvisa-py pyserial pyusb
	```
