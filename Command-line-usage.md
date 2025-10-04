## Command line usage

```sh
Usage: ielecterm [options] sshServer


### Connect ssh server from command line examples:
- ielecterm user@xx.com
- ielecterm user@xx.com:22
- ielecterm --password password --set-env "SECRET=xxx USER=hhhh" user@xx.com:22
- ielecterm -l user -P 22 -i /path/to/private-key -pw password xx.com -T -t "XX
Server"

### Other params examples:

- server port:
ielecterm -sp 30976

- load and run batch operation from csv file:
ielecterm -bo "/home/root/works.csv"

### other connection types

- telnet: ielecterm -tp "telnet" -opts '{"host":"192.168.1.1","port":21","username":"root","password":"123456"}'
- rdp: ielecterm -tp "rdp" -opts '{"host":"192.168.1.1","port":3389","username":"root","password":"123456"}'
- vnc: ielecterm -tp "vnc" -opts '{"host":"192.168.1.1","port":3389","username":"root","password":"123456"}'
- serial: ielecterm -tp "serial" -opts '{"port":"COM1","baudRate":115200,"dataBits":8,"stopBits":1,"parity":"none"}'
- local: ielecterm -tp "local" -opts '{"title": "local terminal"}'
- ssh: ielecterm -tp "ssh" -opts '{"title": "some ssh","host": "192.168.1.5","username": "xxx","password": "yyyy","runScripts": [{"script": "cd xxx", "delay": 100}]}'

Options:
  -V, --version                    output the version number
  -t, --title [Tab Name]           Specify the title of the new tab
  -l, --user <user>                specify a login name
  -P, --port <port>                specify ssh port
  -bo, --batch-op <batchOpFile>    load and run batch operation from csv file
  -sp, --server-port <serverPort>  specify server port, default is
  -i, --private-key-path <path>    specify an SSH private key path
  -ps, --passphrase <passphrase>   specify an SSH private key passphrase
  -pw, --password <password>       specify ssh server password
  -se, --set-env <setEnv>          specify envs
  -so, --sftp-only <sftpOnly>      only show sftp panel
  -d, --init-folder <initFolder>   init folder got init terminal
  -h, --help                       display help for command
```


## ielecterm Environment Variables

### Proxy Settings

ielecterm supports the following proxy-related environment variables:

### ELECTRON_NO_PROXY_SERVER

When set, this variable tells ielecterm not to use a proxy server and to connect directly to the network.

Example:
```bash
ELECTRON_NO_PROXY_SERVER=1 npm start
```

### ELECTRON_PROXY_BYPASS_LIST

A comma-separated list of hostnames that should bypass the proxy server.

Example:
```bash
ELECTRON_PROXY_BYPASS_LIST="localhost,127.0.0.1" ielecterm
```

### ELECTRON_PROXY_PAC_URL

The URL of a Proxy Auto-Configuration (PAC) file.

Example:
```bash
ELECTRON_PROXY_PAC_URL="http://example.com/proxy.pac" ielecterm
```

### ELECTRON_PROXY_SERVER

The URL of the proxy server to use.

Example:
```bash
ELECTRON_PROXY_SERVER="http://proxy.example.com:8080" ielecterm
```

## Database Path

### DB_PATH

This variable allows you to specify a custom path for the ielecterm database.

Example:
```bash
DB_PATH="/path/to/custom/database" ielecterm
```

By default, if DB_PATH is not set, ielecterm will use its default database location.

## Using Multiple Environment Variables

You can use multiple environment variables together:

```bash
ELECTRON_PROXY_SERVER="http://proxy.example.com:8080" DB_PATH="/path/to/custom/database" ielecterm
```

This command starts ielecterm with a custom proxy server and a custom database path.