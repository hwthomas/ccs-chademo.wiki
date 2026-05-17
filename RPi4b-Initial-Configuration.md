# Installation on Raspberry Pi
These instructions assume the use of a Raspberry Pi 4b, which has adequate power to run a desktop OS and the 64-bit OS.

Download the OS onto a clean 16/32Gb SD card using instructions from  

https://www.raspberrypi.com/software/operating-systems/
  
Either the desktop (GUI) or Lite (command prompt) boot may be selected. The GUI version is perhaps easiest to start with (even though it will be used only with the command prompt), as it comes with python3, Samba, git, etc already installed. The 'Lite' version does not. Also, as of Jan 2026, RPiOS is available based on Debian 12 (Bookworm), or Debian 13 (Trixie).  Currently (May, 2026), there is a fault with the kernel CAN drivers in Trixie, so if a hardware CAN board is being used to talk to a car, use the Bookworm distribution.

In `raspi-config` enable SSH, in order to work remotely (in terminal mode) on the RPi, and, for the CAN interface, enable SPI.  
  
As CAN-bus communications to the car will be used, a CAN interface (such as the Waveshare RS485 CAN HAT ~ £15) will be needed.
  
A quick note about keeping the system up-to-date.  Regular linux users won't need to be reminded, but it's repeated here because I _still_ keep getting caught out if the RPi hasn't got ntp set up.  This means that when instructions say 'update the system', apt _won't_ update unless the time is correct. Set the time manually as follows:-   
  
```  
        sudo timedatectl set-ntp false
        sudo timedatectl set-time "2025-12-25 10:15:00"    # example format for Xmas day 2025
        timedatectl status   # check time
   
        sudo apt update
        sudo apt upgrade     # update/upgrade the system, before adding new packages as below  
```
Install wireshark
```
	sudo apt-get install wireshark
```
Choose "yes" for the question whether other users shall be able to trace network traffic.

Install tcpdump, to be able to log the network traffic in background:
```
    sudo apt-get install tcpdump
```


Clone these github repositories, and compile the open-plc-utils and the OpenV2Gx EXI decoder/encoder:  
  
``` 
    cd $home
    mkdir github
    cd github
    git clone https://github.com/uhi22/pyPlc
    git clone https://github.com/qca/open-plc-utils
    git clone http://github.com/uhi22/OpenV2Gx
    
    cd open-plc-utils
    make 
    cd ../OpenV2Gx/Release
    make  
```
(this may take some minutes)  
  
In case you later change something in the code, use `make all` to build again.  

Test the EXI decoder/encoder  

```
     cd $home/github/OpenV2Gx/Release
     ./OpenV2G.exe DD809a0010d0400000c800410c8000
     ./OpenV2G.exe EDB_5555aaaa5555aaaa
```
This should run without error and show the decoded/encoded data in the command window.  
The open-plc-utils commands are described in  [[Qualcomm AR7420 Homeplug Modem Modification]]

## Python Virtual environments

Note: both the current RPiOS (either debian trixie, post-Nov 2025, or bookworm, pre-Nov 2025) require virtual environments to be set up for unmanaged python packages.  One convenient way of doing this is as follows. 

```
    mkdir ~/.venv                     # create hidden directory .venv under ~/ for all virtual environments
    python3 -m venv ~/.venv/ccs-env   # create virtual environment ccs-env in ~/.venv
    ln -s ~/.venv/ccs-env/bin/activate ~/ccs-env    # make a link 'ccs-env' to activate the environment  
    
    source ~/ccs-env                  # activate the environment 'ccs-env' from any other directory via the link
``` 
Activating a virtual environment changes the command prompt (myprompt$) to show the active environment in parentheses, eg  

```
   (ccs-env)myprompt$
```  

although this will _not_ be shown (even though assumed) in any command lines shown below  

## Python installation checks ##

Check python version
    `python --version`

Pcap-ct requires Python >= 3.8
  

Install the python library for accessing the network interface.  Also for the superuser (otherwise the import pcap fails).  
  
```  
    cd $home/github/pyPlc
    python -m pip install --upgrade pcap-ct
```
  
### Give python interpreter the ability to do some things with root permissions ###

First, find the binary that `python` ultimately points to:  

```which python`     # returns eg  `~/.venv/ccs/bin/python```
  
This will be a link, or series of links, via the virtual environment eg  `/home/username/.venv/ccs/bin/python`

Follow these links to the actual python binary  

```  
    ls -al ~/.venv/ccs/bin | grep python
    python  ->  python3  ->  /usr/bin/python3 -> /usr/bin/python3.11  
```    
Give python the permission to access the raw ethernet traffic,  
  
```  
    $sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/python3.11`  
