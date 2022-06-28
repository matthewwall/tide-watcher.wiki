# Recipes for setting up the data collection system.

There are two servers:  collector and aggregator.

* Collection server.  This machine collects data from one or more sensors, such as weather station, ultrasonic sensor, etc.  It includes weewx (data collection).

* Aggregation server.  This machine is the destination for data from one or more data collectors.  It includes influxdb (timeseries data storage), grafana (plots and dashboards), and eyesee (image and timelapse browsing).

The following sections contain the recipes and configurations for the components installed on the collector and aggregator.

## basic packages
```
# for debian systems
apt install sudo
sudo apt install aptitude parted
sudo apt install rsync screen postfix htop
sudo apt install lm-sensors net-tools curl wget
sudo apt install emacs-nox
sudo apt install git
```

## basic system setup
```
# get rid of useless spewage
sudo mv /etc/motd /etc/motd-orig

# send root mail to a collective location
echo root-mail@example.com | sudo tee -a /root/.forward
```

## additional storage

```
# data disk
sudo parted -s -a optimal /dev/sdb mklabel gpt
sudo parted -s -a optimal /dev/sdb mkpart primary 0% 100%
sudo mkfs -t ext4 /dev/sdb1
sudo mkdir /data
echo "UUID=14032f10-18de-44f2-98fb-63a7c7fdd7d3 /data ext4 errors=remount-ro 0 0" | sudo tee -a /etc/fstab

# backup disk
sudo parted -s -a optimal /dev/sdc mklabel gpt
sudo parted -s -a optimal /dev/sdc mkpart primary 0% 100%
sudo mkfs -t ext4 /dev/sdc1
sudo mkdir /backup
echo "UUID=5174068d-28eb-4d56-a5df-1035b3717bfb /backup ext4 errors=remount-ro 0 0" | sudo tee -a /etc/fstab

# mount everything
sudo mount -a
```

## time server
```
sudo apt install openntpd
sudo cp -p /etc/openntpd/ntpd.conf /etc/openntpd/ntpd.conf-orig
echo "listen on *" | sudo tee -a /etc/openntpd/ntpd.conf
sudo systemctl stop openntpd
sudo systemctl start openntpd
```

## rsyslog server

/etc/rsyslog.d/10-rsyslog-server.conf
```
# rsyslog psychemag remote log setup

# Receive logs using tcp or udp

$ModLoad imudp
$UDPServerRun 514

$ModLoad imtcp
$InputTCPServerRun 514

# Remote logs go into a separate directory for each client.  These are the
# files on a regular redhat host.  Use that same pattern when storing files
# to local storage.

$template DYNkernel,"/data/rsyslog/%HOSTNAME%/kernel"
$template DYNmessages,"/data/rsyslog/%HOSTNAME%/messages"
$template DYNsecure,"/data/rsyslog/%HOSTNAME%/secure"
$template DYNmaillog,"/data/rsyslog/%HOSTNAME%/maillog"
$template DYNcron,"/data/rsyslog/%HOSTNAME%/cron"
$template DYNspooler,"/data/rsyslog/%HOSTNAME%/spooler"
$template DYNboot,"/data/rsyslog/%HOSTNAME%/boot.log"
$template DYNsystemd,"/data/rsyslog/%HOSTNAME%/systemd"
$template DYNjournald,"/data/rsyslog/%HOSTNAME%/journald"
$template DYNapp,"/data/rsyslog/%HOSTNAME%/%PROGRAMNAME%.log"

# save all of the logs to local storage
if $syslogfacility-text == 'kern' then ?DYNkernel
else if $syslogfacility-text == 'authpriv' then ?DYNsecure
else if $syslogfacility-text == 'mail' then -?DYNmaillog
else if $syslogfacility-text == 'cron' then ?DYNcron
else if $syslogfacility-text == 'uucp' then ?DYNspooler
else if $syslogfacility-text == 'news' then ?DYNspooler
else if $syslogfacility-text == 'local7' then ?DYNboot
else if $programname == 'systemd' then ?DYNsystemd
else if $programname == 'systemd-logind' then ?DYNsystemd
else if $programname startswith 'journal' then ?DYNjournald
else if $programname == 'nginx' then ?DYNapp
else if $programname == 'httpd' then ?DYNapp
else if $programname == 'gitlab' then ?DYNapp
else if $programname == 'influxd' then ?DYNapp
else if $programname == 'grafana-server' then ?DYNapp
else if $programname == 'confluence' then ?DYNapp
else if $programname == 'jira' then ?DYNapp
else ?DYNmessages

# stop here for everything other than the syslog server
:hostname,!isequal,"slrsvr" stop
```

