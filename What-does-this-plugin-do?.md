This plugin is designed to work as a Moodle enrol plugin. Its function is to synchronize relative user role assignments as specified in an external (that is, outside of Moodle) CSV file, to that in Moodle.

User relative role assignments are at context level: USER
so users can be assigned in a role relative to other users. An example would be to assign parent roles to users who are parents for a given student. Another example would be assigning mentors to students. Note that this implies both parents and students should exist on system already as users.

[See this Moodle documentation of Parent role](https://docs.moodle.org/36/en/Parent_role) to understand how to define a parent role in Moodle.

This plugin can only synchronize these types of user relative role assignments and none other.
 