```sh
Usage: electerm [options] sshServer

Connect ssh server from command line, examples:
     electerm user@xx.com
     electerm user@xx.com:22
     electerm -l user -P 22 -i /path/to/private-key -pw password xx.com -T -t "XX Server"
     

     ### other params

     - server port:
     electerm -sp 30976

Options:
  -V, --version                   output the version number
  -t, --title [Tab Name]          Specify the title of the new tab
  -nw, --new-window               Open this connection using standalone window
  -l, --user <user>               specify a login name
  -P, --port <port>               specify ssh port
  -i, --private-key-path <path>   specify an SSH private key path
  -ps, --passphrase <passphrase>  specify an SSH private key passphrase
  -pw, --password <password>      specify ssh server password
  -h, --help                      display help for command
```