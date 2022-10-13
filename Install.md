# Set up a new machine
* Install Nvidia GPU drivers and CUDA toolkit. (NOTE: add comments on which cuda version to use w/ different GPUs in lab)
* Install FFmpeg. On Linux, open a terminal and run `sudo apt install ffmpeg`. On Windows, you need to download it and add it to the system path. There are multiple places that you can find it to download. Some of these haven’t worked for me, and some how-to guides suggest downloading from sites that are no longer maintained. Every time I need to install it on a new Windows computer, I copy the directory C:\Program Files\ffmpeg\bin\ onto the computer that doesn’t have FFmpeg installed. Then, you need to add this path to the Windows environment variables. Search for “edit the system environment variables” in the Control Panel. Click “environment variables” at the bottom, and in the panel at the bottom called “system variables,” edit the entry for the variable “Path.” You can add FFmpeg to the entries there by clicking “new” and entering the text `C:\Program Files\ffmpeg\bin\`. If you can download it from a maintained site easily, that would be better.
* Install anaconda. [link](https://www.anaconda.com/).
* Create the conda environment and install the code from this repository (see below).

# Install repository code
Clone the repository and navigate to its local path (e.g., `cd Documents/GitHub/FreelyMovingEphys/`). Create the "ephys1" conda environment with `conda env create -f environment.yml`. Activate the environment with `conda activate ephys1` and run `pip install -e .` to install the code base in your "ephys1" environment as a package named "fmEphys".

If you are installing on Linux, change the line in the "environment.yml" file from `-"deeplabcut[gui]"` to `-deeplabcut`. Including double quotes and `[gui]` causes problems with Linux.

The package "fmEphys" will be added to your local "ephys1" conda environment. All code in the "/fmEphys" folder in this repository will be accessible from the conda environment and updated to reflect local changes to the code automaticlly every time the package is used (i.e. upon import to a jupyter notebook (i.e., `import fmEphys`) or executing a command in terminal (e.g., `python -m fmEphys.pipeline`). This also means that the contents of the "fmEphys" package in your conda environment are updated every time you pull changes from GitHub.

## Update the "ephys1" conda environment
To update packages installed in the conda environment (or upgrade to specific package versions specified in the environment yaml file), run `conda env update -f environment.yml` from the repository's path.