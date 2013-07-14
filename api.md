## api.auth

Authentication method.

This method is automatically called internally to get a sid for all api requests.

### Parameters

| Parameter    | Description                                                           |
| -------------| ----------------------------------------------------------------------|
| account      | Login account name                                                    |
| passwd       | Login account password                                                |
| session      | Login session name                                                    |
| format       | Returned format of session ID. Following are the two possible options and the default value is `cookie`. `cookie`: The login session ID will be set to cookie. `sid`: The login sid will only be returned as response json data and the cookie will not be set. |
| otp_code     | This option is not required to login currently. However, please note that DSM 4.2 and later includes a 2-step verification option. If enabled, the user requires a verification code to log in to DSM sessions. |


## api.encryption

?????

## api.info

Provides available API info.

### Parameters

| Parameter    | Description                                                           |
| -------------| ----------------------------------------------------------------------|
| query        | API names concatenated by "," or use "ALL" to get all supported APIs. Set to "ALL" by default. |

### Example

```javascript
var Synology = require('synology');

var syno = new Synology();

syno.api.info({
  query: 'SYNO.API.Info,SYNO.API.Auth'
}, function(err, data) {
  if (err) return console.error(err);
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
