When creating ssh bookmark, could set ssh tunnel to forward local request to remote server, or forward remote server request to local.

Examples:

- Set remote port 6000, local port 5000, set forward local request to remote, then when visiting http://127.0.0.1:5000, would get content from remote-server:6000, equals "ssh -L"
- Set remote port 6000, local port 5000, set forward remote request to local, then when visiting http://remote-server:6000, would get content from http://127.0.0.1:5000, equals "ssh -R"


![Screen Shot 2023-08-03 at 11 37 32](https://github.com/electerm/electerm/assets/1641949/ae71563c-9a21-474f-841a-5831f7ecee84)
![Screen Shot 2023-08-03 at 11 37 48](https://github.com/electerm/electerm/assets/1641949/f97cc237-5076-4230-a029-3548948f916d)
