Some kind of microcontroller (STM32?) should collect and publish data from a set of sensors. While the boat is in use it will be done continuously. When the boat is docked it will be done at an interval of 20? min (TBD). The system will then power up, collect, publish and then shut down.

Data will be pushed to a server at a remote location. It will be pushed over GPRS as it is fast enough for this small amount of data and has the best coverage. Results will be published on a web server accessible from a phone or tablet.

If possible the system should also translate the FDX feed from the Nexus NX2 instruments (wind and speed) to supply the autopilot with this in the NMEA0183 format. If this is possible then this data can be collected and pushed too. For this we need to find a way to snoop this data.
https://github.com/lkarsten/fdxread <- This is somewhere to start. We don't have the gnd10 box, but a guess is that the data coming over the wires is FDX.


## Capabilities

- GPS position
- Water alarm for engine room
- Engine block temperature
- Engine RPM
- Turn on/off navigational instruments
- Translate data from nexus nx2 instruments (FDX) to NMEA0183
- Store sensor + FDX data for the past X min
- Push data to server via GPRS every X min
