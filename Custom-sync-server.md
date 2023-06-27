!!!not deployed yet!!!

In electerm sync panel, other than use github or gitee secret gist, could build a custom service to sync electerm data

url: your-custom-web-service-url
jwt secret: your jwt secret to verify request and extract user id
user id: custom user id

method: PUT, should store request body json data, get user id from jwtData.id
method: GET, should return stored electerm sync data, get user id from jwtData.id

Check example sync server apps:

- [electerm-sync-server-vercel](https://github.com/electerm/electerm-sync-server-vercel)(recommanded): sync with free vercel and cloud mongodb service
- [electerm-sync-server-python](https://github.com/electerm/electerm-sync-server-python)
- [electerm-sync-server-rust](https://github.com/electerm/electerm-sync-server-rust)
- [electerm-sync-server-node](https://github.com/electerm/electerm-sync-server-node)