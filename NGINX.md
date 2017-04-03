This tool will retrieve the statistics from nginx and provide them to SNMP for your cacti installation.

You will need to:
* Setup cacti-go-tools
* Setup NGINX to listen for the status stub (preferably only on the localhost)
* Setup SNMP to use cacti-go-tools in order to provide the nginx extend

# Setup cacti-go-tools
You will need to copy the binary to your path of choice (in the examples we assume it is in /usr/bin), make it executable and copy the configuration file [cacti-go-tools.json](https://raw.githubusercontent.com/eservicesgreece/cacti-go-tools/master/cacti-go-tools.json) in /etc/cacti-go-tools/ .

Example:
```bash
cp cacti-go-tools /usr/bin;chmod +x /usr/bin/cacti-go-tools
mkdir /etc/cacti-go-tools
cp cacti-go-tools.json /etc/cacti-go-tools/
```

# Setup NGINX
The default stub will look similar to this:
```nginx
location /nginx_status {
	stub_status on;
	access_log off;
	allow ::1;
	allow 127.0.0.1;
	deny all;
 }
```
You can insert this inside your server {} block but it is recommended that you instead create a file inside your nginx configuration folder (ex /etc/nginx/) and include it.

You can get the location block already prepared here: [nginx_status.conf](https://raw.githubusercontent.com/eservicesgreece/cacti-go-tools/master/conf/nginx/nginx_status.conf) and just add the following in your nginx.conf (or in the config for the server you want to access the statistics from)
```bash
include /etc/nginx/nginx_status.conf
```

# Setup SNMP
You will need to setup an extend so that any SNMP client can retrieve the NGINX statistics.
To accomplish that you will need to add the following in your snmpd.conf
```bash
extend nginx /usr/bin/cacti-go-tools engine nginx
```

