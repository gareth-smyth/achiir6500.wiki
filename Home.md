##Introduction
This software is incomplete - everything here is still TBD

This software allows control of the AchiIr6500 reflow station over a COM port on a windows computer.  It should work with all versions of windows from XP on.  It may also work under mono on Linux but this has not been tested.

## Components
- AchiIr6500Server: Connects to the COM port to communicate with the reflow station and exposes a RESTful API/SDK to read from and control the workstation.
- AchiIr6500Service: Runs the AchiIr6500Server in a windows service context.
- AchiIr6500Cli: Uses the server API to control the workstation via command line.
- AchiIr6500Centre: Uses the server API to present a html5 based front end to control the reflow station.
