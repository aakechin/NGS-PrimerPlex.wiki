### This is a detailed description of the NGS-PrimerPlex installation in Windows for use with GUI. First, you need to install Docker:
For windows 10 users, follow the instructions from [this page](https://docs.docker.com/install/). This description is based on Windows 7 but for Windows 10 installation steps are easier. Docker requires 64-bit Windows version and the virtualization. Additionaly, NGS-PrimerPlex needs at least 8 Gb RAM (for searching for non-target hybridizations of primers). Open https://docs.docker.com/toolbox/toolbox_install_windows/ and reading it carefully make sure that your computer meets all the requirements. Install Docker Toolbox as it is described in the above instruction.
### Now you need to download NGS-PrimerPlex from the GitHub server. It would be better, if you could save it to the folder nearest to C:\ (e.g. C:\Users\User_name\):
![image](https://user-images.githubusercontent.com/14273556/91248710-77809600-e77f-11ea-85ae-4c08d299516c.png)
### Go to the folder with NGS-PrimerPlex_master.zip and unzip it. To run NGS-PrimerPlex with GUI, you need to install [Python](https://www.python.org/downloads/). While installation, select options to install pip and to add python to the PATH. Then, run script (by double-click) install_GUI_windows.bat. This should install all prerequisites, including Kivy Python module:
![image](https://user-images.githubusercontent.com/14273556/91384520-0f05e780-e859-11ea-84f3-4aa824862a27.png)
#### Before running GUI, it is better to pull the docker NGS-PrimerPlex image manually, because the GUI function is unstable and the progress of it cannot be shown. To pull (i.e. to download) the image, run Docker and paste to the Docker command-line (in Windows 7 you need to click right mouse button to paste something into the docker command-line) one of the following commands: `docker pull aakechin/ngs-primerplex:native` for version without human reference genome or `docker pull aakechin/ngs-primerplex:latest` for the version with the reference genome:
![docker_pull](https://user-images.githubusercontent.com/14273556/91402652-54cbab80-e86b-11ea-8249-7a530f6e401e.png)
After that open command-line (it's not so difficult as you think!). Command-line can be started in the Start menu and wrting cmd in the search field. 
Write 'cd NGS-PrimerPlex-master' and press Enter:
![cmd_start](https://user-images.githubusercontent.com/14273556/91408653-62cefb80-e86e-11ea-83a6-74703fbbdb14.png)
![cd_NGS_Primerplex](https://user-images.githubusercontent.com/14273556/91408649-62366500-e86e-11ea-83df-ca0de4242632.png)
Start Docker (if you haven't done it earlier) and start NGS-PrimerPlex GUI with the `python main.py`:
![python_main](https://user-images.githubusercontent.com/14273556/91408646-619dce80-e86e-11ea-93b7-5ec0350e4aed.png)
You will get many lines of text in the command-line (it the log of starting the GUI) and GUI-window should be opened:
![python_main_output](https://user-images.githubusercontent.com/14273556/91408647-619dce80-e86e-11ea-9ae1-0d71b924c1fb.png)
![NGS-PrimerPlex_GUI](https://user-images.githubusercontent.com/14273556/91408643-606ca180-e86e-11ea-9287-ccf8e7ea0ddc.png)
If you get the error "Could not get list of available docker images", see the corresponding [issue](https://github.com/aakechin/NGS-PrimerPlex/issues/5). Shortly, you can try to restart ot to check that your virtual machine works.
