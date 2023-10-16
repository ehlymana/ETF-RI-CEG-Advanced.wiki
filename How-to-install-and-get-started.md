# Prerequisites

**ETF-RI-CEG-Advanced** is a desktop software tool, which means that it is meant to be executed on personal computers (PCs) and not on mobile phones or tablets. The native operating system for executing the tool is **Microsoft Windows**, because the tool was created by using the **.NET 5 Framework** and the **Windows Forms** application template. Therefore, if you want to execute the tool on other operating systems, you will need to install add-ons which enable the execution of applications with the .EXE extension on the desired operating system.

## Installation on Microsoft Windows operating systems

The only prerequisite for being able to successfully run the tool on MS Windows is the installation of **.NET Desktop Runtime 5.0**. It can be installed from [the official Microsoft webpage](https://dotnet.microsoft.com/en-us/download/dotnet/5.0), as marked on the image below. Make sure to select the appropriate operating system version (**x86** for 32-bit OS, **x64** for 64-bit OS) and follow the instructions after downloading the appropriate installer.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/netruntime.png?raw=true)

After installing the .NET Desktop Runtime 5.0, copy the contents of [the appropriate subdirectory](https://github.com/ehlymana/ETF-RI-CEG-Advanced/tree/main/bin) of the **bin** directory of this repository (**x86** for 32-bit OS, **x64** for 64-bit OS) to the desired location on your system. Afterwards, run the **CauseEffectGraph.exe** file, as shown on the image below. This will start the execution of ETF-RI-CEG-Advanced on your system, and the *Cause-effect graph specification module* UI will be shown on the screen.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/exefile.png?raw=true)

`The installation was successfully tested on MS Windows 7 (x86), MS Windows 7 (x64), and MS Windows 10.`

## Installation on Linux operating systems

In order to be able to execute Windows Forms applications on Linux, **WineHQ** needs to be installed. Follow the instructions [on this link](https://wiki.winehq.org/Download) for your Linux distribution to get WineHQ installed on your system. It includes commands which need to be executed in the Linux terminal.

After finishing the installation process, copy the contents of [the x64 subdirectory](https://github.com/ehlymana/ETF-RI-CEG-Advanced/tree/main/bin/x64) to the desired location on your system. Right-click the **CauseEffectGraph.exe** file, and choose the **Open with other application** option. This will result in the opening of a new screen which will prompt you to choose the desired application to open the EXE file. Choose the **Wine Windows Program Loader** option, as shown on the image below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/wine_loader.png?raw=true)

The previous steps open the WineHQ application, which attempts to execute the desired EXE application. However, first the required components need to be installed. WineHQ will prompt you to install the **Wine Mono Installer** (as shown below), choose the **Install** option to begin the installation process.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/wine_mono.png?raw=true)

After Mono is installed, ETF-RI-CEG-Advanced still cannot be executed, so no new screens will open. Go back to the directory where the **bin/x64** folder was downloaded, and right-click the **CauseEffectGraph.exe** file again. Now choose the **Open with Wine Windows Program Loader** option, as shown on the image below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/wine_exe.png?raw=true)

This time, WineHQ will prompt you to install .NET. Choose **Yes**, as shown on the image below. Afterwards, your web browser will open up and the download of the **.NET Desktop Runtime 5.0** will begin. If the web browser does not open automatically, download the .NET Desktop Runtime 5.0 manually as explained in the  [Installation on Microsoft Windows operating systems subsection](https://github.com/ehlymana/ETF-RI-CEG-Advanced/wiki/How-to-install-and-get-started#installation-on-microsoft-windows-operating-systems) of these instructions.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/wine_net.png?raw=true)

After the download of the .NET Desktop Runtime 5.0 is complete, execute the installer by opening it with Wine (in the same way as previously explained) and follow the instructions. When the installation is successful, try to execute the **CauseEffectGraph.exe** executable again with Wine. This time, it will be successful and ETF-RI-CEG-Advanced will be started.

`The installation was successfully tested on Ubuntu 22.04.3.`

## Installation on MacOS operating systems

The first step is the installation of Homebrew from [the following link](https://brew.sh). After the installation is complete, the user can use the **brew** terminal commands to install WineHQ.

The installation of WineHQ is done in order to be able to execute Windows Forms applications on MacOS. Instructions provided at [the following link](https://wiki.winehq.org/MacOS) need to be followed by using the terminal.

When WineHQ is successfully installed, run the following command in your terminal to be able to install applications from unverified sources (because ETF-RI-CEG-Advanced is not available in the Apple App Store):

`sudo sptcl --master-disable`

Afterwards, copy the contents of [the x64 subdirectory](https://github.com/ehlymana/ETF-RI-CEG-Advanced/tree/main/bin/x64) to the desired location on your system.

Now you can choose whether to execute ETF-RI-CEG-Advanced by using the terminal or the default filesystem of MacOS.

If you decide to run it by using the terminal, run the following command (where [location of the x64 executable] is the location where you downloaded the x64 subdirectory, e.g. ~/Downloads):

`wine64 [location of the x64 executable]/CauseEffectGraph.exe`

If you decide to run it by using the default filesystem of MacOS, go to the location of the downloaded executable and double-click on it, as shown on the image below.

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/winemac_folder.png?raw=true)

Because MacOS does not contain the installation of the .NET 5 Desktop Runtime, you will be prompted to install it (if you double-clicked the executable, as shown on the image below):

![](https://github.com/ehlymana/ETF-RI-CEG-Advanced/blob/main/GitHub%20images/winemac_net.png?raw=true)

Alternatively, you may download the .NET Desktop Runtime 5.0 manually as explained in the  [Installation on Microsoft Windows operating systems subsection](https://github.com/ehlymana/ETF-RI-CEG-Advanced/wiki/How-to-install-and-get-started#installation-on-microsoft-windows-operating-systems) of these instructions.

Now run the installation of the .NET Desktop Runtime 5.0 (either by double-clicking the downloaded file or through the console, as explained above). After the installation is complete, ETF-RI-CEG-Advanced will be started.

`The installation was successfully tested on MacOS 10.13 High Sierra.`

# Getting started

To get started, execute the installed application generated by following the steps for your operating system explained above. Afterwards, you can start creating cause-effect graph specifications and generating black-box testing suites, which is explained in the next pages:

- [Introduction to cause‐effect graphing](https://github.com/ehlymana/ETF-RI-CEG-Advanced/wiki/Introduction-to-cause‐effect-graphing)
- [Creating cause‐effect graph specifications](https://github.com/ehlymana/ETF-RI-CEG-Advanced/wiki/Creating-cause‐effect-graph-specifications)
- [Generating black-box testing suites](https://github.com/ehlymana/ETF-RI-CEG-Advanced/wiki/Generating-black‐box-testing-suites)