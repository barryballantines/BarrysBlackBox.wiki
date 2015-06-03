## Description of the data

The PIREP form shows the following information:

### Departure

*   **Airport**
    The closest airport ICAO code.
*   **Time (UTC)**
    The block time. Block time is the time when the aircraft starts to move (pushback or taxi) after you pressed
    the "Start-Up" button.
*   **Fuel (lbs)**
    The fuel load at the time you pressed the "Start-Up" button plus all increases in fuel until you press 
    "Shut-Down". This allows you to load some more fuel during stop-overs. Please note that any decrease of fuel
    (draining or fuel-dump during flight) is recorded as **fuel consumption** 

### Arrival

*   **Airport**
    The closest airport ICAO code at the moment you press the "Shut-Down" button.
*   **Time (UTC)**
    The time you pressed "Shut-Down".
*   **Fuel (lbs)**
    The fuel load in pounds at the moment you pressed "Shut-Down".

### Calculated Data

Calculated data is shown after pressing "Shut-Down".

*   **Fuel Consumption (lbs)**
    The difference between departure fuel and arrival fuel. The fuel consumption contains any kind of decrease 
    of your fuel load during the flight period (between "Start-up" and "Shut-Down"). It does not contain any gain 
    of your fuel load. (See Departure > Fuel).
*   **Flight Time**
    The difference between the moment your aircraft starts moving (block time) and the time you pressed the 
    "Shut-Down" button.
*   **Landing Rate**
    The vertical speed during touch-down. This landing rate is the average of the vertical speed from the last 
    4 received flight data UDP packages (~ 2 seconds) before at least on gear of your plane touches ground.