```  

Try-out whether python is able to sniff ethernet packets: (needs the above root permission)   
 
``` 
    cd $home/github/pyPlc/tests
    python test_pcap.py  
```
This should run through loops 0 to 9.

Try-out the cooperation of Python with the EXI encoder/decoder:  

```
    python exiConnector.py
```
This should run some decoder/encoder tests and report in the end "Number of fails: 0".

Copy the pyPlc/doc/pyPlc.ini.template into the same directory as pyPlc.py, and rename it to pyPlc.ini. Edit the settings in this file as you need.

Make some files executable:  

```
    chmod 744 c55*
    chmod 744 pevNoGui.py
    chmod 744 evseNoGui.py
    chmod 744 starter.sh
```
  

## RPiOS Network management

With standard settings, RPiOS uses NetworkManager to manage the network for all interfaces (eth, wlan, can-bus...), but it also installs systemd-networkd as an alternative.  The Homeplug connection between the CCS charger and car uses an Ethernet/Homeplug modem (the AR7420) as a dedicated link, and this must not be disturbed by standard DHCP and DNS network management traffic. Consequently, it is advisable to restrict NetworkManager to the WiFi (wlan0) connection only.  A separate connection (call it 'ccs') can then be used for the Homeplug link on the ethernet interface.  
  
First, check which interfaces NetworkManager is handling (and what they are called):  

```
1.  nmcli device status
    DEVICE         TYPE      STATE         CONNECTION  
    wlan0          wifi      connected     MyWifi 
    eth0           ethernet  connected     ccs         (device name may be end0, etc)       
```

2. Setup a new 'ccs' connection  
```
    nmcli con add connection.interface-name eth0 type ethernet connection.id ccs
```
3. This creates a new `/etc/NetworkManager/system-connections/ccs.nmconnection` entry

4. Edit this file, to disable the ipv4 eth0 mode of operation, and set [ipv6] details
  
```
    [ipv4]
    method=disabled
    [ipv6]
    method=link-local                  (or method=manual, if using fixed ip addresses)
    addr-gen-mode=stable-privacy       (   address1=fe80::e0  eg for a local address )

```
5. Restart NetworkManager, and bring up ccs connection    
```
    sudo systemctl restart NetworkManager  
    sudo nmcli con up ccs
```  
6. Check NetworkManager status for new connection:
```
    nmcli device status
    DEVICE         TYPE      STATE         CONNECTION  
    wlan0          wifi      connected     MyWifi 
    eth0           ethernet  connected     ccs        
```

As a first test, use the simulation mode (no need for modems or other hardware).  
Start the EVSE in simulation mode `sudo python pyPlc.py E S`  
Open a second console window, and start here the PEV in simulation mode
`sudo python pyPlc.py P S`  
We should see how the EVSE and PEV are talking to each other.  

If you have 2 RPi with the EVSE and PEV HomePlug modems installed, it is straightforward to set manual [ipv6] addresses into each ccs connection, and ping one RPi from the other.  Set the [ipv6] sections as follow:-  
``` 
    [ipv6]
    method=manual
    address1=fe80::e1            # for EVSE, or address1=fe80::e2 for PEV

    ping -6 -I eth0 fe80::e2     # from EVSE, or vice versa
```  
  
Then try the previous test, on separate EVSE and PEV RPi's, to see how the EVSE and PEV talk via the HomePlug connection.

## Sudo-less run of pyPLC

The access to the ethernet raw data requires sudo. To avoid this, the following setting may help:
- Find out the path of python: `which python`. This gives something like **/usr/bin/python**
- Find out the "real" name of the python. The above `/usr/bin/python` may be a link, but we need the location where it points to.  
  
`ls -al /usr/bin | grep python`      **python -> python3** ; **python3 -> python3.11**

This shows that python is a link to python3, and python3 is a link to python3.11, and this is the real file.  
- Give python the permission to access the raw ethernet traffic,  
  
  `sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/python3.11`  

(discussed in https://github.com/SmartEVSE/SmartEVSE-3/issues/25#issuecomment-1563519025)
- When this was done, the `python pyPlc.py E` etc work without `sudo`.

## Auto-start of the PEV software

Use case: You use a RaspberryPi in the car, and want to start the charging software just by powering-up the Raspberry.

(Based on https://gist.github.com/emxsys/a507f3cad928e66f6410e7ac28e2990f)

We want to run the pevNoGui.py as superuser automatically after startup. To achieve this, we create a service, which we give the name "pev".

```
	cd /lib/systemd/system/
	sudo nano pev.service
```

In this file, we write the following, to configure the new service:

```
	[Unit]
	Description=The PEV.
	After=multi-user.target

	[Service]
	Type=simple
	ExecStart=/home/pi/myprogs/pyPLC/starter.sh
	Restart=always

	[Install]
	WantedBy=multi-user.target
