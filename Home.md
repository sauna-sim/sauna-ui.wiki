# VATSIM ATC Training Simulator
This is a project that will allow for simulated ATC sessions (sweatbox sessions) to be run on the VATSIM sweatbox server. By allowing airport and aircraft scenario configurations, it will allow ARTCCs and FIRs to better train their controllers for situations that they may encounter on the VATSIM network. Click on the link below to learn more.

[More Information](about)

## Installation
Simply extract the binary files and run the `VatsimAtcTrainingSimulator.exe` file.

## Usage
Ensure that the required information is provided in the settings dialog before attempting to connect aircraft.

### Sector Data
The program currently **REQUIRES** that waypoint and airway data be loaded from a sector file. It accepts both `*.sct` and `*.sct2` from both EuroScope or VRC. Use `Data > Load From Sector File` to load this data.

### Magnetic Variation Data
The program comes provided with the _World Magnetic Model (WMM) 2020_ data set. This is provided in the `magnetic/WMM.COF` folder. If you wish to use another WMM data set, simply replace the `.COF` file there.

**Note:** Only WMM data is supported at this time.

### Scenario Files
Currently, only the EuroScope 3.2 scenario file format is supported. Any ES3.2 scenario files should work.

### Running the Scenario
Aircraft are paused by default when the scenario is loaded in. All aircraft are currently controlled via text commands. Text commands can be entered in 2 ways: _The Command Window_ or _Via Command Frequency_.

[Command Reference Guide](https://github.com/ASEL-ATC-Training-Simulator/asel-sim-core/wiki/Command-Reference-Guide)

#### Command Window
Simply open the command window through the `Views` menu item. Type in part of the aircraft's callsign followed by a space and then the command. The window will either register the command or show an error.

#### Command Frequency
If a command frequency has been specified in the Settings, this method can be used to control the aircraft. Simply sending a text message to the desired aircraft over the command frequency will cause the command to be registered. The output is then returned back over frequency in a similar manner to that of the command window.