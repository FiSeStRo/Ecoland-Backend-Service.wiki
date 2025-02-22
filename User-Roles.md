The user table contains a field defining the role of an user in a numeric form (>= 0).
This "user level" grants the user certain permissions to execute commands. Each command should define a minimum user level that is required to execute this command. 

The higher the numeric value of a role is, the more permissions it grants.

The currently available user levels are:
* Unregistered (-1; internal only, can be used for authentication checks)
* User (0)
* Administrator (50)

The default user level is 0.