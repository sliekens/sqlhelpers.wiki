# Syntax
```sql
dbo.TableExists( name )
```

# Arguments
`name`  
**sysname**, required  
The name and optional schema name of a table.  
When no schema name is specified, the default schema is used.
 
# Return Types

**bit**, not null  
A value indicating whether a table with the specified name exists.
 
# Usage Examples
```sql
IF dbo.TableExists('dbo.Products') = 0
BEGIN
	 CREATE TABLE dbo.Products(Id int, Name nvarchar(max));
END
```

```sql
IF dbo.TableExists('Products') = 1
BEGIN
	 DROP TABLE Products;
END
```