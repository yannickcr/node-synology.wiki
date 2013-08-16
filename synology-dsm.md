### dsm.application

### dsm.autoBlock

### dsm.connection

### dsm.encryptShare

### dsm.findMe

### dsm.group

### dsm.info

Return informations about the NAS..

### Parameters

| Parameter | Mandatory | Default value | Description |
|-----------|:---------:|---------------|-------------|
| `api`     | Y         |               | Method ID: `SYNO.DSM.Info` |
| `version` | Y         |               | Version of the api to use. Possible values: `1`. |
| `method`  | Y         |               | Method to use. Possibles values: `getinfo` |

### Example

```javascript
var Synology = require('synology');

var syno = new Synology();

syno.dsm.info(function(err, data) {
  if (err) throw err;
  console.log(data);
});
```

#### Results

```json
{
    "data": {
        "codepage": "fre",
        "model": "DS412+",
        "ram": 1024,
        "serial": "C8GDN06509",
        "temperature": 48,
        "temperature_warn": false,
        "time": "Sat Aug 17 00:37:38 2013",
        "uptime": 3299114,
        "version": "3750",
        "version_string": "DSM 4.3-3750"
    },
    "success": true
}
```

### dsm.logViewer

### dsm.network

### dsm.package

### dsm.pushNotification

### dsm.service

### dsm.share

### dsm.system

### dsm.systemLoading

### dsm.user

### dsm.volume

### dsm.iSCSI