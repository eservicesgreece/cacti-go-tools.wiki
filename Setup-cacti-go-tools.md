# Setup cacti-go-tools
You will need to copy the binary to your path of choice (in the examples we assume it is in /usr/bin), make it executable and copy the configuration file [cacti-go-tools.json](https://raw.githubusercontent.com/eservicesgreece/cacti-go-tools/master/cacti-go-tools.json) in /etc/cacti-go-tools/ .

Example:
```bash
mkdir /etc/cacti-go-tools
cp cacti-go-tools.json /etc/cacti-go-tools/
cp cacti-go-tools /usr/bin;chmod +x /usr/bin/cacti-go-tools
mkdir /etc/cacti-go-tools
cp cacti-go-tools.json /etc/cacti-go-tools/
```