/etc/logrotate.d/rsyslog-server
```
/data/rsyslog/*/kernel
/data/rsyslog/*/messages
/data/rsyslog/*/secure
/data/rsyslog/*/boot.log
/data/rsyslog/*/maillog
/data/rsyslog/*/cron
/data/rsyslog/*/spooler
/data/rsyslog/*/systemd
/data/rsyslog/*/journald
/data/rsyslog/*/*.log
{
  compress
  missingok
  weekly
  rotate 600
  dateext
  delaycompress
}
```

```
sudo mkdir /data/rsyslog
sudo systemctl stop rsyslog
sudo systemctl start rsyslog
```

## web server

```
# install nginx
sudo apt install nginx

# create a generic landing page
sudo rm /var/www/html/index.nginx-debian.html
INSTALL /var/www/html/index.html

# shutdown nginx while we reconfigure
sudo systemctl stop nginx

# configure site
sudo rm /etc/nginx/sites-enabled/default
sudo mv /etc/nginx/sites-available/default /etc/nginx/sites-available/default-orig
INSTALL /etc/nginx/sites-available/default
sudo ln -s ../sites-available/default /etc/nginx/sites-enabled/default
# create a place for configurations
sudo mkdir /etc/nginx/sub.d

# start nginx
sudo systemctl start nginx
```

## web server snippets

/etc/nginx/sub.d/grafana.sub
```
location /grafana/ {
  proxy_pass http://127.0.0.1:3000/;
  proxy_set_header Host $http_host;
}
```

/etc/nginx/sub.d/influxdb.sub
```
location /influx/ {
  proxy_pass http://127.0.0.1:8086/;
}
```

/etc/nginx/sub.d/eyesee.sub
```
location /eyesee/ {
  proxy_pass http://127.0.0.1:3002/;
}
```

```
# need fcgiwrap when using nginx as web server
sudo apt install fcgiwrap
sudo apt install libfcgi-perl
sudo apt install libcgi-pm-perl
```

Comment these lines in /etc/nginx/fastcgi_params
```
#fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
#fastcgi_param  DOCUMENT_ROOT      $document_root;
```



## netdata
```
mkdir /tmp/netdata
cd /tmp/netdata

# download pieces: kickstart script, static64 tarball, checksums
curl -s https://my-netdata.io/kickstart-static64.sh > kickstart-static64.sh
curl -s https://api.github.com/repos/netdata/netdata/releases/latest | grep "browser_download_url.*gz.run" | cut -d '"' -f 4 | wget -qi -
curl -s https://api.github.com/repos/netdata/netdata/releases/latest | grep "browser_download_url.*txt" | cut -d '"' -f 4 | wget -qi -

# install
sudo bash /tmp/netdata/kickstart-static64.sh --non-interactive --disable-telemetry --local-files /tmp/netdata/netdata-latest.gz.run /tmp/netdata/sha256sums.txt | sudo tee -a /var/log/netdata-install.log

sudo systemctl stop netdata

sudo mv /opt/netdata/etc/netdata/netdata.conf /opt/netdata/etc/netdata/netdata.conf-orig
NEW /opt/netdata/etc/netdata/netdata.conf

sudo mkdir /var/log/netdata
sudo chown netdata.netdata /var/log/netdata
sudo mkdir /var/lib/netdata
sudo chown netdata.netdata /var/lib/netdata
sudo mkdir /var/cache/netdata
sudo chown netdata.netdata /var/cache/netdata

sudo systemctl start netdata
```

```
[global]
  log directory = /var/log/netdata
  cache directory = /var/cache/netdata
  lib directory = /var/lib/netdata
  home directory = /var/cache/netdata
  debug log = /var/log/netdata/debug.log
  error log = /var/log/netdata/error.log
  access log = /var/log/netdata/access.log

[registry]
  enabled = no

[backend]
  enabled = yes
  destination = INFLUX_SERVER_NAME:2003
  hostname = HOSTNAME
```

