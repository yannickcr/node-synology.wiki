### fileStation.backgroundTask

### fileStation.checkPermission

### fileStation.compress

### fileStation.copyMove

### fileStation.createFolder

### fileStation.delete

### fileStation.dirSize

### fileStation.download

### fileStation.extract

### fileStation.favorite

### fileStation.info

### fileStation.list

List a folder

### Parameters

| Parameter        | Mandatory | Default value | Description |
|------------------|-----------|---------------|-------------|
| `action`         |           | `list`        | Action to perform. Possible values: `list`. |
| `additional`     |           |               | Additional informations to retrieve, concatenated by `,`. Possibles values: `real_path`, `size`, `owner`, `time`, `perm`, `type` and `mount_point_type`. |
| `filetype`       |           | `all  `       | Filetype filter. Possible values: `dir`, `file` and `all` |
| `pattern`        |           |               | Pattern for file filtering (wildcards allowed) |
| `folder_path`    |           | `/home`       | Absolute path of the folder to list. |
| `limit`          |           | `1000`        | Maximum number of files to return. |
| `offset`         |           | `0`           | Offset where to start the listing. |
| `sort_by`        |           | `name`        | Field used to order the files. Possible values: `name`, `size`, `type`, `user`, `mtime`, `crtime`, `atime`, `privilege_str` and `group`. |
| `sort_direction` |         | `ASC`           | Set to `ASC` for an ascending order or to `DESC` for a descending one |

### Example

```javascript
var Synology = require('synology');

var syno = new Synology();

syno.fileStation.list({
  folder_path: '/web',
  additional: 'real_path,size',
  pattern: '*module*'
}, function(err, data) {
  if (err) throw err;
  console.log(data);
});
```

#### Results

```json
{
    "data": {
        "files": [
            {
                "additional": {
                    "real_path": "/volume1/web/node_modules",
                    "size": "4096"
                },
                "isdir": true,
                "name": "node_modules",
                "path": "/web/node_modules"
            },
            {
                "additional": {
                    "real_path": "/volume1/web/module.js",
                    "size": "14251"
                },
                "isdir": false,
                "name": "module.js",
                "path": "/web/module.js"
            }
        ],
        "offset": 0,
        "total": 2
    },
    "success": true
}
```

### fileStation.MD5

### fileStation.rename

### fileStation.search

### fileStation.sharing

### fileStation.thumb

### fileStation.upload

### fileStation.virtualFolder