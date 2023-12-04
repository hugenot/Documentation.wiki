Do not use CRSCTL commands on Oracle entities (such as resources, resource types, and server pools) that have names beginning with ora unless you are directed to do so by My Oracle Support. The Server Control utility ([SRVCTL](https://github.com/hugenot/Documentation/wiki/Server-Control-Utility)) is the correct utility to use on Oracle entities.

# stop and start CRS (as root user)

$GRID_HOME/bin/crsctl stop crs<br />
$GRID_HOME/bin/crsctl start crs<br />
# check and status
crsctl status resource<br />
crsctl stat res -t (-t display the output in tabular form.)<br />
<br />
crsctl check cluster -all<br />
<br />
crsctl status server -f<br />
<br />