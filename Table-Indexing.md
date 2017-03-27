In a table in our Oracle installation we have a table with an index on two of the columns (X and Y). If I do a query on the table with a where clause only touching column X, will Oracle be able to use the index?
For example:
Table Y: Col_A, Col_B, Col_C,
Index exists on (Col_A, Col_B)
SELECT * FROM Table_Y WHERE Col_A = 'STACKOVERFLOW';
Will the index be used, or will a table scan be done?  

** Execution plan selection depend on whether you are choosing the first or the second column in the index. That is if you are choosing the first column you get an index range scan but if you are selecting the second column you get a full table scan.  

An index on (id, text) first indexes by id, then text respectively.
•	If you query by id, this index will be used.
•	If you query by id & text, this index will be used.
•	If you query by text, this index will NOT be used.  

It depends.
You could check it by letting Oracle explain the execution plan:
EXPLAIN PLAN FOR 
   SELECT * FROM Table_Y WHERE Col_A = 'STACKOVERFLOW';
and then
select * from table(dbms_xplan.display);
So, for example with
create table table_y (
  col_a varchar2(30),
  col_b varchar2(30),
  col_c varchar2(30)
);  


create unique index table_y_ix on table_y (col_a, col_b);
and then a
explain plan for
  select * from table_y
  where col_a = 'STACKOVERFLOW';  


select * from table(dbms_xplan.display);
The plan (on my installation) looks like:  

------------------------------------------------------------------------------------------
| Id  | Operation                   | Name       | Rows  | Bytes | Cost (%CPU)| Time     |
------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT            |            |     1 |    51 |     1   (0)| 00:00:01 |
|   1 |  TABLE ACCESS BY INDEX ROWID| TABLE_Y    |     1 |    51 |     1   (0)| 00:00:01 |
|*  2 |   INDEX RANGE SCAN          | TABLE_Y_IX |     1 |       |     1   (0)| 00:00:01 |
------------------------------------------------------------------------------------------  


Predicate Information (identified by operation id):
---------------------------------------------------

   2 - access("COL_A"='STACKOVERFLOW')
ID 2 shows you, that the index TABLE_Y_IX is indeed used for an index range scan.
If on another installation Oracle chooses to use the index is dependend on many things. It's Oracle's query optimizer that makes this decision.
Update If you feel you're be better off (performance wise, that is) if Oracle used the index, you might want to try the + index_asc(...) (see index hint)  

So in your case that would be something like
SELECT /*+ index_asc(TABLE_Y TABLE_Y_IX) */ * 
  FROM Table_Y 
 WHERE Col_A = 'STACKOVERFLOW';  

Additionally, I would ensure that you have gathered statistics on the table and its columns. You can check the date of the last gathering of statistics with a
select last_analyzed from dba_tables where table_name = 'TABLE_Y';
and
select column_name, last_analyzed from dba_tab_columns where table_name = 'TABLE_Y';
If there are no statistics or if they're stale, make yourself familiar with the dbms_stats package to gather such statistics.
These statistics are the data that the query optimizer relies on heavily to make its decisions.  

[Indexing link1](http://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys)

•	If the INDEX hint specifies a single available index, then the database performs a scan on this index. The optimizer does not consider a full table scan or a scan of another index on the table.  

•	For a hint on a combination of multiple indexes, Oracle recommends using INDEX_COMBINE rather than INDEX, because it is a more versatile hint. If the INDEX hint specifies a list of available indexes, then the optimizer considers the cost of a scan on each index in the list and then performs the index scan with the lowest cost. The database can also choose to scan multiple indexes from this list and merge the results, if such an access path has the lowest cost. The database does not consider a full table scan or a scan on an index not listed in the hint.  

•	If the INDEX hint specifies no indexes, then the optimizer considers the cost of a scan on each available index on the table and then performs the index scan with the lowest cost. The database can also choose to scan multiple indexes and merge the results, if such an access path has the lowest cost. The optimizer does not consider a full table scan.  

  
[Indexing Link 2](http://docs.oracle.com/cd/E11882_01/server.112/e41084/sql_elements006.htm#SQLRF50406 )
  
**Clustered and Non-clustered index:**
1.	Only one clustered index per table, where as you can have more than one non-clustered index.
2.	Clustered index is faster than a non-clustered index. Because the non-clustered index has to refer back to the table, if the selected columns is not present in the index.
3.	Clustered index determines the storage order of rows in the table, and hence doesn’t require additional disk space, where as a non-clustered index is stored separately from the table, additional storage space is required. The amount of space required will depend on the size of the table, and the number and types of columns used in the index.
  
**Defaults: **
By default, PRIMARY KEY constraint creates a unique clustered index. Whereas a UNIQUE constraint 	creates a unique Non-clustered index. These defaults can be changed if you wish to.
UNIQUENESS is a property of an index, and both CLUSTERED and NON CLUSTERED indexes can be unique.
Create Unique NonClustered Index UIX tblEmployee FirstName_LastName
On tblEmployee(FirstName,LastName)
  
**Difference between unique Constraint and unique index**
There are no major differences between a unique constraint and unique index. Infact, when you add a unique constraint, a unique index gets created behind the scenes.
When should you be creating a Unique constraint over a unique index.
To make our intentions clear, create a unique constraint when data integrity is the objective. This makes the objective of the index very clear. In either cases, data is validated in the same manner and the query optimizer does not differentiate between a unique index created by a unique constraint or manually created.  


**Insert, Update and Delete statements can become slow**: When DML (Data modification language) statements (INSERT, UPDATE, DELETE) modifies data in a table, the data in all the indexes also needs to be updated. Indexes can help to search, to locate the rows, that we want to delete, but too many indexes to update can actually hurt the performance of data modifications.  

**What is a covering query**: If all the columns that you have requested in the select clause of query, are present in the index, then there is no need to lookup in the table again. The requested columns data can be simply returned from the index.  

**A clustered index, always covers a query,** Since it contains all of the data in a table. A composite index is an index on two or more columns. Both clustered and non –clustered indexes can be composite indexes. To a certain extent, a composite index, can cover a query.  



