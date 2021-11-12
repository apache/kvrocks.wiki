Like the Redis database, Kvrocks uses the namespace to isolate the data between users,
but unlike Redis, each namespace has its own password. The data would be stored in the
default namespace when using `requirepass`. The namespace would have
no effect when the cluster mode was enabled like the Redis DB.

## Manage Namespace

`requirepass` MUST be set if you want to add namespaces since we treat the `requirepass`
user as administrator. 

```shell
# Auth with the requirepass
> redis-cli -p 6666 -a ${REQUIREPASS}
 
# Add a new namespace with the token, the namespace name must be unique.
127.0.0.1:6666> namespace add ${NEW NAMESPACE} ${NEW TOKEN} 

# Update the namespace's token
127.0.0.1:6666> namespace set ${NAMESPACE} ${NEW TOKEN}

# Delete the namespace, the namespace's data WOULD NOT be deleted,
# unless you use the `flushdb` command to flush the DB data.
127.0.0.1:6666> namespace del ${NAMESPACE}

# Get the namespace's token
127.0.0.1:6666> namespace get ${NAMESPACE} 

# List namespaces
127.0.0.1:6666> namespace get *
```

Be careful that you MUST use the `config rewrite` command to persist
the new namespaces into the config file.

## How Kvrocks implement the namespace

Kvrocks simply prepend the namespace prefix to the user key and remove it before retrieving.
For example, we create a new namespace `foo` with token `bar`, then the `foo` would prepend
to the user key. Another way was to split the namespace into different rocksdb column families,
but we didn't do that for the sake of simplicity.