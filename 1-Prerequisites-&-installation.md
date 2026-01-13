## Hardware & OS:

BehaveAI works with Windows, Linux (Ubuntu, Raspberry Pi OS etc...) and MacOS. It also works with low-end hardware. A 'CUDA-enabled' graphics processing unit (GPU) speeds up the training significantly (particularly if you need to create a large annotation library), but the framework works fine without.

## Download the scripts:

[Download](https://github.com/troscianko/BehaveAI/archive/refs/heads/main.zip) the BehaveAI files, unzip, and place them somewhere on your system (e.g. home/BehaveAI).

## Auto Install (try this first)

### Windows auto install & launch:
Double-click _Windows_Launcher.bat_ and the first time it runs it will set up your python virtual environment and install required libraries. It will attempt to install GPU drivers if they're available, but these vary between system - follow the prompts. Once installed you can just double-click this file again to launch BehaveAI. This installer downloads all of the required libraries and creates a python virtual environment in c:/Users/USERNAME/ultralytics-venv. These can be quite large (2-5GB).

### Linux (Ubuntu & Raspbian) auto install & launch:
Right click the _Linux_Launcher.sh_, click 'properties' and enable 'Executable as Program' (or similar), the right-click again and select 'Run as Program' (or similar). On first run this will set up the python virtual environment and install required libraries. Once installed you can just run this script again to launch BehaveAI. This installer downloads all of the required libraries and creates a python virtual environment in home/ultralytics-venv. On Raspberry Pi OS this is about 1.2GB.

## General installation in any python environment (Windows, Linux & MacOS):
You need a python3 environment with a few extra libraries. Note that you will generally want to use a python 'virtual environment' that keeps your python environment from messing with system libraries. You'll need OpenCV (in linux it's generally best to install OpenCV system-wide rather than using pip in your virtual environment), numpy, ultralytics, scipy, and PyYAML. These can be installed using pip with the following command:

```shell
pip install opencv-python numpy ultralytics scipy PyYAML
```
 
Run the BehaveAI.py script (either from the command line, or an IDE such as [Anaconda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html), [Geany](https://github.com/geany/geany) (recommended for a nice lightweight install), [Jupyter](https://github.com/jupyter/notebook), [Spyder](https://github.com/spyder-ide/spyder), or [Visual Studio Code](https://github.com/microsoft/vscode)). This will bring up the launcher GUI:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/b78b1e28-6a60-4b90-a439-5c8de3872723" />
