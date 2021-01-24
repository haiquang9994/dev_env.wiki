## (dumpdb) mysqldump database from server
```
#!/bin/bash

SSH_HOST=$1
DB_NAME=$2
if [[ -z "$SSH_HOST" || -z "$DB_NAME" ]]
then
    echo "$(which $0) [SSH_HOST] [DB_NAME]"
else
    CONFIG=$(ssh $SSH_HOST "cat .my.cnf")
    IFS=$'\n' read -rd '' -a ARRAY <<<"$CONFIG"
    IFS=, eval 'CONFIG_STRING="${ARRAY[*]}"'
    MYSQL_USER=$(echo $CONFIG_STRING | sed 's/^.*,user\=\([^,]*\).*$/\1/g')
    MYSQL_PASSWORD=$(echo $CONFIG_STRING | sed 's/^.*,password\=\([^,]*\).*$/\1/g')
    ssh $SSH_HOST "mysqldump -u$MYSQL_USER -p$MYSQL_PASSWORD $DB_NAME" > ~/Desktop/$DB_NAME.sql
fi
```