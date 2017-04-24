This tool will retrieve the statistics from bind and provide them to SNMP for your cacti installation.

You will need to:
* Setup enable statistic generation in bind
* set the stat file path and name in case its not the default

# Setup bind
Edit your bind config (default /etc/named.conf) and add the following in your options{}
```bind
options {
...
statistics-file          "data/named_stats.txt";
...
}
```

# cacti-go-tools Configuration
Edit the (/etc/cacti-go-tools/cacti-go-tools.json) and set the correct path for the statistics file like in the example:
```json
    "bind": {
        "uri": "/var/named/data",
        "filename": "named_stats.txt",
        "onemptyreturnzero": false
    }
```

# Setup SNMP
You will need to setup an extend so that any SNMP client can retrieve the bind statistics.
To accomplish that you will need to add the following in your snmpd.conf
```bash
extend bind /usr/bin/cacti-go-tools engine bind queries
extend nsstats /usr/bin/cacti-go-tools engine bind nsstats
extend bindrequests /usr/bin/cacti-go-tools engine bind requests
```

# Update Bind stats through cron
https://gist.github.com/gpant/2f52dd7d861f9067dec76f53b6117787

# bind engine options
This engine can output 3 different statistics
requests, queries (default), nsstats
