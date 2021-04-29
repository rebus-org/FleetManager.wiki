When Fleet Manager has been installed for the first time, the database will be empty, and it will not readily be possible to log in. For that reason, an admin user can be created by setting the two environment variables

* `FM_ADMIN__USERNAME`
* `FM_ADMIN__PASSWORD`

to the desired values. PLEASE NOTE THAT `FM_ADMIN__USERNAME` must be a valid email address!

Fleet Manager will detect these values during startup and set up a new team administrator with the given login credentials.

