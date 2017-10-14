Kyle
----

As of Oct 14
-make a simplified setupBBG.sh, which only installs docker then installs the bbg docker container
-create the bbg docker container, which has weewx and all other depencecies wrapped up
-run docker on local machine, then onces its working deploy the docker on the BBG
-once varun is done the POST to replace the rsync, he will help update my bbg code that goes into the bbg container

Previous to Oct 14
Write server-side code that takes, merges and uses weewx to make webpage
At http://www.weewx.com/docs/usersguide.htm it indicates that we need an NTP daemon running on the bbg to avoid issues.

Read http://www.weewx.com/docs/hardware.htm#acurite_notes which shows how often the data is updated.
Read http://www.weewx.com/docs/hardware.htm#acurite_data which makes it amazingly clear.
Read http://www.weewx.com/docs/usersguide.htm#If_the_server_is_on_a_different_machine

Read "station_url" at http://www.weewx.com/docs/usersguide.htm#[Station]
Also look at "use_constants" under AcuRite section for pressure readings.

Figure out accurite archive interval, and how/when a new StdReport (html) is regenerated -> modify "report_timing" in weewx.conf under [StdReport] and http://www.weewx.com/docs/customizing.htm#customizing_gen_time
Read Report Generation: http://www.weewx.com/docs/usersguide.htm#[StdReport]
Modify this section in weewx.conf
# If you wish to use FTP, uncomment and fill out the next four lines.
#user = replace with the ftp username
#password = replace with the ftp password
#server = replace with the ftp server name, e.g, www.threefools.org
#path = replace with the ftp destination directory (e.g., /weather)

Get pressure working for the bmp180 for hasan

Varun
----

As of Oct 14:
-replace the manual system of cron job, rsync database to the server which waits for a filesystem change into an automated web post request. Once the server gets the post request with the web server it will merge the databases
-create a docker container for the web code, create a branch in the server/ repo

Previous to Oct 14
Write a shell script/program to send sqlite3 file hourly to the server

Hasan
----
convert the schema on the acurite weather station into the extended schema. Use varuns data-generator repo as a sub for the physical weather station using wee_database command that he found, and the tutorial on how to add a custom reading to the database

Asalat
----
Able to read temp and humidity sensor

Adam
----
Money