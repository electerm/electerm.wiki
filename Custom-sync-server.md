
In electerm sync panel, other than use github or gitee secret gist, could use a custom service to sync electerm data:

- API url: your-custom-web-service-url
- jwt secret: your jwt secret to verify request and extract user id
- user id: custom user id

![Screen Shot 2023-07-14 at 09 07 09](https://github.com/electerm/electerm/assets/1641949/af1dcabf-f0e8-44c6-a060-b3b6a8b98ae6)


- method: PUT, should store request body json data, get user id from jwtData.id
- method: GET, should return stored electerm sync data as json, get user id from jwtData.id
- method: POST, should return "ok", only when successfully get user id from jwtData.id

Check example sync service code:

- [electerm-sync-server-vercel](https://github.com/electerm/electerm-sync-server-vercel)(recommanded): sync with free [vercel](https://vercel.com) app and [cloud mongodb service](https://cloud.mongodb.com)
- [electerm-sync-server-python](https://github.com/electerm/electerm-sync-server-python)
- [electerm-sync-server-rust](https://github.com/electerm/electerm-sync-server-rust)
- [electerm-sync-server-node](https://github.com/electerm/electerm-sync-server-node)
- [electerm-sync-server-cpp](https://github.com/electerm/electerm-sync-server-cpp)
- [electerm-sync-server-java](https://github.com/electerm/electerm-sync-server-java)
- [electerm-sync-server-kotlin](https://github.com/electerm/electerm-sync-server-kotlin)
- [electerm-sync-server-deno](https://github.com/electerm/electerm-sync-server-deno)
- [electerm-sync-server-go](https://github.com/electerm/electerm-sync-server-go)
- [electerm-sync-server-cloudflare](https://github.com/electerm/electerm-sync-server-cloudflare)