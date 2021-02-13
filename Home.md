Welcome to the PinocchioSql wiki!

you can use PinocchioSql library for build queries \
this library require [libpqxx](https://github.com/jtv/libpqxx) \


Pinocchio Query Builder is similar to laravel query builder \
at the first step we need to define querybuilder Class and connect to our database : 
```cpp
pinocchioQB qb = pinocchioQB("dbName","dbUser","dbPass","dbHost","dbPort"); // connect to database
```
also we can pass pqxx connection as well : 
```cpp
pqxx::connection Con(....);
pinocchioQB qb = pinocchioQB(Con); // connect to database
```
and then we need to define our table that we are going to run queries for it
```kotlin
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
* [count rows](#-count-rows)
* [row exists/doesntExist](#-row-existsdoesntexist)
* [insert](#-insert)
* [update row/rows](#-update-rowrows)
* [delete row/rows](#-delete-rowrows)
* [paginate](#-paginate)
* [run a custom query](#%EF%B8%8F-run-custom-query---rawquery)
* [auto convert Cursor to Array](#-convert-cursor-to-array)
* [build and get query as String](#%EF%B8%8F-build-and-get-query-as-string)
* [get last executed query](#%EF%B8%8F-get-last-executed-query)
---
now let`s explain how it work 

## 1️⃣ get single row
for get a single row use : 
```cpp
qb.first();
```
> first() method return pqxx::result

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
qb.select("person_name").first() // for get a single column
qb.select({"person_name","phone_number"}).first() // for get a multiple column
qb.select("person_name").addSelect("phone_number").first() // this work too
```
addSelect is for the time that you write your query and want to add another column/columns \

#### select with custom raw
Sometimes you may need to insert an arbitrary string into a query. To create a raw string expression ,use : 
```cpp
qb.selectRaw("count(*) as persons_count, person_name").first();
// Or 
arioQB.select("person_name").addSelectRaw("count(*) as persons_count").first();
```

## 🟣 where
* [where and orWhere](#where-and-orwhere)
* [where with operation](#where-with-operation)
* [whereNull/whereNotNull And orWhereNull/orWhereNotNull](#wherenullwherenotnull-and-orwherenullorwherenotnull)
* [whereBetween/whereNotBetween and orWhereBetween/orWhereNotBetween](#wherebetweenwherenotbetween-and-orwherebetweenorwherenotbetween)
* [whereRaw and orWhereRaw](#whereraw-and-orwhereraw)


#### where and orWhere
for where statements you can use where function
```cpp
qb.where("person_name","jafar").first();
qb.where("person_name","jafar").where("id","5").get(); // where person_name = jafar AND id = 5
```
OrWhere : 
```cpp
qb.where("person_name","jafar").orWhere("id","5").first(); // where person_name = jafar OR id = 5
```


#### where with operation
using operation in where statements ,for example LIKE and etc
```cpp
qb.where("id","<","5").get();
qb.where("person_name","LIKE","%jafar%").get();
```
also orWhere with operation : 
```cpp
qb.where("id","<","5").orWhere("id",">","50").get();
qb.where("person_name","LIKE","%ario%").orWhere("person_name","LIKE","%a name%").get();
```


#### whereRaw 
maybe you want to execute your custom sql query in where
```cpp
qb.whereRaw("id > 50").get();
```

## ⚫️ limit
limit rows : 
```cpp
qb.limit(5).get(); // select 5 rows
qb.get(5); // select 5 rows
qb.limit(5,50).get(); // select 5 rows and Offset (get 5 rows after 50 rows passed) 
```
limit(limit :Int, offset :Int)


## ⚪️ orderBy
for sorting rows : 
```cpp
qb.orderBy("id").get(); // sorting DESCENDING by the "id" column
qb.orderBy("id","DESC").get(); // sorting DESCENDING by the "id" column
qb.orderBy("id","ASC").get(); // sorting ascending by the "id" column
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
qb.where("id","6").update("person_name","nikita");

qb.update({"person_name","phone_number"{,{"new name","0013333333"});
qb.where("id","6").update({"person_name","phone_number"},{"ario","09120000000"});
``` 
> return pqxx::result
## 🔴 delete row/rows
delete row/rows  : 
```kotlin
qb.delete(); // delete all rows
qb.where("id","6").delete();
```
> return pqxx::result 


## ◻️ run custom query - rawQuery
for running custom query : 
```cpp
arioQB.query("SELECT * FROM table_name WHERE id = 5"); // return pqxx::result
```
> return pqxx::result 
---
