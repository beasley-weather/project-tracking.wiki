Please see beasley-weather/server repo.

In General:
Syncs the database between BBG and front-end
Notifies the front-end to trigger a merge using wee_database

Questions
-----
1. What format does the database file () need to be in, in order for weewx to display a web page?

Function
--------
1. Receive the sqlite3 database from the bbg and merge the "archive" table into the current one

2. Every 24 hours, the server makes a diff-copy: a diff between yesterdays backup and the current server sqlite database is stored

3. Use weewx, weewx config files (to augment the webpage the public sees) and the sqlite3 databases files on the disk to create webpages

4. Detect new changes in the filesystem (new db needs to be merged)

Means/Implementation
--------
Note: numbers correspond to Function above.

1. http://stackoverflow.com/questions/80801/how-can-i-merge-many-sqlite-databases http://weewx.com/docs/usersguide.htm#sqlite3

2. 

3. http://weewx.com/ says "Uploads to your website using FTP or rsync". We can make the computer at the Beasley Neighborhood association the database, then pay to host a website. The database will send the updates webpages to the website server. Or, make them the same computer and do http://weewx.com/docs/usersguide.htm#integrating_with_webserver

4. apt-cache search inotify: incron, inosync, inoticoming, inotify-hookable, inotify-tools, iwatch