# Installation

OpenMATBC is run as a python script. It has been tested on python 3.9 and 3.10.
The required python packages are listed in the `requirements.txt` file. It is 
recommended to use a virtual environment to install these packages. The 
following commands will create a virtual environment and install the required
packages:

```bash
python -m venv openmatbc_venv
openmatbc_venv\Scripts\activate
pip install -r requirements.txt
```

When you wish to run OpenMATBC scripts, simply activate the virtual environment
with the `openmatbc_venv\Scripts\activate` command.

Currently, OpenMATBC has only been tested on Windows.
