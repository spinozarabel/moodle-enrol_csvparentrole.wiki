### CSV file name
This is the name of the CSV file including the full path. The file should be located on the Moodle server and readable by web server, www-data.

It is possible for the CSV file to be located on Google Drive as long as it is published to the web as a CSV file and it is readable using a link. In that case specify the full link here.

### Local Subject Field
This is the name of the field in the table _mdl_user_ in Moodle that is being specified in the CSV file as subject user ID. The default is _username_. Note that subject typically refers to parent user or mentor user. You could use one of the following: {username email idnumber}

### Local Object Field
This is the name of the field in the table _mdl_user_ in Moodle that is being specified in the CSV file as object user ID. The default is _username_. Note that object typically refers to student user. You could use one of the following: {username email idnumber}

### Local Role Field
This is the name of the field in the Moodle table _mdl_role_ that is being specified in the CSV file as role to be assigned. Default is _shortname_. Possible choices are: {id shortname}

### Column heading in CSV file of Subject
In our example above we have used _parentusername_. This is also the default. You can use anything you want as long as the entry here matches the heading above the Subject column in the CSV file.

### Column heading in CSV file of Object
In our example above we have used _parentusername_. This is also the default. You can use anything you want as long as the entry here matches the heading above the Object column in the CSV file.

### CSV file role heading
This is the heading used in the CSV file above the column containing the role to be assigned. In our example we have used the default, _desiredrole_.