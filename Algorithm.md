lib.php is where the most of the action happens. As required for any enrolment plugin it is required to extend the class enrol_plugin. The function in this extended class that does the assigning and unassigning of these roles is _setup_enrolments_.
1. The CSV file is read into an associative array using headings in the 1st row as keys. This is **$csv**
2. The existing records in Moodle that are the result of this plugin is read into **$existing**. These records also have a key `$uniqfield`, formed by a composite of role, subject, and object. This is done by forming $sql query suitably to get these records.
3. For each line of the CSV (that is for each sub-array of $csv) a distinct key `$key`, is formed using desired role, subject ID and object ID. This key is looked for in $existing. If the key exists, the information corresponding to that line of the CSV is ignored. If not, a new role assignment is done, using the information provided by that line of the CSV.
4. All records in $existing that do not correspond to any of the $csv are now unassigned.
When the role assignment is done it is done by the following statement:

`role_assign($roleid, subject id, contextid, 'enrol_csvparentrole', 0, '');`

Since the component ID is written into the record, it is not possible to un-assign this user role even by the admin, from the Moodle web user interface. Un-assign of this role is only possible by synchronization using this plugin.
This is in-spite of overriding all permissions to un-enrol, in the extended class definition.
If the CSV file is empty (other than the heading row) then no un-assign of roles is done. This is because I couldn't distinguish properly between the file not being available and no records in file. So, it is recommended that at least one dummy role assignment be always there in the CSV file.

