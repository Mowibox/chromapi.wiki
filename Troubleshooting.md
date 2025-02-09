## Issue with pip
If you have this output when you are using pip:
```bash
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
    
    If you wish to install a non-Debian-packaged Python package,
    create a virtual environment using python3 -m venv path/to/venv.
    Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
    sure you have python3-full installed.
    
    If you wish to install a non-Debian packaged Python application,
    it may be easiest to use pipx install xyz, which will manage a
    virtual environment for you. Make sure you have pipx installed.
    
    See /usr/share/doc/python3.12/README.venv for more information.

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.

```
You can use the following command to bypass the error:
```bash
sudo rm /usr/lib/python3.*/EXTERNALLY-MANAGED
```

## Issues with GPIO permissions

By launching the tests scripts, you may have the following permission error:
```bash
RuntimeError: No access to /dev/mem.  Try running as root!
```
To fix this issue, you can create a 'gpio.rules' file:
```bash
sudo nano /etc/udev/rules.d/gpio.rules
```
Write this line inside the file:
```
KERNEL=="gpiomem", GROUP="gpio", MODE="0660"
```
Save the file and exit, then reload the udev rules:
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

_If you come across any other errors, please don't hesitate to let me know!_
