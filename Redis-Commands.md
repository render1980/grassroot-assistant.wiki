### Current Location

```
HSET location {chat_id} 56.346140,37.519993
OK

HGET location {chat_id}
"56.346140,37.519993"
```

### Link group

```
GEOADD geos 56.344222 37.520566 test_group
(integer) 1

SADD test_group:admins {admin_id}
```

### Search groups within radius

```
GEORADIUS geos 56.346140 37.519993 500 m WITHDIST
1) 1) "test_group"
   2) "180.7012"
```

### Get admins ids for group

```
SMEMBERS test_group:admins
```

### Set group description

```
HSET desc test_group description
```

### Get group description

```
HGET desc test_group
```
