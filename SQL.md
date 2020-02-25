1. CONSTRAINT 

`ALTER TABLE { TABLE_NAME }
ADD CONSTRAINT { CONSTRAINT_NAME } CHECK ( BOOLEAN_EXPRESSION )`

2. Identity 

If a column is marked as an **identity **column, then the values for this column are automatically generated, when you insert a new row into the table

`PersonId int Identity(1,1) Primary Key,`

To manually insert value in identity column : _SET Identity_Insert tblPerson ON_
but automatic increment will be turned off 
