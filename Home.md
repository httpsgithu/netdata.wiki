Welcome to the netdata wiki!
Skip to content
This repository
Search
Pull requests
Issues
Marketplace
Gist
 @PowerOlive
 Sign out
 Unwatch 931
  Star 22,000
 Fork 1,745 firehol/netdata
 Code  Issues 232  Pull requests 12  Projects 5  Wiki Insights 
EditNew Page
Installation
Costa Tsaousis edited this page 15 days ago · 153 revisions
 Pages 87
General

Home
Why netdata?
Installation
Command Line Options
Configuration
Log Files
Tracing Options
Running Netdata

Performance
Memory Requirements
Special Uses

netdata for IoT
lower netdata resource utilization
high performance netdata
netdata public on the internet
Notes on memory management

Memory deduplication
half netdata memory requirements
netdata virtual memory size
Database Replication and Mirroring

Replication Overview
monitoring ephemeral nodes
Use netdata to monitor auto-scaled cloud servers.
netdata proxies
Streaming netdata metrics between netdata servers.
Backends 
archiving netdata collected metrics to a time-series database

netdata-backends
graphite, opentsdb, kairosdb, influxdb, elasticsearch, blueflood
netdata with prometheus
Health monitoring - Alarms 
alarms and alarm notifications in netdata

Overview
Reference
reference for writing alarms
Examples
simple how-to for writing alarms
Notifications Configuration
web notifications
emails
discordapp.com
messagebird.com
pagerduty.com
pushbullet.com
pushover.net
slack.com
telegram.org
twilio.com
health API calls
troubleshooting alarms
Netdata Registry

mynetdata Menu Item
Monitoring Info

Monitoring web servers 
The spectacles of a web server log file
monitoring ephemeral containers
Use netdata to monitor auto-scaled containers.
monitoring systemd services
monitoring cgroups
Use netdata to monitor containers and virtual machines.
monitoring IPMI
Use netdata to monitor enterprise server hardware
Monitoring disks
Monitoring Go Applications
Netdata Badges

Generating Badges
Data Collection

Add more charts to netdata
Internal Plugins
External Plugins
statsd
Binary Modules

Apps Plugin
fping Plugin
Python Modules

How to write new module
apache
apache_cache
bind_rndc
cpuidle
cpufreq
dns_query_time
dovecot
elasticsearch
exim
fail2ban
freeradius
go_expvar
haproxy
hddtemp
ipfs
isc_dhcpd
mdstat
memcached
mongodb
mysql
nginx
nsd
ovpn_status_log
phpfpm
postfix
postgres
rabbitmq
redis
retroshare
sensors
squid
smartd_log
tomcat
varnish
web_log
Node.js Modules

General Info - node.d
named.node.js
sma_webbox.node.js
snmp.node.js
BASH Modules

General Info - charts.d
ap.chart.sh
apache.chart.sh
cpufreq.chart.sh
example.chart.sh
mysql.chart.sh
nginx.chart.sh
nut.chart.sh
opensips.chart.sh
phpfpm.chart.sh
postfix.chart.sh
sensors.chart.sh
squid.chart.sh
tomcat.chart.sh
API Documentation

REST API v1
Obsolete REST API pre-v1
Receiving netdata metrics from shell scripts
Web Dashboards

Overview
Chart Libraries

Dygraph
EasyPieChart
Gauge.js
jQuery Sparkline
Peity
Custom Dashboards

Learn how to create dashboards with charts from one or more netdata servers!
Running behind another web server

Running behind nginx
Running behind apache
Running behind lighttpd
Running behind caddy
Donations

Donations netdata has received
Blog

December, 2016

Linux console tools, fail to report per process CPU usage properly
April, 2016

netdata v1.1.0 released

You should install QoS on all your servers (Linux QoS for humans)

Monitor application bandwidth with Linux QoS (Good to do it, anyway)

Monitoring SYNPROXY (Linux TCP Anti-DDoS)
March, 2016

Article: Introducing netdata (the design principles of netdata)
Other monitoring tools
Clone this wiki locally


https://github.com/firehol/netdata.wiki.git
 Clone in Desktop
image10

Great! You are going to install netdata!

Linux:

You can install the latest release of netdata, using your package manager in

Arch Linux (sudo pacman -S netdata)
Gentoo Linux (sudo emerge --ask netdata)
Solus Linux (sudo eopkg install netdata)
One line installation, on any modern Linux system 
(the suggested way of installing the latest netdata) 
  
