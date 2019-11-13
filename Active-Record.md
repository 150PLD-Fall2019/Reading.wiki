# Active Record: An Object Relational Mapping Library

## ORM: Object Relation Management
One of the common tasks, when using a database and an OO language, is to write a class that serializes and deserializes objects to database rows. Although this task is rarely difficult, it includes a lot of time spent writing boilerplate and can become quite complex if objects are nested (i.e. If one is returning a join query). Additionally, in my experience, this code can be annoying/difficult to update when columns are added (or worse removed) from a table. This can get even worse if you have to define ORM for more than one database as they each tend to use their own flavor of (NO)SQL.

## Active Record
Active record is a Ruby library that greatly simplifies the ORM problem in two ways:
1. It defines classes at runtime based on the columns of any table in the DB with the same name. Adding getters, setters and instance variables for each column.
2. It builds SQL queries, at runtime, using a very flexible language that looks like a series of method calls.

## Fun active record facts
1. Its lazy! It constructs queries and only "runs" them when you actually ask it for an object.
1. It builds an AST which it converts into sql.


Check out [this 5 part blog post](http://patshaughnessy.net/2014/9/17/20000-leagues-under-activerecord) to learn more!