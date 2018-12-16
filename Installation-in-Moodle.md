The installation of this plugin into Moodle is standard.
In the following example, we will assume that the Moodle doc root is /var/www/html/example.com/moodle
## ZIP file method
1. Download the ZIP file from GitHub [here](https://github.com/spinozarabel/moodle-enrol_csvparentrole/archive/master.zip) to /enrol directory.
2. Unzip the file here. The contents will consist of a top level directory, /enrol/moodle-enrol_csvparentrole-master
3. Rename this new directory as /enrol/csvparentrole
4. In your Moodle UI go to site admin-> notifications to discover and install this plugin.

## git clone method
1. `cd enrol` (You should now be in: /var/www/html/example.com/moodle/enrol)
2. `sudo git clone https://github.com/spinozarabel/moodle-enrol_csvparentrole.git csvparentrole`
Now from your Moodle web page go to site admin-->notifications to discover and install the plugin.

