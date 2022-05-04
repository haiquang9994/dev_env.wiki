### Create root user
```
use admin

db.createUser({
    user: "root",
    pwd: "1234",
    roles: [
        "userAdminAnyDatabase",
        "dbAdminAnyDatabase",
        "readWriteAnyDatabase",
        "clusterAdmin"
    ]
})
```

### Create normal user
```
use admin

db.createUser({
    user: "web",
    pwd: "1234",
    roles: [
        {
            "role" : "readWrite",
            "db" : "db_name"
        }
    ]
})
```

###
```
use admin

db.grantRolesToUser("web", [
    {
        "role": "readWrite",
        "db": "db_name"
    }
])
```

### Enable authentication `/etc/mongod.conf`
```
vim /etc/mongod.conf
```

```
security:
  authorization: "enabled"
```