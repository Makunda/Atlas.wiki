# Database Migration

### Get the full path ( Top -- > bottom ) of the table
```
MATCH (o:Object:Application) 
WHERE o.Type="Oracle Table"
OPTIONAL MATCH path=(o)<-[*..5]-(m:Object) 
WHERE m.Type CONTAINS "Oracle"
RETURN SPLIT(o.FullName, '.')[0] as Schema, o.FullName as `FullName`, 
o.Name as `Name`,  
CASE WHEN  max(LENGTH(path) + 1) IS NULL THEN 1 ELSE  max(LENGTH(path) + 1) END as `Length Path`, 
COUNT(DISTINCT m) as `Number of objects`
```


### Merge SQL Files
```
$outfile = "../SQLMerge.sql"
Get-ChildItem -Path $path -Filter "*.sql" | Get-Content | Add-Content -Path $outfile
``` 