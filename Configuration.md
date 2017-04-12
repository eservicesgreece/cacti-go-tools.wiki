# cacti-go-tools.json
This file contains all required settings.

It is in json format and in its current version it looks like this:
```json
{
    "appname": "cacti-go-tools",
    "general": {},
    "logging": {
        "enabled": false,
        "level": "info",
        "uri": "/var/log",
        "filename": "cacti-go-tools.log"
    },
    "snmp": {
        "timeout": "15",
        "community": "public",
        "oid": {
            "nginx": ".1.3.6.1.4.1.8072.1.3.2.4.1.2.5.110.103.105.110.120",
            "phpfpm": ".1.3.6.1.4.1.8072.1.3.2.4.1.2.7.112.104.112.45.102.112.109.1"
        }
    },
    "nginx": {
        "uri": "http://127.0.0.1",
        "path": "nginx_status",
        "onemptyreturnzero": false
    },
    "phpfpm": {
        "uri": "http://127.0.0.1",
        "path": "phpfpm_status",
        "onemptyreturnzero": false
    },
    "bind": {
        "uri": "/var/named/data",
        "filename": "named_stats.txt",
        "onemptyreturnzero": false
    }
}
```
Here you setup the nginx status stub location. By default the URI will be 127.0.0.1 but note that if you have a server_name directive and it is using localhost you will need to change it here too.
If you use the provided config files for nginx then nothing needs to be changed here otherwise you will need to provide the path and uri you have set.

For example if your server_name is localhost, your nginx stub location is /status and your pm.status_path is /phpstatus you would change the config to:
```json
{
    "appname": "cacti-go-tools",
    "snmp": {
        "timeout": "15",
        "community": "public",
        "oid": {
            "nginx": ".1.3.6.1.4.1.8072.1.3.2.4.1.2.5.110.103.105.110.120",
            "phpfpm": ".1.3.6.1.4.1.8072.1.3.2.4.1.2.7.112.104.112.45.102.112.109.1"
        }
    },
    "nginx": {
        "uri": "http://localhost",
        "path": "status"
    },
    "phpfpm": {
        "uri": "http://localhost",
        "path": "phpstatus"
    }
}
```

The snmp settings are not used for anything at this point.