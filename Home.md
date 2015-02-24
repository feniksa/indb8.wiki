Summary
-------
**InDB8**,a userspace service that provides access to the openWebOS database.
This is a fork of DB8 project, that is for of mojodb database: https://github.com/openwebos/db8

Description
-----------
InDB8 is a userspace service that provides access to the webOS database.  Access to the database APIs is provided over the luna-service bus.  This initial release provides the infrastructure code to wrap a range of database engines.

Major changes
----------
* No dependecy from openwebos cmake module
* Removed dependency from media stuff. Database is ONLY database itself
* Add compatibility with other services
* Remove pmloglib logging engine, use only internal logging engine
* Move bug-fixes from db8 repository
* Removed Shards stuff
* Fixes and improvments
