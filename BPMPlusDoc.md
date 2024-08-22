**團隊成員**<br>
成員1:Ian林 Ian Lin<br>
成員2:Rupert趙<br>
成員3:Bob鄭<br>
成員4:Jamie涂<br>
成員5:Risa<br>

# 專案資訊

## 專案名稱 : BPM Plus

## 程式碼管理及規範

[Github organization](https://www.notion.so/Github-organization-ae7aa8a8f337457cbd41a5fd5d980c8d?pvs=21)

## 程式碼風格規範

## 使用技術及軟體開發架構(程式語言、框架、套件)

### MVC

### Code first
<details open>

增加 migration script

```bash
Add-Migration "Base Schema" -context ApplicationDbContext
```

建立資料表

```bash
Update-Database -context ApplicationDbContext
```
</details>

### orm

增加 model CRUD 基準

```bash
Scaffold-DbContext "Data Source=(localdb)\ProjectModels;Initial Catalog=Northwind;Integrated Security=true;TrustServerCertificate=true;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -t Categories,Products -NoOnConfiguring
```

## Github 連結

[https://github.com/TimbameTim102Group2](https://github.com/TimbameTim102Group2)

## User Stories

https://miro.com/app/board/uXjVKsThL-Y=/

## 線框圖與專案架構

[https://www.figma.com/board/X8XUObtwqiBiYyRZzByqDH/BPM(%E6%9A%AB%E5%90%8D)?node-id=1-205&t=nsT4BU3BeDnze9iL-4](https://www.figma.com/board/X8XUObtwqiBiYyRZzByqDH/BPM(%E6%9A%AB%E5%90%8D)?node-id=1-205&t=nsT4BU3BeDnze9iL-4)

[https://www.figma.com/board/X8XUObtwqiBiYyRZzByqDH/BPM(%E6%9A%AB%E5%90%8D)?node-id=1-204&t=nsT4BU3BeDnze9iL-4](https://www.figma.com/board/X8XUObtwqiBiYyRZzByqDH/BPM(%E6%9A%AB%E5%90%8D)?node-id=1-204&t=nsT4BU3BeDnze9iL-4)