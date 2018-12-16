The CSV file is a comma separated text file.
The 1st row must contain the headings that should map to values in the plugin settings.
Each subsequent row of the CSV file must contain 3 values: parent user ID, student user ID, role ID to be assigned
The user ID type should map to value specified in plugin settings: Default is username.
The role ID type should map to value specified in plugin settings: Default is shortname.
Below is an example, using defaults:

`parentusername,studentusername,desiredrole` This is the row containing headings

`barack.obama,sasha.obama,parent` This is the 1st record

`michelle.obama,sasha.obama,parent` This is the 2nd record




