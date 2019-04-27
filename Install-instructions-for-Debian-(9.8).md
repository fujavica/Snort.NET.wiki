# Installation guide for Debian 9.8, 64bit

## Requirements

* Snort (https://www.snort.org/)
* modified version of Barnyard2 (https://github.com/fujavica/barnyard2)
* Snort.NET (https://github.com/fujavica/Snort.NET)

# Snort Installation
**1. Make sure your system is up to date:**
```	
apt-get update && apt-get upgrade
```
**2. Install dependencies / prerequisites for Snort:**
```
apt-get install -y build-essential gcc make libpcre3-dev zlib1g-dev libluajit-5.1-dev libpcap-dev openssl libssl-dev libnghttp2-dev libdumbnet-dev bison flex libdnet
```
**3. Download and install Data Acquisition library (DAQ):**
```	
wget https://www.snort.org/downloads/snort/daq-2.0.6.tar.gz
tar xvzf daq-2.0.6.tar.gz                     
cd daq-2.0.6
./configure && make && sudo make install
```
**4. Download and install Snort:**
```	
wget https://www.snort.org/downloads/snort/snort-2.9.12.tar.gz
tar xvzf snort-2.9.12.tar.gz                      
cd snort-2.9.12
./configure --enable-sourcefire && make && sudo make install
```
**5. Prepare Snort to run in NIDS mode:<br/>**
Since we don't want Snort to run as root, we need to create an unprivileged account and group for the
daemon to run under (snort:snort). We will also create a number of files and directories required by
Snort, and set permissions on those files. Snort will have the following directories: Configurations and rule
files in `/etc/snort`. Alerts will be written to `/var/log/snort`. Compiled rules (.so rules) will be stored in
`/usr/local/lib/snort_dynamicrules`.
```	
sudo groupadd snort
sudo useradd snort -r -s /sbin/nologin -c SNORT_IDS -g snort
sudo mkdir /etc/snort
sudo mkdir /var/log/snort
sudo mkdir /usr/local/lib/snort_dynamicrules
sudo chmod -R 5775 /etc/snort
sudo chmod -R 5775 /var/log/snort
sudo chmod -R 5775 /usr/local/lib/snort_dynamicrules
sudo chown -R snort:snort /etc/snort
sudo chown -R snort:snort /var/log/snort
sudo chown -R snort:snort /usr/local/lib/snort_dynamicrules
cp etc/* /etc/snort
```
**6. Download rules:<br/>**
Navigate to [Talos rules page](https://www.snort.org/downloads#rules) to obtain rules which will identify potential threats. You can choose one of the 3 categories of rulesets.
If you register on [the Snort website](https://www.snort.org) you will gain access to the 2nd tier ruleset.
Replace the oinkcode in the following command with your personal code (can be found in the account details page):
```	
wget https://www.snort.org/rules/snortrules-snapshot-29120.tar.gz?oinkcode=93882121e1333891d6be3051e9d697202bea33d1 -O ~/registered.tar.gz
sudo tar -xvf ~/registered.tar.gz -C /etc/snort
```
**7. Configure _/etc/snort/snort.conf_:<br/>**
* Find these sections shown below in the configuration file and change the parameters to reflect the examples here.
```	
# Setup the network addresses you are protecting
ipvar HOME_NET server_public_IP/32
```
```
# Path to your rules files (this can be a relative path)
var RULE_PATH /etc/snort/rules
var SO_RULE_PATH /etc/snort/so_rules
var PREPROC_RULE_PATH /etc/snort/preproc_rules
# Set the absolute path appropriately
var WHITE_LIST_PATH /etc/snort/rules
var BLACK_LIST_PATH /etc/snort/rules
```
* Enable unified2 and tcpdump output:
```
output unified2: filename snort.log, limit 128
output log_tcpdump: tcpdump.log
```
**8. Run Snort!**
```	
sudo snort -c /etc/snort/snort.conf -u snort -g snort -D
```

# Barnyard2 Installation
**1. Install dependencies / prerequisites for Barnyard and MySQL database:**
```
apt-get install -y mysql-server mysql-client autoconf libtool libmariadbclient-dev default-libmysqlclient-dev libgmp-dev
```
**2. Download and install Barnyard2:**
```
wget https://github.com/fujavica/barnyard2/archive/master.tar.gz -O barnyard2-Master.tar.gz
tar zxvf barnyard2-Master.tar.gz
cd barnyard2-master
autoreconf -fvi -I ./m4
sudo ln -s /usr/include/dumbnet.h /usr/include/dnet.h
sudo ldconfig
./configure --enable-ipv6 --with-mysql --with-mysql-libraries=/usr/lib/x86_64-linux-gnu
make
sudo make install
```
**3. Generate signature map file used for database pre-population:**
```
python tools/gensidmsgmap.py -2 /etc/snort/rules/!(deleted.rules) > /etc/snort/sid-msg.map
python tools/gensidmsgmap.py -2 /etc/snort/so_rules/ >> /etc/snort/sid-msg.map
```
**4. Setup MySQL Database:**
```
sudo mysql
create database snort;
USE snort;
source schemas/create_mysql
CREATE USER 'snortdb'@'localhost' IDENTIFIED BY 'YOUR_DB_PASSWORD';
grant create, insert, select, delete, update on snort.* to 'snortdb'@'localhost';
```
**5. Prepare files:**
```
sudo cp etc/barnyard2.conf /etc/snort/
sudo mkdir /var/log/barnyard2
sudo chown snort /var/log/barnyard2
sudo touch /var/log/snort/barnyard2.waldo
sudo chown snort /var/log/snort/barnyard2.waldo
```
**6. Configure _/etc/snort/barnyard2.conf_:**
```
# set the appropriate paths to the file(s) your Snort process is using.
#
config reference_file:      /etc/snort/etc/reference.config
config classification_file: /etc/snort/etc/classification.config
config gen_file:            /etc/snort/gen-msg.map
config sid_file:            /etc/snort/sid-msg.map
```
```
# change username and password according to your MySQL setup.
output database: log, mysql, user=snortdb password=YOUR_DB_PASSWORD dbname=snort host=localhost
```
**7. Run Barnyard2!**
```
barnyard2 -c /etc/snort/barnyard2.conf -d /var/log/snort -f merged.log -w /var/log/snort/barnyard2.waldo
```

# Snort.NET Installation
**1. Install utilities required for pcap files packet extraction and analysis:**
```
sudo apt-get install libpcap-dev tshark tcpdump
sudo ln -s /usr/sbin/tcpdump /usr/local/bin/tcpdump
```
**2. [Download](https://github.com/fujavica/Snort.NET/releases) application deployment package that suits your host platform:**
```
cd /var/www/
sudo wget https://github.com/fujavica/Snort.NET/releases/download/v0.9.1-alpha/Snort-dot-net_linux-x64.zip
sudo unzip Snort-dot-net_linux-x64.zip
sudo chown -R snort:snort publish
cd publish
```
**3. Configure _publish/appsettings.json_:**<br/>
Fill your correct MySQL database connection information.
```
"ConnectionStrings": {
    "DefaultConnection": "server=127.0.0.1;database=snort;user=snortdb;password=YOUR_DB_PASSWORD;SslMode=none"
},
```
Set the correct path to the Snort log folder.
```
"Sources": {
    "tcpdump_path": "/var/log/snort/"
},
```
**4. Start rolling:**
```
./razor --urls=http://*:5000/
```
Congratulations! Your Snort interface should now be available on http://[::]:5000
