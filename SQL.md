1. CONSTRAINT 

`ALTER TABLE { TABLE_NAME }
ADD CONSTRAINT { CONSTRAINT_NAME } CHECK ( BOOLEAN_EXPRESSION )`

2. Identity 

If a column is marked as an **identity **column, then the values for this column are automatically generated, when you insert a new row into the table

`PersonId int Identity(1,1) Primary Key,`

To manually insert value in identity column : _SET Identity_Insert tblPerson ON_
but automatic increment will be turned off 

3. Unique 
A table can have, only one primary key. If you want to enforce uniqueness on 2 or more columns, then we use unique key constraint.

* A table can have only one primary key, but more than one unique key
*  Primary key does not allow nulls, where as unique key allows one null
