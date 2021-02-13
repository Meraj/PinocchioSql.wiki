Welcome to the PinocchioSql wiki!

you can use PinocchioSql library for build queries \
this library require [libpqxx](https://github.com/jtv/libpqxx) \
first lets connect to [postgres](https://www.postgresql.org/) database \
```cpp
querybuilder qb = querybuilder("dbName","dbUser","dbPass","dbHost","dbPort"); 
// OR
pqxx::connection Con(....);
querybuilder qb = querybuilder(Con); 
```
now we need to set the table ->
```cpp
qb.setTableName("my_table");
```

let`s build some queries now :
#### select
```cpp
qb.select("column_one").get() // get rows/row
qb.select("column_one").first() // get single row
qb.get() // get rows/row
qb.select("column_one").where("column_one","this is a test").first() // using where statement
qb.where("column_one","test").get() // using where statement
qb.limit(2).get() // limit -> you can use qb.get(2) too
qb.limit(5,2).get() // limit and offset (pass 2 rows and then get 5) 
qb.orderBy("column_one","ASC").get() // order by
qb.groupBy("column_one").get()

//

qb.select({"column_one","column_two"}).where("id","4").orderBy("column_one","DESC").limit(5).groupBy("column_two").get();
qb.where("id","5").Delete();
qb.insert({"column_one","column_two"},{"column one value","column two value"});
qb.where("id","5").update("column_one","new value");
``` 