## influxdb 1.x
```
# download and install
cd /tmp
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.8.10-static_linux_amd64.tar.gz
sudo tar xvfz /tmp/influxdb-1.8.10-static_linux_amd64.tar.gz -C /opt
sudo ln -s influxdb-1.8.10-1 /opt/influxdb

# create user and set permissions
sudo useradd --system influxdb
sudo mkdir /etc/influxdb
sudo mkdir /var/lib/influxdb
sudo mkdir /var/lib/influxdb/data
sudo mkdir /var/lib/influxdb/wal
sudo mkdir /var/lib/influxdb/meta
sudo chown -R influxdb.influxdb /var/lib/influxdb
sudo mkdir /var/log/influxdb
sudo chown -R influxdb.influxdb /var/log/influxdb

# prepare the config file
sudo cp /opt/influxdb/influxdb.conf /etc/influxdb/influxdb.conf-orig
sudo cp /etc/influxdb/influxdb.conf-orig /etc/influxdb/influxdb.conf

# keep data in separate storage area
sudo mv /var/lib/influxdb /data
sudo ln -s /data/influxdb /var/lib/influxdb

# do the local configuration
EDIT /etc/influxdb/influxdb.conf

# ensure logging to separate area
INSTALL /etc/rsyslog.d/influxdb.conf

# enable log rotation
INSTALL /etc/logrotate.d/influxdb

# start up - systemd
INSTALL /etc/systemd/system/influxdb.service
sudo systemctl daemon-reload
sudo systemctl enable influxdb
sudo systemctl start influxdb

# make reverse proxy
INSTALL /etc/nginx/sub.d/influx.sub
sudo systemctl restart nginx
```
```
$ diff /etc/influxdb/influxdb.conf /etc/influxdb/influxdb.conf-orig 
413c413
<   enabled = false
---
>   # enabled = false
416c416
<   bind-address = ":2003"
---
>   # bind-address = ":2003"
```

## grafana
```
# download and install
cd /tmp
wget https://dl.grafana.com/enterprise/release/grafana-enterprise-8.4.5.linux-amd64.tar.gz
sudo tar xvfz /tmp/grafana-enterprise-8.4.5.linux-amd64.tar.gz -C /opt
sudo ln -s grafana-8.4.5 /opt/grafana

# create user and permissions
sudo useradd --system grafana
sudo mkdir /etc/grafana
sudo mkdir /var/lib/grafana
sudo mkdir /var/lib/grafana/plugins
sudo mkdir /var/lib/grafana/provisioning
sudo mkdir /var/lib/grafana/dashboards
sudo chown -R grafana.grafana /var/lib/grafana
sudo mkdir /var/log/grafana
sudo chown -R grafana.grafana /var/log/grafana

# prepare config file
sudo cp /opt/grafana/conf/sample.ini /etc/grafana/grafana.ini-orig
sudo cp /etc/grafana/grafana.ini-orig /etc/grafana/grafana.ini

# keep data in separate storage area
sudo mv /var/lib/grafana /data
sudo ln -s /data/grafana /var/lib/grafana

# do the local configuration
EDIT /etc/grafana/grafana.ini

# ensure logging to separate area
INSTALL /etc/rsyslog.d/grafana.conf

# enable log rotation
INSTALL /etc/logrotate.d/grafana

# start up - systemd
INSTALL /etc/systemd/system/grafana.service
sudo systemctl daemon-reload
sudo systemctl enable grafana
sudo systemctl start grafana

# make reverse proxy
INSTALL /etc/nginx/sub.d/grafana.sub
sudo systemctl restart nginx
```
```
$ diff /etc/grafana/grafana.ini /etc/grafana/grafana.ini-orig 
15c15
< data = /var/lib/grafana
---
> ;data = /var/lib/grafana
21c21
< logs = /var/log/grafana
---
> ;logs = /var/log/grafana
24c24
< plugins = /var/lib/grafana/plugins
---
> ;plugins = /var/lib/grafana/plugins
27c27
< provisioning = conf/provisioning
---
> ;provisioning = conf/provisioning
49c49
< root_url = %(protocol)s://%(domain)s:%(http_port)s/grafana/
---
> ;root_url = %(protocol)s://%(domain)s:%(http_port)s/
1220c1220
< path = /var/log/grafana
---
> ;path = data/log
```


