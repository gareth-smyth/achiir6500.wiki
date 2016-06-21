##Introduction
This software is incomplete - everything here is still TBD

This software allows control of the AchiIr6500 reflow station over a COM port on a windows computer.  It should work with all versions of windows from XP on.  It may also work under mono on Linux but this has not been tested.

## Components
- AchiIr6500Server (server): Connects to the COM port to communicate with the reflow station and exposes a RESTful API/SDK to read from and control the workstation.
- AchiIr6500Centre (web_gui): Uses the server API to present a html5 based front end to control the reflow station.
