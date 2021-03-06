## dumpdb
```bash
#!/bin/bash

SSH_HOST=$1
DB_NAME=$2
if [[ -z "$SSH_HOST" || -z "$DB_NAME" ]]
then
    echo "$(which $0) [SSH_HOST] [DB_NAME]"
else
    time=$(date '+%Y%m%d%H%M%S');
    if [[ "$SSH_HOST" == 'localhost' || "$SSH_HOST" == '127.0.0.1' ]]
    then
        mysqldump $DB_NAME > ~/Desktop/${DB_NAME}_local_${time}.sql
    else
        ssh $SSH_HOST "mysqldump $DB_NAME" > ~/Desktop/${DB_NAME}_ssh_${time}.sql
    fi
fi
```

## restoredb
```bash
#!/bin/bash

MYSQL_PATH=$1
SSH_HOST=$2
DB_NAME=$3

if [[ -z "$MYSQL_PATH" || -z "$SSH_HOST" || -z "$DB_NAME" ]]
then
    echo "$(which $0) [MYSQL_PATH] [SSH_HOST] [DB_NAME]"
else
    if [[ "$SSH_HOST" == 'localhost' || "$SSH_HOST" == '127.0.0.1' ]]
    then
        cat $MYSQL_PATH | mysql $DB_NAME
    else
        cat $MYSQL_PATH | ssh $SSH_HOST "mysql $DB_NAME"
    fi
fi
```