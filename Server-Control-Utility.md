Use SRVCTL commands to add, remove, start, stop, modify, enable, and disable a number of entities, such as Databases, instances, listeners, SCAN listeners, services, grid naming Service (GNS), and Oracle ASM. Clusterware Control Utility ([CRSCTL](https://github.com/hugenot/Documentation/wiki/Clusterware-Control-Utility)): It is used to managed oracle clusterware resources and components

# check status and configurations
srvctl status database -d`<DATABASE>`<br />
srvctl config database -d`<DATABASE>`<br />
<br />
srvctl status asm -n`<NODE>` ------> #(olsnodes or 'configured nodes' in 'srvctl config database')<br />
srvctl config  asm<br />
<br />
srvctl status nodeapps<br />
srvctl config nodeapps<br />
<br />
srvctl status instance -d`<DATABASE>`-i`<INSTANCE>`<br />
<br />
srvctl status service -d`<DATABASE>`<br />

# start and stop
srvctl start nodeapps -n`<NODE>`<br />
srvctl start asm -n`<NODE>`<br />
srvctl start database -d`<DATABASE>`<br />
----> options: srvctl start database -d`<DATABASE>`-o open | -o mount | -o nomount<br />
<br />
srvctl stop instance -d`<DATABASE>`-i`<INSTANCE>`<br />
srvctl start instance -d`<DATABASE>`-i`<INSTANCE>`<br />