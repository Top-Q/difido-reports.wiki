# Running as Linux service

You may want to run the Difido server immediately after system boot. If this is the case, and you are using some flavor of Linux as the machine OS, adding a startup script to the init.d folder can be a good way to accomplish just that. 

First, you will need a script that can start, stop and restart the server. You can copy the _difido_ script that is located in the bin folder in the _Difido server_ assembly. The script should look something like that:

# Debian Init Script
~~~~sh
#!/bin/bash
# Difido server
#
# description: Script that can be added to the /etc/init.d and will cause the server to run at the init stage. In additions, allows to use the start, stop and restart services. 
# 

readonly DIFIDO_PATH=/usr/local/bin/difido-server

function start {
	cd $DIFIDO_PATH
        /bin/bash bin/start.sh
}

function stop {
	cd $DIFIDO_PATH
        /bin/bash bin/stop.sh

}

case $1 in
    start)
	    start
    ;;
    stop)
	    stop
    ;;
    restart)
	    stop
        start 
    ;;
esac
exit 0

~~~~

In the script, edit the line with the _DIFIDO_PATH_ variable with the location of the server. Save the script and copy it as superuser to the _/etc/init.d_ folder.
Change folder to the /etc/init.d and register your script using the following command

`````
sudo update-rc.d difido defaults
`````

This is it. now the server will be launched automatically after boot and will be closed when the machine is about to shutdown.
In addition, you can start, stop and restart the server using the following commands

``````
/etc/init.d/difido start
``````
``````
/etc/init.d/difido stop
``````
``````
/etc/init.d/difido restart
``````

# RHEL Init Script
First, you will need a script that can start, stop and restart the server.
create new file named difido under 
`````
/etc/init.d
`````
paste the following
~~~sh
#! /bin/sh
### BEGIN INIT INFO
# Provides: difido
# Required-Start: $local_fs $remote_fs
# Required-Stop: $local_fs $remote_fs
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: start and stop Difido
# Description: Difido Server
# chkconfig: 345 99 01
### END INIT INFO
readonly DIFIDO_PATH=/home/difido

d_start() {
        cd $DIFIDO_PATH
        mkdir $DIFIDO_PATH/logs/
        /bin/bash bin/start.sh > $DIFIDO_PATH/logs/run.log &
}

d_stop() {
        cd $DIFIDO_PATH
        /bin/bash bin/stop.sh &
}

case "$1" in
start)
echo "Starting Difido..."
d_start
;;
stop)
echo "Stopping Difido..."
d_stop
;;
restart|force-reload)
echo "Restarting Difido..."
d_stop
d_start
;;
*)
echo "Usage: sudo /etc/init.d/difido {start|stop|restart}" >&2
exit 1
;;
esac

exit 0
~~~
Grant executable permissions
``````
sudo chmod +x /etc/init.d/difido
``````
To run difido on startup
``````
chkconfig --add difido
``````
to start difido manually
``````
service difido start
``````
to stopdifido manually
``````
service difido stop
``````
to restart difido manually (start and stop)
``````
service difido restart
``````

