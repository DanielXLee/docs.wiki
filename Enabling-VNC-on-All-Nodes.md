
This section describes how to enable Virtual Network Computing (VNC )on all nodes. For nova VNC console access, OpenStack provides the noVNC client, a web-based VNC client. The noVNC client proxy allows you to connect remotely to the consoles of running compute instances.

Edit the path`/etc/nova/nova.conf`file in the control node and enter the following configuration. The following parameters must be set to access the VNC console of the spawned VMs through the Horizon dashboard. For `<CONTROL_NODE_IP>`, enter the IP address of the node that is running the control and neutron services.
```
novncproxy_host=0.0.0.0 
novncproxy_port=6080
novncproxy_base_url=http://<CONTROL_NODE_IP>:6080/vnc_auto.html
```

Enter the following commands to start the openstack-nova-novncproxy and openstack-nova-consoleauth services. These services must be started for the noVNC proxy configuration to work.
``` 
sudo service openstack-nova-novncproxy restart 
sudo service openstack-nova-consoleauth restart
```
Edit the `/etc/nova/nova.conf` file in both compute notes and enter the following configuration. For `<CONTROL_NODE_IP>`, enter the IP address of the node that is running the control and neutron services. For `<COMPUTE_IP>`, enter the IP address of the compute nodes that are running the nova services.
```
vnc_enabled=True 
novncproxy_base_url=http://<CONTROL_NODE_IP>:6080/vnc_auto.html
vncserver_listen=0.0.0.0 
vncserver_proxyclient_address=<COMPUTE_NODE1_IP>
```
Restart the nova service for the changes to take effect.

`sudo service openstack-nova-compute restart`