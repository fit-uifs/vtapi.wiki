# Documentation of VTApi
## Database and Class Diagrams
See the [schema manual](http://vidte.fit.vutbr.cz/doc/schemas.pdf) .

In the ER logical databases model, orange tables are specific to a distinct dataset (database schemes),
while public tables (grey) are shared across all datasets. The white table denotes a selection, which can 
be used either as the storage in non-SQL databases (using modified KeyValues class) or for storing 
different data, as trajectories or tags in relational tables. 

You can find SQL scripts for the PostgreSQL database in the [postgres/](https://github.com/fit-uifs/vtapi/tree/master/postgres) directory.

The class diagrams are commented best in the reference documentation below.

## Version 2.5
[The reference documentation](http://vidte.fit.vutbr.cz/doc/html/) of version 2.5 (2015).

This version is considered to be stable. To create the documentation, please see the [[Install]] page.

## Documentation in Czech language
The Czech version of the user manual and pages can be found at the [VTApi page](http://vidte.fit.vutbr.cz/vtapi.html) of the vidte server.

## Obsolete and unsupported versions
###Version 2.0
**This version is considered as obsolete and unsupported (not recommended) version.**

To create the documentation, please see the [[Install]] page. For the complete API and database schema of version 2.0 see the [cheatsheet](http://vidte.fit.vutbr.cz/doc/Schemas.pdf).

###Version 1.5
**This version is considered as obsolete and unsupported (not recommended) version.**

To create the documentation, please see the [[Install]] page. For the complete API and database schema of version 1.5 see the [cheatsheet](http://vidte.fit.vutbr.cz/doc/Schemas.pdf).

### Version 1
**This version is considered as obsolete and unsupported (not recommended) version.**

To create the documentation, please see the [[Install]] page. For the complete API and database schema of version 1 see the [cheatsheet](http://vidte.fit.vutbr.cz/doc/schemas.pdf).