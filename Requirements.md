Four Scripts to Create:

1. generateSimulationDatabasesAccurite.py

2. transposeSchemaAccuriteToBeasley.py

================================================

1.

We are making different .db files for each type of input ([square/sine/dutyHigh/dutyLow)
VARUN: write a script that creates these databases so that all of them
can be regenerated when the script is invoked.
The script makes it easy to add more parameters to their schemas.
The schema must be the WEEWX schem, not out schema.


================================================

2.

Use SQL commands to read from the .sdb of the weather station and put it into
our schema.

Only get windspeed and temperature for now.