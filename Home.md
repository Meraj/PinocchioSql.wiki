Welcome to the PinocchioSql wiki!

> BETA VERSION

you can use the PinocchioSql library for build queries 

this library require [libpqxx](https://github.com/jtv/libpqxx)
  
Pinocchio Query Builder is similar to the laravel query builder 

---
if you want your queries doesn`t repeat you have to use it like below :

```cpp
qb.where("column_one","test");
qb.get();
```
otherwise (like write in a line like below) your query (in this case where statement) will be repeated in next query
```cpp
qb.where("column_one","test").get(); // where statemen (column_one = 'test') will repeat in next query
qb.where("column_two","new test").get(); // where column_one = 'test' AND column_two = 'new test' 
```
write your query and the execute it ,so your query doesn't repeat in next query: 
```cpp
qb.select("id").where("name","test");
qb.first(); // name = 'test'
qb.select("id").where("phone","0912");
qb.first() // phone = '0912'
```
---

lets connect to the database to execute some queries : 
```cpp
pinocchioQB qb = pinocchioQB("dbName","dbUser","dbPass","dbHost","dbPort"); // connect to database
```
also we can pass pqxx connection as well : 
```cpp
pqxx::connection Con(....);
pinocchioQB qb = pinocchioQB(Con); // connect to database
```
and then we need to define our table that we are going to run queries for it
```cpp
qb.setTableName("persons");
```
---
# List of Options
* [first - get a single row](#1%EF%B8%8F⃣-get-single-row)
* [get - get multiple rows](#%EF%B8%8F-get-multiple-rows)
* [select](#-select)
* [where](#-where)
* [limit](#%EF%B8%8F-limit)
* [orderBy](#%EF%B8%8F-orderby)
* [insert](#-insert)
* [update row/rows](#-update-rowrows)
* [delete row/rows](#-delete-rowrows)
* [run a custom query](#%EF%B8%8F-run-custom-query---rawquery)
* [join](#join)
---
now let`s explain how it work 

## 1️⃣ get single row
for get a single row use : 
```cpp
qb.first();
```
> first() method return pqxx::row

## ▶️ get multiple rows
for getting multiple rows use : 
```cpp
qb.get(); // return pqxx::result
// or we can set limit : 
qb.get(10); // limit to get 10 rows

```
> get() method return pqxx::result

## 🔵 Select
* [select](#select-1)
* [select with custom raw](#select-with-custom-raw)
#### select
for select specific column ,just use select() function
```cpp
qb.select("person_name"); // for get a single column
qb.first(); // execute and get first row
qb.select(std::vector<std::string> {"person_name","phone_number"}); // for get a multiple column
qb.first(); // execute and get first row
qb.select("person_name").addSelect("phone_number"); // you can add multiple column name like this
qb.first(); // execute and get first row
```
addSelect is for the time that you write your query and want to add another column/columns \

#### select with custom raw
Sometimes you may need to insert an arbitrary string into a query. To create a raw string expression ,use : 
```cpp
qb.selectRaw("count(*) as persons_count, person_name");
qb.first();
// Or 
arioQB.select("person_name").addSelectRaw("count(*) as persons_count");
qb.first();
```

## 🟣 where
* [where and orWhere](#where-and-orwhere)
* [where with operation](#where-with-operation)
* [whereNull/whereNotNull And orWhereNull/orWhereNotNull](#wherenullwherenotnull-and-orwherenullorwherenotnull)
* [whereBetween/whereNotBetween and orWhereBetween/orWhereNotBetween](#wherebetweenwherenotbetween-and-orwherebetweenorwherenotbetween)
* [whereRaw and orWhereRaw](#whereraw)
* [where in](#where-in)
#### where and orWhere
for where statements you can use where function
```cpp
qb.where("person_name","jafar"); // where person_name = 'jafar'
qb.first();
qb.where("person_name","jafar").where("id","5");  // where person_name = 'jafar' AND id = 5
qb.get();
```
OrWhere : 
```cpp
qb.where("person_name","jafar").orWhere("id","5") // where person_name = jafar OR id = 5
qb.first();
```

#### where with operation
using operation in where statements ,for example LIKE and etc
```cpp
qb.where("id","<","5");
qb.get();
qb.where("person_name","LIKE","%jafar%");
qb.get();
```
also orWhere with operation : 
```cpp
qb.where("id","<","5").orWhere("id",">","50"); // where id < 5 OR id > 50
qb.get();
qb.where("person_name","LIKE","%ario%").orWhere("person_name","LIKE","%a name%"); // where person_name LIKE '%ario%' OR person_name LIKE '%a name%'
qb.get();
```

#### whereNull/whereNotNull And orWhereNull/orWhereNotNull
maybe you want to search in database and found null columns or maybe you want search for NOT Null columns
```cpp
qb.whereNull("phone_number"); // search in phone_number column and get the rows that phone_number is null
qb.get();
qb.whereNotNull("phone_number"); // search in phone_number column and get the rows that phone_number is NOT Null
qb.get(); 
```
and also : 
```cpp
qb.where("id",">","5").orWhereNull("phone_number");
qb.get();
qb.where("person_name","LIKE","%ario%").orWhereNotNull("phone_number");
qb.get();
```

#### whereBetween/whereNotBetween and orWhereBetween/orWhereNotBetween
maybe you want to get columns that they values are between 2 number you use : 
```cpp
qb.whereBetween("id","3","6");
qb.get(); // rows that id column is between 3 and 6
qb.whereNotBetween ("id","3","6");
qb.get(); // rows that id column is NOT between 3 and 6
```
and with OR : 
```cpp
qb.where("id",">","5").orWhereNull("phone_number").orWhereBetween("id","3","6");
qb.get();
qb.where("person_name","LIKE","%ario%").orWhereNotNull("phone_number").orWhereNotBetween("id","3","6");
qb.get();
```
#### where in
```cpp
qb.whereIn("phone_number",std::vector<int> {0912,0933,0922,0905});
qb.get();
qb.whereNotIn("phone_number",std::vector<int> {0912,0933,0922,0905});
qb.get();
```
#### whereRaw 
maybe you want to execute your custom sql query in where
```cpp
qb.whereRaw("id > 50");
qb.get();
```

## ⚫️ limit
limit rows : 
```cpp
qb.limit(5);
qb.get(); // select 5 rows
qb.get(5); // select 5 rows
qb.limit(5,50);
qb.get(); // select 5 rows and Offset (get 5 rows after 50 rows passed) 
```
limit(limit :Int, offset :Int)


## ⚪️ orderBy
for sorting rows : 
```cpp
qb.orderBy("id");
qb.get(); // sorting DESCENDING by the "id" column
qb.orderBy("id","DESC");
qb.get(); // sorting DESCENDING by the "id" column
qb.orderBy("id","ASC");
qb.get(); // sorting ascending by the "id" column
```

## 🆕 insert 
for insert data into table use : 
```cpp
qb.insert("phone_number","09120000000");
qb.insert({"person_name","phone_number"},{"ario","09120000000"});
```
> return pqxx::result
## 🟦 update row/rows
for update row/rows use : 
```cpp
qb.update("phone_number","0");
qb.where("id","6");
qb.update("person_name","nikita");

qb.update({"person_name","phone_number"},{"new name","0013333333"});
qb.where("id","6");
qb.update({"person_name","phone_number"},{"ario","09120000000"});
``` 
> return pqxx::result
## 🔴 delete row/rows
delete row/rows  : 
```kotlin
qb.delete(); // delete all rows
qb.where("id","6");
qb.delete();
```
> return pqxx::result 


## ◻️ run custom query - rawQuery
for running custom query : 
```cpp
arioQB.query("SELECT * FROM table_name WHERE id = 5"); // return pqxx::result
```
> return pqxx::result 
---


## join
```cpp
qb.innerJoin("table_one","table_one.column_one","table_two.column_one");
qb.get();
qb.leftJoin("table_one","table_one.column_one","table_two.column_one");
qb.get();
qb.rightJoin("table_one","table_one.column_one","table_two.column_one");
qb.get();
qb.fullJoin("table_one","table_one.column_one","table_two.column_one");
qb.get();
```