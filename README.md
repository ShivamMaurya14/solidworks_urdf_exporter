# SolidWorks to URDF Exporter

Authored and maintained by [Stephen Brawner](brawner@gmail.com). Past supporters include [PickNik Consulting](https://picknik.ai), Verb Surgical, Open Robotics, and Willow Garage. 

## Current Build

This fork is packaged as a direct-install EXE for SolidWorks 2025.

The shipped installer is built from [INSTALL/Install.iss](./INSTALL/Install.iss) and installs the add-in directly on Windows x64.

## Changes in this Customized version

See [here](./docs/CHANGE_SUMMARY.md).

## Supported Version Target

This fork is prebuilt for SolidWorks 2025.

The upstream project targeted older releases, but this repository is maintained as a refreshed branch for newer SolidWorks installations.

## Installation

1. Download the EXE from [INSTALL/OUTPUT/sw2urdfSetup_1_6_9609_37988.exe](./INSTALL/OUTPUT/sw2urdfSetup_1_6_9609_37988.exe).
1. Run the installer as Administrator.
1. Leave the default add-in directory in place unless your environment requires a custom location.
1. Start SolidWorks 2025 after installation.

## SolidWorks Version Notes

If you are targeting a different SolidWorks release, test the add-in in a non-production environment before rolling it out.

## Usage

See the [ROS Wiki](http://wiki.ros.org/sw_urdf_exporter) and associated [tutorials](http://wiki.ros.org/sw_urdf_exporter/Tutorials).

## Development

1. Install Visual Studio 2017 or newer
1. Install .NET desktop development
    1. From Visual Studio: `Tools > Get Tools and Features...`
    1. Check `.NET desktop development` package
    1. Select `Modify`
1. Install the [SolidWorks API tools](https://help.solidworks.com/2019/english/api/sldworksapiprogguide/GettingStarted/SolidWorks_API_Getting_Started_Overview.htm)
1. Launch Visual Studio with admin privileges. Right click and select `Run as Administrator`
1. Open `SW2URDF.sln`
1. Enable Debugging
    1. Right click `SW2URDF` in the Solution Explorer
    1. Click the `Debug` Tab
    1. Ensure `Configuration:` is set to `Debug`
    1. Ensure `Start external program:` is pointing to the SolidWorks executable. For example `C:\Program Files\SOLIDWORKS Corp\SOLIDWORKS\SLDWORKS.exe`

## Building the Installer

1. Build the `SW2URDF` project in the `x64` Debug configuration.
1. Open `INSTALL/Install.iss` with Inno Setup.
1. Compile the script to generate the EXE in `INSTALL/OUTPUT/`.

## Converting mesh format from 3dxml to dae

Executing the following command will convert the format of the exported mesh from 3DXML to DAE, and rewrite the URDF, allowing you to display colored meshes in visualization tools like RViz:

```bash
pip3 install scikit-robot -U
convert-urdf-mesh <URDF_PATH> --output <OUTPUT_URDF_PATH>
```

### Trouble Shooting

1. `AxImp.exe` error - Check the installation of the .Net Tools. If there is no error, install the Windows 10 SDK.
1. `Resourse.resx` error - Check if `sw2urdf/SW2URDF/Resources.resx` exists and is empty. If empty, delete this file then right click the `SW2URDF` in the Solution Explorer and select `Properties`. Navigate to the Resources tab and click the button to create a new file.
