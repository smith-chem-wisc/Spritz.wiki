This method of allocating resources to Docker requires Windows 10 version 2004 and is more robust. 

Proceed to the [alternate method using "Vmmem"](https://github.com/smith-chem-wisc/Spritz/wiki/Allocating-resources-to-Docker-using-Vmmem-(alternate-method)) if you cannot install Windows version 2004 or higher.

Here, we utilize a new Windows feature, Windows Subsystem for Linux 2 or [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10), to [provide Docker access](https://docs.docker.com/docker-for-windows/wsl/) to a native Linux subsystem that can utilize compute resources like any other program on Windows.

1. Go to "About your PC" and check that your Windows version is at least version #2004
2. Install Ubuntu 20.04 from Microsoft store
3. Enable the WSL feature
4. Restart your computer
5. Start up Ubuntu 20.04 and complete setup
6. Ensure that WSL2 is enabled in Docker Desktop.

<img src="https://user-images.githubusercontent.com/16342951/95770865-af845f80-0c7f-11eb-8d63-3d22e599b3aa.png" width="100%">
