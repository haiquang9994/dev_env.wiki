### Create root user
```
use admin

db.createUser({
    user: "root",
    pwd: "1234",
    roles: [
        {
	    "role" : "userAdminAnyDatabase",
	    "db" : "admin"
        },
        {
	    "role" : "dbAdminAnyDatabase",
	    "db" : "admin"
        },
        {
	    "role" : "readWriteAnyDatabase",
	    "db" : "admin"
        }
    ]
})
```

### Enable authentication `/etc/mongod.conf`
```
vim /etc/mongod.conf
```

```
security:
  authorization: "enabled"
```