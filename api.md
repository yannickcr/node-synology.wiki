## api.auth

Authentication method.

This method is automatically called internally to get a sid for all api requests.

### Parameters

| Parameter  | Mandatory | Default value | Description |
|------------|:---------:|---------------|-------------|
| `account`  | Y         |               | Login account name |
| `passwd`   | Y         |               | Login account password |
| `session`  | Y         |               | Login session name |
| `format`   |           | `cookie`      | Returned format of session ID. Following are the two possible options. `cookie`: The login session ID will be set to cookie. `sid`: The login sid will only be returned as response json data and the cookie will not be set. |
| `otp_code` |           |               | This option is not required to login currently. However, please note that DSM 4.2 and later includes a 2-step verification option. If enabled, the user requires a verification code to log in to DSM sessions. |


## api.encryption

?????

## api.info

Provides available API info.

### Parameters

| Parameter | Mandatory | Default value | Description |
|-----------|:---------:|---------------|-------------|
| `query`   |           | `ALL`         | API names concatenated by `,` or use `ALL` to get all supported APIs. |

### Example

```javascript
var Synology = require('synology');

var syno = new Synology();

syno.api.info({
  query: 'SYNO.API.Info,SYNO.API.Auth'
}, function(err, data) {
  if (err) throw err;
  console.log(data);
});
```

#### Results

```json
{
    "data": {
        "SYNO.API.Auth": {
            "maxVersion": 3,
            "minVersion": 1,
            "path": "auth.cgi"
        },
        "SYNO.API.Info": {
            "maxVersion": 1,
            "minVersion": 1,
            "path": "query.cgi"
        }
    },
    "success": true
}
```
