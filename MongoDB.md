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

### Enable transaction (replSet)
#### Generate keyfile
```bash
openssl rand -base64 756 > /etc/mongodb.keyfile
```
```bash
chmod 0400 /etc/mongodb.keyfile
chown mongodb:mongodb /etc/mongodb.keyfile
```
```
vim /etc/mongod.conf
```
```
security:
  keyFile: /etc/mongodb.keyfile
```