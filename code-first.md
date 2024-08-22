```
//初始化
Add-Migration "Base schema" -context ApplicationDbContext
Update-Database -context ApplicationDbContext
update-database -migration:0 //退回初始狀態 (未Migration)
```