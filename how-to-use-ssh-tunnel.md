when creating ssh bookmark, could set ssh tunnel to forward local request to remote server, or forward remote server request to local.

exmaples:

- set remote port 6000, local port 5000, set forward local request to remote, then when visiting http://127.0.0.1:5000, would get content from remote remote-server:6000, equals "ssh -L"
- set remote port 6000, local port 5000, set forward remote request to local, then when visiting http://remote-server:6000, would get content from http://127.0.0.1:5000, equals "ssh -R"

