This tool will retrieve the statistics from nginx and provide them to SNMP for your cacti installation.

You will need to:
* Setup NGINX to listen for the status stub (preferably only on the localhost)
* Setup SNMP to use cacti-go-tools in order to provide the nginx extend

# Setup NGINX

The default stub will look similar to this:
```
location /nginx_status {
	stub_status on;
	access_log off;
	allow ::1;
	allow 127.0.0.1;
	deny all;
 }
```