We assume 5 databases.

![Untitled](https://user-images.githubusercontent.com/96637410/170634227-1b2b97ff-0514-4811-a2e1-d9918a3eb5f1.png)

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
  title: text, not null
  user.id: integer
```  

## The Notes
```
  id: PK
  notebook.id: integer
  information: text
  title: text
```

## The Tags
```
  id:PK
  note.id: integer
  notebook.id: integer
```


## The References for the Table
```

Ref: "users"."id" < "NoteBook"."user_id"

Ref: "NoteBook"."id" < "Notes"."notebook_id"

Ref: "Notes"."id" < "CrossOverTable"."notes_id"

Ref: "Tags"."id" < "CrossOverTable"."tags_id"
```
//// -- LEVEL 1
//// -- Tables and References

// Creating tables
Table users {
  id int [pk, increment] // auto-increment
  name string
  username string
  hashedPassword binarystring
  email string
}

Table NoteBook {
  id int [pk]
  title string
  user_id intger
 }

// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one
// Ref: merchants.country_code > countries.code

//----------------------------------------------//

//// -- LEVEL 2
//// -- Adding column settings

Table Notes {
  id int [pk]
  notebook_id integer
  information text
  title string
}

// Ref: order_items.product_id > products.id

Table Tags {
  id int [pk] // primary key
  name string
}

Table CrossOverTable {
  id int [pk]
  tags_id integer
  notes_id integer
  
  
}
//----------------------------------------------//



Ref: "users"."id" < "NoteBook"."user_id"

Ref: "NoteBook"."id" < "Notes"."notebook_id"

Ref: "Notes"."id" < "CrossOverTable"."notes_id"

Ref: "Tags"."id" < "CrossOverTable"."tags_id"