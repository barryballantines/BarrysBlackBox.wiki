# Getting Started with Barry's BlackBox

## Prerequisites

This is what you need to run Barry's BlackBox:

- Java 6 or Java 7 installation
- FlightGear
- the blackbox-<version>.jar file(Check [here](https://github.com/barryballantines/mvn-repository/tree/master/ballantines/avionics/blackbox) for latest versions)

## Preparing FlightGear:

1. Download the protocol definition file [pirep.xml](https://raw.githubusercontent.com/barryballantines/BarrysBlackBox/master/src/main/resources/Protocol/pirep.xml) and put it into your flightgear protocol directory at `${FGHOME}/data/Protocol/`
2. Start Flightgear with the following commandline options:
  
 `--httpd=5500 --generic=socket,out,2,localhost,5555,udp,pirep`. 

If you are using FGRun for starting Flightgear, you can define these parameters in the "Advanced Options" dialog. The port for the httpd server (`--httpd=5500`) is defined in the Network section, the generic protocol can be set in the Input/Output section.

> **Description of the FlightGear Commandline Options**
> 
> The option `--httpd=5500` starts the internal FG webserver on port 5500. This server is used by Barry's BlackBox > in order to receive data on "Start" and "Shutdown" and it is also used by the "Parking" panel for relocating the
> aircraft to the latest stored parking position of the current airport.
>
> The option `--generic=socket,out,2,localhost,5555,udp,pirep`option tells FG to send UDP requests twice a second
> to a UDP server running on localhost and listening on port 5555. The port and host can be changed, if you want 
> to run your blackbox on separate maschine. The format of the UDP packets is described in
> the protocol definition file `pirep.xml`, which you need to copy to your FG installation.

 
## Starting PIREPRecorder

1. Double-click the blackbox-<version>.jar or start it from the commandline using the following command `java -jar blackbox-<version>.jar`. (Replace <version> with the version you are using).
2. Open the 'Configuration' tab and press the "Test Connection" button in the Flightgear HTTPD section. If your Flightgear is running, you should see a green "Connection successful" message. If not, check your Flightgear configuration.
3. Check the checkbox in the UDP-Server section. This will start the internal UDP Server which receives the flight data from flightgear. To check, if the UDP server is working, change to the "Parking" tab. If FlightGear is already running you should see the ICAO code of the closest airport. If you do not see anything, there is propably a problem with the port for the UDP server (5555), maybe this port is already in use... you can change the port in the Configuration tab, and of course also in the `--generic` configuration of Flightgear.

## Starting your flight

Taxi to a gate, load some passengers and fuel and enter your route in the Flightgear route manager. When ready for engine startup, open the "PIREP Form" tab and press the "Start-Up" button. The ICAO code of your airport, the current time (UTC) and the current fuel level will appear in the Destination column of your PIREP form.

The recording will start as soon as your aircraft starts moving.

## Cruising

When using the route manager/autopilot in flightgear you can see the progress of your flight on the "Route" tab of Barry's BlackBox. This tab will also give you the estimated time of arrival (ETA) and the estimated time enroute (ETE), based on your route and your current ground speed.

## Finishing your flight.

After landing at your destination airport taxi to your gate, shutdown your engines and press the "Shut-Down" button on the "PIREP Form". The form will show you the consumed fuel and the flight time as well as the landing rate in feets per minutes.