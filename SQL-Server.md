R & Python on SQL Server:

sp_execute_external_scripts:

for info on how to execute R & Python in SQL Server, take a look at the following documentations on Microsoft Doc:  
*  [sp_execute_external_script (Transact-SQL)](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-execute-external-script-transact-sql?view=sql-server-ver15)  

*  [Quickstart: Run simple Python scripts with SQL machine learning](https://docs.microsoft.com/en-us/sql/machine-learning/tutorials/quickstart-python-create-script?view=sql-server-ver15)  

examples:

Python:

```
EXEC sp_execute_external_script 
@language =N'Python',
@script=N'OutputDataSet = InputDataSet', 
@input_data_1 = N'SELECT 1 as col' 

```

R:

```
EXEC sp_execute_external_script 
@language =N'R',
@script=N'OutputDataSet <- InputDataSet', 
@input_data_1 = N'SELECT 1 as col' 

```

You can use

```
WITH RESULT SETS((tm_srs_id INT NOT NULL,
		  fisc_wk INT NOT NULL,
		  actv_srvc_unt_cnt INT NOT NULL));
```
 for defining the result schema




R & Python Packages:

https://dzone.com/articles/adding-python-packages-to-sql-server-2017

https://docs.microsoft.com/en-us/sql/machine-learning/package-management/install-additional-python-packages-on-sql-server?view=sql-server-ver15

https://docs.microsoft.com/en-us/sql/machine-learning/package-management/install-additional-r-packages-on-sql-server?view=sql-server-ver15


https://docs.microsoft.com/en-us/sql/machine-learning/package-management/python-package-information?view=sql-server-ver15