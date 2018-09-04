This tool will retrieve the statistics from nginx for php-fpm and provide them to SNMP for your cacti installation.

You will need to:
* Setup NGINX to listen for the php-fpm status stub (preferably only on the localhost)
* Setup the php status stub
* Setup SNMP to use cacti-go-tools in order to provide the php-fpm extend

# Setup NGINX
The default stub will look similar to this:
```nginx
location /phpfpm_status {
        access_log      off;
        fastcgi_pass    127.0.0.1:9000;
        include         fastcgi_params;
        fastcgi_param   SCRIPT_FILENAME $fastcgi_script_name;
        allow           ::1;
        allow           127.0.0.1;
        deny            all;
        }
```
You can insert this inside your server {} block but it is recommended that you instead create a file inside your nginx configuration folder (ex /etc/nginx/) and include it.

You can get the location block already prepared here: [phpfpm_status.conf](https://raw.githubusercontent.com/eservicesgreece/cacti-go-tools/master/conf/php-fpm/phpfpm_status.conf) and just add the following in your nginx.conf (or in the config for the server you want to access the statistics from)
```bash
include /etc/nginx/phpfpm_status.conf
```

# Setup php-fpm status
You will need to add the following in your pool, the default pool (most installations) should be in the www.conf file (common location /etc/php-fpm.d/).
```bash
pm.status_path = /phpfpm_status
```
IMPORTANT: The current version of this tool doesn't monitor multiple pools, it is planned to allow for an arbitrary number of pools, the issue is how to logically provide a cacti template, any ideas are welcome.

# cacti-go-tools Configuration
Edit the (/etc/cacti-go-tools/cacti-go-tools.json) and set the correct path for the location stub like in the example:
```json
    "phpfpm": {
        "uri": "http://127.0.0.1",
        "path": "phpfpm_status",
        "onemptyreturnzero": false
    },
```

# Setup SNMP
You will need to setup an extend so that any SNMP client can retrieve the NGINX statistics.
To accomplish that you will need to add the following in your snmpd.conf
```bash
extend php-fpm /usr/bin/cacti-go-tools engine phpfpm
```

