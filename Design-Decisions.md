
DESIGN DECISIONS:
-20kB files flushed every hour, for pushing the SQLLite database (1 sensor reading, every 5 s, x number of sensors [~10]) to the server that runs in the beasley community centre. 
-The info in the database is used make front-end
-use weewx to decode weather data on the beaglebone, use weewx on server computer to make GUI webpage for people to view 
-For the data loggers that the kids carry around: 
        -battery pack, or able to insert 2x double A batteries
        -sensor (they get to pick which one they want)
        -arduino nano
	-LCD screen for kid feedback
	-buffers in flash/SD card and then when they plug it into computer, they go to the webpage and upload the data, specifying the device as the place to load the data from. Please see last meeting minutes for the UI.

-kids walk around with 