:hash:  bash <(curl -Ss https://my-netdata.io/kickstart.sh) 
  
(do not sudo this command, it will do it by itself as needed)

Linux 64bit, pre-built static binary installation 
for any Linux distro, any kernel version - for Intel/AMD 64bit hosts. 
  
:hash:  bash <(curl -Ss https://my-netdata.io/kickstart-static64.sh) 
  
(do not sudo this command, it will do it by itself as needed; the target system does not need bash installed, check below for instructions to run it without bash)

Linux, install from source, by hand
semi-automatic, with more details about the steps involved and actions taken.

Non-Linux:

Install from source, on FreeBSD
Install from source, on pfSense
Enable netdata on FreeNAS Corral
Install from source, on Mac OS X
Linux one liner

For all Linux systems, you can use this one liner to install the git version of netdata:

# basic netdata installation
bash <(curl -Ss https://my-netdata.io/kickstart.sh)

# or

# install required packages for all netdata plugins
bash <(curl -Ss https://my-netdata.io/kickstart.sh) all
The above:

detects the distro and installs the required system packages for building netdata (will ask for confirmation)
downloads the latest netdata source tree to /usr/src/netdata.git.
installs netdata by running ./netdata-installer.sh from the source tree.
installs netdata-updater.sh to cron.daily, so your netdata installation will be updated daily (you will get a message from cron only if the update fails).
The kickstart.sh script passes all its parameters to netdata-installer.sh, so you can add more parameters to change the installation directory, enable/disable plugins, etc (check below).

For automated installs, append a space + --dont-wait to the command line.

x86_64 pre-built binary for any Linux

You can install a pre-compiled static binary of netdata for any Intel/AMD 64bit Linux system (even those that don't have a package manager, like CoreOS, CirrOS, busybox systems, etc). You can also use these packages on systems with broken or unsupported package managers.

To install the latest version use this:

bash <(curl -Ss https://my-netdata.io/kickstart-static64.sh)
If your shell fails to handle the above one liner, do this:

# download the script with curl
curl https://my-netdata.io/kickstart-static64.sh >/tmp/kickstart-static64.sh

# or, download the script with wget
wget -O /tmp/kickstart-static64.sh https://my-netdata.io/kickstart-static64.sh

# run the downloaded script (any sh is fine, no need for bash)
sh /tmp/kickstart-static64.sh
The static builds install netdata at /opt/netdata.
The static binary files are kept in this repo: https://github.com/firehol/binary-packages

Download any of the .run files, and run it. These files are self-extracting shell scripts built with makeself.

The target system does not need to have bash installed.

The same files can be used for updates too.

For automated installs, append a space + --dont-wait to the kickstart-static64.sh command line.

Linux by hand

To install the latest git version of netdata, please follow these 2 steps:

Prepare your system

Install the required packages on your system.

Install netdata

Download and install netdata. You can also update it the same way.

1. Prepare your system

Try our experimental automatic requirements installer (no need to be root). This will try to find the packages that should be installed on your system to build and run netdata. It supports most major Linux distributions released after 2010:

Alpine Linux and its derivatives (you have to install bash yourself, before using the installer)
Arch Linux and its derivatives
Gentoo Linux and its derivatives
Debian Linux and its derivatives (including Ubuntu, Mint)
Fedora and its derivatives (including Red Hat Enterprise Linux, CentOS, Amazon Machine Image)
SuSe Linux and its derivatives (including openSuSe)
SLE12 Must have your system registered with Suse Customer Center or have the DVD. See #1162
Install the packages for having a basic netdata installation (system monitoring and many applications, without mysql / mariadb, postgres, named, hardware sensors and SNMP):

curl -Ss 'https://raw.githubusercontent.com/firehol/netdata-demo-site/master/install-required-packages.sh' >/tmp/kickstart.sh && bash /tmp/kickstart.sh -i netdata
Install all the required packages for monitoring everything netdata can monitor:

curl -Ss 'https://raw.githubusercontent.com/firehol/netdata-demo-site/master/install-required-packages.sh' >/tmp/kickstart.sh && bash /tmp/kickstart.sh -i netdata-all
If the above do not work for you, please open a github issue with a copy of the message you get on screen. We are trying to make it work everywhere (this is also why the script reports back success or failure for all its runs).

This is how to do it by hand:

# Debian / Ubuntu
apt-get install zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autoconf-archive autogen automake pkg-config curl

# Fedora
dnf install zlib-devel libuuid-devel libmnl-devel gcc make git autoconf autoconf-archive autogen automake pkgconfig curl findutils

# CentOS / Red Hat Enterprise Linux
yum install autoconf automake curl gcc git libmnl-devel libuuid-devel lm_sensors make MySQL-python nc pkgconfig python python-psycopg2 PyYAML zlib-devel
Please note that for RHEL/CentOS you might need EPEL.

Once netdata is compiled, to run it the following packages are required (already installed using the above commands):

package	description
libuuid	part of util-linux for GUIDs management
zlib	gzip compression for the internal netdata web server
netdata will fail to start without the above.

netdata plugins and various aspects of netdata can be enabled or benefit when these are installed (they are optional):

package	description
bash	for shell plugins and alarm notifications
curl	for shell plugins and alarm notifications
iproute	for monitoring Linux QoS
python	for most of the external plugins
python-yaml	for parsing python.d.plugin configuration
(netdata ships one version for python2 and python3)
python-mysqldb	used for monitoring mysql databases
python-psycopg2	used for monitoring postgres databases
python-pymongo	used for monitoring mongodb databases
nodejs	used for node.js plugins for monitoring named and SNMP devices
lm_sensors	for monitoring hardware sensors
libmnl	for collecting netfilter metrics
netcat	for shell plugins to collect metrics from remote systems
netdata will greatly benefit if you have the above packages installed.

2. Install netdata

Do this to install and run netdata:

# download it - the directory 'netdata' will be created
git clone https://github.com/firehol/netdata.git --depth=1
cd netdata

# run script with root privileges to build, install, start netdata
./netdata-installer.sh
If you don't want to run it straight-away, add --dont-start-it option.

If you don't want to install it on the default directories, you can run the installer like this: ./netdata-installer.sh --install /opt. This one will install netdata in /opt/netdata.

Once the installer completes, the file /etc/netdata/netdata.conf will be created (if you changed the installation directory, the configuration will appear in that directory too).

You can edit this file to set options. One common option to tweak is history, which controls the size of the memory database netdata will use. By default is 3600 seconds (an hour of data at the charts) which makes netdata use about 10-15MB of RAM (depending on the number of charts detected on your system). Check Memory Requirements.

To apply the changes you made, you have to restart netdata.

starting netdata at boot

In the system directory you can find scripts and configurations for the various distros.

systemd

The installer already installs netdata.service if it detects a systemd system.

To install netdata.service by hand, run:

# stop netdata
killall netdata

# copy netdata.service to systemd
cp system/netdata.service /etc/systemd/system/

# let systemd know there is a new service
systemctl daemon-reload

# enable netdata at boot
systemctl enable netdata

# start netdata
systemctl start netdata
init.d

In the system directory you can find netdata-lsb. Copy it to the proper place according to your distribution documentation. For Ubuntu, this can be done via running the following commands as root.

# copy the netdata startup file to /etc/init.d
cp system/netdata-lsb /etc/init.d/netdata

# make sure it is executable
chmod +x /etc/init.d/netdata

# enable it
update-rc.d netdata defaults
openrc (gentoo)

In the system directory you can find netdata-openrc. Copy it to the proper place according to your distribution documentation.

CentOS / Red Hat Enterprise Linux

For older versions of RHEL/CentOS that don't have systemd, an init script is included in the system directory. This can be installed by running the following commands as root.

# copy the netdata startup file to /etc/init.d
cp system/netdata-init-d /etc/init.d/netdata

# make sure it is executable
chmod +x /etc/init.d/netdata

# enable it
chkconfig --add netdata
There have been some recent work on the init script, see PR https://github.com/firehol/netdata/pull/403

other systems

You can start netdata by running it from /etc/rc.local or equivalent.

log-rotation

The installer, when run as root, will install /etc/logrotate.d/netdata.

Updating netdata after its installation

Manual update

Method 1: netdata-updater.sh

netdata-installer.sh generates netdata-updater.sh upon any successful installation
You can use this script to update your netdata installation with the same options you used to install it in the first place.

# go to the git downloaded directory
cd /path/to/git/downloaded/netdata

# run the updater
./netdata-updater.sh
Netdata will be restarted with the new version.

Method 2: git pull

You can also update netdata to the latest version by hand, using this:

# go to the git downloaded directory
cd /path/to/git/downloaded/netdata

# download the latest version
git pull

# rebuild it, install it, run it
./netdata-installer.sh
Netdata will be restarted with the new version.

Auto-update

Please, consider the risks of running an auto-update. Something can always go wrong. Keep an eye on your installation, and run a manual update if something ever fails.

You can call netdata-updater.sh from a cron-job. A successful update will not trigger an email from cron.

# Edit your cron-jobs
crontab -e

# add a cron-job at the bottom. This one will update netdata every day at 6:00AM:
# update netdata
0 6 * * * /path/to/git/downloaded/netdata/netdata-updater.sh
Working with netdata

You can start netdata by executing it with /usr/sbin/netdata (the installer will also start it).

You can stop netdata by killing it with killall netdata. You can stop and start netdata at any point. Netdata saves on exit its round robbin database to /var/cache/netdata so that it will continue from where it stopped the last time.

Access to the web site, for all graphs, is by default on port 19999, so go to:

http://127.0.0.1:19999/
You can get the running config file at any time, by accessing http://127.0.0.1:19999/netdata.conf.

Uninstalling netdata

The script netdata-installer.sh generates another script called netdata-uninstaller.sh.

To uninstall netdata, run:

cd /path/to/netdata.git
./netdata-uninstaller.sh --force
The uninstaller will ask you to confirm all deletions.

Other Systems

We are trying to collect all the information about netdata package maintainers at issue 651. So, please have a look there for ASUSTOR NAS, OpenWRT, ReadyNAS, etc.

FreeBSD

You can install netdata from ports or packages collection.

This is how to install the latest netdata version from sources on FreeBSD:

# install required packages
pkg install bash e2fsprogs-libuuid git curl autoconf automake gcc pkgconf pidof

# download netdata
git clone https://github.com/firehol/netdata.git --depth=1

# install netdata in /opt/netdata
cd netdata
./netdata-installer.sh --install /opt
pfSense

To install netdata on pfSense run (change platform and versions according to your environment):

pkg install pkgconf
pkg add http://pkg.freebsd.org/FreeBSD:10:amd64/latest/All/e2fsprogs-libuuid-1.43.4.txz
pkg add http://pkg.freebsd.org/FreeBSD:10:amd64/latest/All/netdata-1.5.0.txz
More information can be found in https://doc.pfsense.org/index.php/Installing_FreeBSD_Packages. If you experience an issue with /usr/bin/install absense, update pfSense or use workaround from https://redmine.pfsense.org/issues/6643

To start netdata manually run:

rehash
netdata -P /var/run/netdata.pid
FreeNAS

On FreeNAS-Corral-RELEASE (>=10.0.3), netdata is pre-installed.

To use netdata, the service will need to be enabled and started from the FreeNAS CLI.

To enable the netdata service:

service netdata config set enable=true
To start the netdata service:

service netdata start
macOS

Initial macOS support was introduced with PR #1419. It still has limited charts, but external plugins do work.

This is how to install netdata on macOS:

# install Xcode Command Line Tools
xcode-select --install
click Install in the software update popup window, then

# install HomeBrew package manager
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# install required packages
brew install ossp-uuid autoconf automake pkg-config

# download netdata
git clone https://github.com/firehol/netdata.git --depth=1

# install netdata in ~/opt/netdata
cd netdata
./netdata-installer.sh --install ~/opt
Alpine 3.x

Execute these commands to install netdata in Alpine Linux 3.x:

# install required packages
apk add alpine-sdk bash curl zlib-dev util-linux-dev libmnl-dev gcc make git autoconf automake pkgconfig python logrotate

# if you plan to run node.js netdata plugins
apk add nodejs

# download netdata - the directory 'netdata' will be created
git clone https://github.com/firehol/netdata.git --depth=1
cd netdata


# build it, install it, start it
./netdata-installer.sh


# make netdata start at boot
echo -e "#!/usr/bin/env bash\n/usr/sbin/netdata" >/etc/local.d/netdata.start
chmod 755 /etc/local.d/netdata.start

# make netdata stop at shutdown
echo -e "#!/usr/bin/env bash\nkillall netdata" >/etc/local.d/netdata.stop
chmod 755 /etc/local.d/netdata.stop

# enable the local service to start automatically
rc-update add local
Synology

Login into DSM

Package Center > Settings > Package Sources
Add http://packages.synocommunity.com/
Community > Install Debian Chroot
ssh to diskstation as root

/var/packages/debian-chroot/scripts/start-stop-status chroot
apt-get install zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autogen automake pkg-config
continue install from this (chroot) prompt
netdata

© Copyright 2016-2017, Costa Tsaousis costa@tsaousis.gr, released under GPL v3+

Twitter Follow analytics
Contact GitHub API Training Shop Blog About
© 2017 GitHub, Inc. Terms Privacy Security Status Help
