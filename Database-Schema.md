We assume 5 databases.

## The Users Table:

``` 
  id: PK
  username: unique, not null,
  name: unique, not null,
  email: unique, not null
  hashedPassword: not null
```

## The NoteBook Table
```
  id: PK
  title: not null
  user.id: integer
```  