```

Finally we configure the attributes of the service, change the starter shell file to be executable, reload the service configuration and enable and start
the service:

```
	sudo chmod 644 /lib/systemd/system/hello.service
	chmod +x /home/pi/pyPlc/starter.sh
	sudo systemctl daemon-reload
	sudo systemctl enable pev.service
	sudo systemctl start pev.service
```

To stop the service:
```
	sudo systemctl stop pev.service
```

To view the log of the service, run
- `journalctl --unit=pev` or
- `journalctl -f -u pev.service`
- `journalctl -u pev --since "5 min ago"`
To follow new messages:
- `journalctl -f`

More possibilities are shown in https://wiki.archlinux.org/title/Systemd/Journal.

The service log will grow very large, because it contains the complete communication during the charging session. To avoid filling the disk space with old logs, we may want to limit the size. One option is explained at https://got-tty.org/journalctl-via-journald-conf-die-loggroesse-definierenDo:
`nano /etc/systemd/journald.conf` and set the settings

```
	SystemMaxUse=500M
	SystemMaxFileSize=100M
```
The first value defines the overall disk space which is used by the service logs. The second value specifies the maximum size of a single log file.


The next time we power-up the pi, even without a HDMI display and keyboard connected, the OLED should show the charge progress now.
Using an RaspberryPi 3 without additional startup time optimization, the time from power-on until the start of SLAC is ~21 seconds.



### Further optimizations
To automatically create pcap network traces and log files, celeron55 developed some shell scripts, see https://github.com/celeron55/pyPLC
Concept:
* The starter.sh is started either by the user in the foreground by running c55_pev_foreground.sh, or the starter.sh is started by the
systemd, when the service is started by the user by running c55_service_pev.sh.
* The starter.sh creates a directory for the log files: pyPLC/logs
* The starter.sh defines log file names, which start with the date and time. One log file for the pyPlc itself, and one for the tcpdump.pcap.
* The starter.sh starts the tcpdump in the background, and afterwards the pyPlc.
* The stdout of the pyPlc is distributed by tee to the log file and to the console/journal.
* The pyPlc is configured to terminate when the plug is pulled.
* When the pyPlc terminates, the starter.sh stops the tcpdump.


Using environment variables for services:
https://www.baeldung.com/linux/systemd-services-environment-variables


## Disable Network Manager for the ethernet port

With standard settings, the Raspberry tries to find an internet connection on the ethernet port, this means it tries to do things like DHCP and RouterSolicitation. This procedure may disturb the communication between the PEV and EVSE. That's why it is recommended to forbid the Network Manager to care for the eth0.

Discussion: https://openinverter.org/forum/viewtopic.php?p=56342#p56342

Solution ideas: https://stackoverflow.com/questions/5321380/disable-network-manager-for-a-particular-interface or https://access.redhat.com/documentation/de-de/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/configuring-networkmanager-to-ignore-certain-devices_configuring-and-managing-networking Todo: which is the correct way on the raspberry?

Further discussion:
https://openinverter.org/forum/viewtopic.php?p=56434#p56434

1. Setup a new connection in NetworkManager  
```
    nmcli con add connection.interface-name eth0 type ethernet connection.id ccs
```
2. This creates a new `/etc/NetworkManager/system-connections/ccs.nmconnection`  

3. Edit this file, to have
```
    [ipv4]
    method=disabled
    [ipv6]
    addr-gen-mode=stable-privacy
    method=link-local
```
4. Restart the NetworkManager
5. nmcli con up CCS
6. Check which connection the NetworkManager sees:
```
    nmcli device status
    DEVICE         TYPE      STATE         CONNECTION  
    wlan0          wifi      connected     My wifi 
    eth0           ethernet  connected     CCS        
```

If (like in uhi's case) the Raspberry says for nmcli something like "The network manager is not executed.", then this should be also fine,
because it should not disturb the communication in this case.

## Nice-to-have: Password-less SSH connection from the Windows notebook to the Pi

https://strobelstefan.org/2019/10/16/zugriff-via-ssh-ohne-passworteingabe-anmeldung-erfolgt-durch-ausgetauschten-ssh-schluessel/
- Windows: C:\Program Files\PuTTY\puttygen.exe
- Windows: store the public and private key into local drive
- Pi: create a new file in $home/.ssh, with name "authorized_keys".
- Pi: copy the public key into this file
- Windows: Putty
- enter host name of the Pi
- in connection->Data, enter user name (default: pi)
- in connection->SSH->Auth, browse to the private key generated above.
- in session, give a name for the session, and click "safe" to store the connection settings
- next time, the connection to the pi works just by clicking the saved session.
