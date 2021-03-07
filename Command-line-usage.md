```sh
Usage: electerm [options] sshServer

Connect ssh server from command line, examples:
  electerm user@xx.com
  electerm user@xx.com:22
  electerm -l user -P 22 -i /path/to/private-key -pw password xx.com
  

Options:
  -V, --version                   output the version number
  -l, --user <user>               specify a login name
  -P, --port <port>               specify ssh port
  -i, --private-key-path <path>   specify an SSH private key path
  -ps, --passphrase <passphrase>  specify an SSH private key path
  -pw, --password <password>      specify ssh server password
  -h, --help                      display help for command
```