## weewx
```
sudo apt update
sudo apt install python3-configobj
sudo apt install python3-pil
sudo apt install python3-serial
sudo apt install python3-usb
sudo apt install python3-pip
sudo apt install python3-cheetah
sudo apt install python3-ephem

sudo useradd --system weewx
sudo mkdir /etc/weewx
sudo mkdir /var/lib/weewx
sudo chown weewx.weewx /var/lib/weewx
sudo mkdir /var/log/weewx
sudo chown weewx.weewx /var/log/weewx
sudo mkdir /var/run/weewx
sudo chown weewx.weewx /var/run/weewx

INSTALL /etc/weewx/envoy.conf
INSTALL /etc/weewx/tide.conf

sudo cp weewx/util/init.d/weewx-multi /etc/init.d
sudo chmod 755 /etc/init.d/weewx-multi
```

/etc/default/weewx-multi
```
WEEWX_INSTANCES="envoy tide"
WEEWX_USER=weewx
WEEWX_BINDIR=/opt/weewx/bin
WEEWX_CFGDIR=/etc/weewx
WEEWX_RUNDIR=/run/weewx
```

/usr/lib/tmpfiles.d/weewx.conf
```
d /run/weewx 0755 weewx weewx - -
```

/etc/logrotate.d/weewx
```
/var/log/weewx/*.log {
  weekly
  missingok
  rotate 52
  compress
  delaycompress
  notifempty
}
```

/etc/rsyslog.d/weewx.conf
```
:programname,isequal,"weewx-envoy" /var/log/weewx/envoy.log
:programname,isequal,"weewx-envoy" stop
:programname,isequal,"weewx-tide" /var/log/weewx/tide.log
:programname,isequal,"weewx-tide" stop
:programname,isequal,"weewx" /var/log/weewx/weewx.log
:programname,isequal,"weewx" stop
:programname,startswith,"wee_" /var/log/weewx/wee.log
:programname,startswith,"wee_" stop
```
```
sudo systemctl restart rsyslog
```

Ensure the `weewx` user can read USB device
```
sudo usermod -a -G plugdev weewx
```

/etc/udev/rules.d/weewx.rules
```
# davis envoy attached via usb                                                  
ACTION=="add", SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", SYMLINK+="envoy", GROUP="plugdev"
sudo udevadm control --reload-rules
```

Ensure the `weewx` user can read the serial port
```
sudo usermod -a -G dialout weewx
```

Ensure the `weewx` user can write reports to the web space
```
sudo chgrp weewx /var/www/html
sudo chmod 2775 /var/www/html
```

```
# punt brltty - it just interferes
sudo apt remove brltty
```

Diagnostics:
```
sudo udevadm list /dev/ttyUSB0
sudo udevadm info -a -p $(udevadm info -q path -n /dev/ttyUSB0)
sudo udevadm test $(udevadm info -q path -n /dev/ttyUSB0)
```

## eyesee

```
cd /opt
git clone ...
cd eyesee
./install.sh
```

/etc/default/eyesee
```
GETIMG=/opt/eyesee/bin/getimg.pl
CFG=/etc/eyesee/eyesee.cfg
LOGDIR=/var/log/eyesee

# list of cameras, using IP address or resolvable hostname
CAMERA_LIST="192.168.8.10 192.168.8.12"
```

/etc/eyesee/eyesee.cfg
```
# configuration for eyesee image/video collection

# Options for getimg
GETIMG_CTYPE=reolink
GETIMG_USER=xxx
GETIMG_PASS=xxx
GETIMG_CRED_PROTO=cgi
GETIMG_WAIT=60

# Options for mkvid
MKVID_MAXAGE=5400

# Options for the reaper
REAPER_MAXAGE=14
```

/etc/eyesee/eyesee.js
```
var CFG = {
    "max_age": 1, // days - how many days to display in single page             
    "type": 'img', // default media to display: img or vid                      
    "camera": "east", // default camera                                         
    "cameras": [
        { "camera_id": '192.168.8.10', "camera_label": 'east' },
        { "camera_id": '192.168.8.12', "camera_label": 'south' }
    ]
};
```

