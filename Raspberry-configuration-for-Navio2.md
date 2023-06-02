# Software Installation

## Burn Image
Download the image from the navio website. Uncompress it. Burn the ```.img``` file to the SD card with ```dd``` or other tools.

## WIFI connection
After burning, unplug and replug the SD card to the card reader. You should be able to see two partitions on the card. Navigate to the ```boot``` partition of the card and modify the ```wpa_supplicant.conf``` file, with something like the following.

```
network={
  ssid="yourssid"
  psk="yourpasskey"
  key_mgmt=WPA-PSK
}
```

Then, safely unmount the SD card and plug it into the board. Power up the board. Wait for several minutes. Then, you should be able to ssh to the board with following.

```
ssh pi@navio.local
```

The default password is ```raspberry```.

## Setup the ssh key (optional)
You can copy your public key to the board to avoid typing the password every time you ssh to it.

## Apt upgrade and expandfs
You will need to upgrade the OS. In a terminal connected to the board, run the following.

```
sudo apt-get update && sudo apt-get dist-upgrade
```

This may take a while. Then, you can install any packages you need via ```apt``` or ```pip3```. After that, you will need to expand the file system.

```
sudo raspi-config --expand-rootfs
```

After this, reboot the board. Please also see Navio2 doc for more information. 

## Install new arducopter binary
In a terminal connected with the board, run the following.

```
sudo mkdir -p /opt/ardupilot/navio2/arducopter-4.3/bin/
```

Now, download the arducopter binary and copy it into the ```bin``` folder we have created. Next, you will need to update the symbolic link to use the new binary.

```
sudo rm /etc/alternatives/arducopter
sudo ln -s /opt/ardupilot/navio2/arducopter-4.3/bin/arducopter /etc/alternatives/arducopter
```

## Specify Launch options of arducopter
Modify launch options of arducopter. Update ```/etc/default/arducopter``` with the following lines.

```
TELEM1="-A udp:127.0.0.1:14650"
ARDUPILOT_OPTS="$TELEM1"
```

Note there is a similar ```/etc/default/ardupilot``` file, but we are trying to modify the ```arducopter``` file here. 

## Update the apm.launch file
Update ```/opt/ros/noetic/share/mavros/launch/apm.launch``` with the following lines.

```
<launch>
	<!-- vim: set ft=xml noet : -->
	<!-- example launch script for ArduPilot based FCU's -->

	<arg name="fcu_url" default="udp://:14650@" />
	<arg name="gcs_url" default="udp://:14551@192.168.1.6:14550" />
	<arg name="tgt_system" default="1" />
	<arg name="tgt_component" default="1" />
	<arg name="log_output" default="screen" />
	<arg name="fcu_protocol" default="v2.0" />
	<arg name="respawn_mavros" default="false" />

	<include file="$(find mavros)/launch/node.launch">
		<arg name="pluginlists_yaml" value="$(find mavros)/launch/apm_pluginlists.yaml" />
		<arg name="config_yaml" value="$(find mavros)/launch/apm_config.yaml" />

		<arg name="fcu_url" value="$(arg fcu_url)" />
		<arg name="gcs_url" value="$(arg gcs_url)" />
		<arg name="tgt_system" value="$(arg tgt_system)" />
		<arg name="tgt_component" value="$(arg tgt_component)" />
		<arg name="log_output" value="$(arg log_output)" />
		<arg name="fcu_protocol" value="$(arg fcu_protocol)" />
		<arg name="respawn_mavros" value="$(arg respawn_mavros)" />
	</include>
</launch>
```

Note that ```14650``` matches the port specified in the ```/etc/default/arducopter``` file. ```192.168.1.6:14550``` matches the ip and port of the GCS used.

## Mavros service
Create a new file ```/lib/systemd/system/mavros.service``` with the following lines.

```
[Unit]
Description=mavros 

[Service]
Type=simple
ExecStart=/bin/bash -c "source /opt/ros/noetic/setup.bash; /usr/bin/python3 /opt/ros/noetic/bin/roslaunch mavros apm.launch"
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## Enable Services
Now, you can enable services to make it automatically started with the system.

```
sudo systemctl enable mavros.service
sudo systemctl enable arducopter.service
```

If you want to stop the service temporarily, run the following.

```
sudo systemctl stop arducopter.service
```