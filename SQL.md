1. CONSTRAINT 

`ALTER TABLE { TABLE_NAME }
ADD CONSTRAINT { CONSTRAINT_NAME } CHECK ( BOOLEAN_EXPRESSION )`

2. Identity 

If a column is marked as an **identity ** column, then the values for this column are automatically generated, when you insert a new row into the table

`PersonId int Identity(1,1) Primary Key,`

To manually insert value in identity column : _SET Identity_Insert tblPerson ON_
but automatic increment will be turned off 

3. Unique 
A table can have, only one primary key. If you want to enforce uniqueness on 2 or more columns, then we use unique key constraint.

*  A table can have only one primary key, but more than one unique key
*  Primary key does not allow nulls, where as unique key allows one null

4. Group By 

Group by clause is used to group a selected set of rows into a set of summary rows by the values of one or more columns or expressions. It is always used _in conjunction with one or more aggregate functions._

Agg functions -> Count, min max, avg, sum 

`Select City, SUM(Salary) as TotalSalary `
`from tblEmployee`
`Group by City`


![KudVenkat Table1 ](http://4.bp.blogspot.com/-dACPINAX2ic/UCq_dzhPRUI/AAAAAAAAAN4/xm6bL9_o3Cc/s1600/Employee+Table.png)

![Kudvenkat img group by ](http://4.bp.blogspot.com/-W-UFEunXMxA/UCrBRT6UbFI/AAAAAAAAAOA/C4apjGrNWJQ/s1600/Grouping+by+city.png)

When group by is applied on multiple columns, you'll get those extra rows. 
Grouped by gender so you'll get every city twice. (Depending on data) 

`Select City, Gender, SUM(Salary) as TotalSalary,`
`COUNT(ID) as TotalEmployees`
`from tblEmployee`
`group by City, Gender`

![Kudvenkat img group by multiple ](http://3.bp.blogspot.com/-HEgFPjQkBq8/UCrDHPfOnvI/AAAAAAAAAOQ/WkNWd7vRRJE/s1600/Group+By+using+Multiple+aggregate+functions.png)

**Having clause** : used with group by. 

`Select City, SUM(Salary) as TotalSalary`

`from tblEmployee`

`Where Gender = 'Male'`

`group by City`

`Having City = 'London'`

**Diff having & where**

* WHERE clause can be used with - Select, Insert, and Update statements, where as HAVING clause can only be used with the Select statement.

* WHERE filters rows before aggregation (GROUPING), where as, HAVING filters groups, after the aggregations are performed.

* Aggregate functions cannot be used in the WHERE clause, unless it is in a sub query contained in a HAVING clause, whereas, aggregate functions can be used in Having clause.

5. Joins 

![Joins](http://2.bp.blogspot.com/-BPFVFKMch0U/UDATcsxRwFI/AAAAAAAAAPY/kq22InfDeaE/s1600/Joins+in+picture.png)


self join 

`Select E.Name as Employee, M.Name as Manager`

`from tblEmployee E`

`Left Join tblEmployee M`

`On E.ManagerId = M.EmployeeId`

6. **Replace Null**

Replacing NULL value using ISNULL() function: We are passing 2 parameters to IsNULL() function. If M.Name returns NULL, then 'No Manager' string is used as the replacement value.


SELECT E.Name as Employee, ISNULL(M.Name,'No Manager') as Manager
FROM tblEmployee E
LEFT JOIN tblEmployee M
ON E.ManagerID = M.EmployeeID

Replacing NULL value using CASE Statement:


SELECT E.Name as Employee, CASE WHEN M.Name IS NULL THEN 'No Manager' 
   ELSE M.Name END as Manager
FROM  tblEmployee E
LEFT JOIN tblEmployee M
ON   E.ManagerID = M.EmployeeID

Replacing NULL value using COALESCE() function: COALESCE() function, returns the first NON NULL value.


SELECT E.Name as Employee, COALESCE(M.Name, 'No Manager') as Manager
FROM tblEmployee E
LEFT JOIN tblEmployee M
ON E.ManagerID = M.EmployeeID




