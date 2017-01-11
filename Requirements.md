TODO:

1. generateSimulationDatabasesAccurite.py (varun)
2. transposeSchemaAccuriteToBeasley.py    (hasan)
3. setupBBB.sh                            (kyle)
4. setupServer.sh                         (hasan)
5. arduinoCode.ino                        (kyle)
6. contributerClient.exe                  (??)

***

1.

We are making different .db files for each type of input ([square/sine/dutyHigh/dutyLow)
VARUN: write a script that creates these databases so that all of them
can be regenerated when the script is invoked.
The script makes it easy to add more parameters to their schemas.
The schema must be the WEEWX schem, not out schema.

***

2.

Use SQL commands to read from the .sdb of the weather station and put it into
our schema.

Only get windspeed and temperature for now.

***

3.

This script will turn a normal BBB into our custom application for the weather station.
It will install programs, configure weewx, run the daemon and setup communication with the server.

***

4.

Similar to 3., write a script that turns a normal desktop computer into our weewx main server.
After the script is run, the server should be able to accept data pushes from the BBB (weather station) and 
accept data from kids' arduino SD cards.

***

5.

Using an arduino nano, write some code to interface to an SD card to store windspeed and temperature readings in a basic format so that they can be plugged into a computer and uploaded to our server.
Prior Art:
https://www.arduino.cc/en/Tutorial/Datalogger

***

6.

When kids have collected data on their arduino nano SD cards and it gets full, then they plug it into their computer at home, run this custom application which will let them submit their information to the server.