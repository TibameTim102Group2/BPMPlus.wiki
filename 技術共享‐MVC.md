<div align='center'> <h1> ➢ Code first 資料表增修流程</h1></div>

<br>
<br>
<br>
<br>

## 前置處理

### 1. 修改 ConnectionStrings

便於產生 Migrations script以及連結DB，Database改成BPMPlus

```
 "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\MSSQLLocalDB;Database=BPMPlus;Encrypt=True;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
```

### 2. 生成 UserTable


預設就會有 00000000000000_CreateIdentitySchema 這個 Migration，因此可以直接使用Update-Database -context ApplicationDbContext
之後有修改Model
可在主控台打指令自動生成 Migration Script

```
Add-Migration "Base schemas" -context ApplicationDbContext
Update-Database  -context ApplicationDbContext
```

<br>
如果想要退回上一版 DB

```
Update-Database " 上一個migration " -context ApplicationDbContext
Remove-Migration
```

<br>
如果已經到第一版了，還想繼續退回

```
update-database -migration:0
```

<br>
<br>

<br>
如果想要指定 Migration 的路徑，

```
//加上 -OutputDir [路徑]
Add-Migration "Your migration name" -OutputDir Data\Migrations -context ApplicationDbContext
```

<br>
<br>

接下來可以新增 User 欄位

要去修改ApplicationDbContext

Model 資料夾下 下新增 User.cs，並在之中新增需要客製的欄位 user 要繼承內建類別 IdentityUser

```
using Microsoft.AspNetCore.Identity;
using System.ComponentModel.DataAnnotations.Schema;
using System.ComponentModel.DataAnnotations;

namespace BPMPlus.Models
{
    public class User : IdentityUser
    {
        [Column(TypeName = "VARCHAR")]
        [MaxLength(20)]
        public string DepartmentId { get; set; }

        [MaxLength(20)]
        public string GradeId { get; set; }
        public bool UserIsActive { get; set; }
        public DateTime CreatedTime { get; set; }
        public DateTime UpdateTime { get; set; }
        [Column(TypeName = "VARCHAR")]
        [MaxLength(20)]
        public string TEL { get; set; }
    }
}

```
<br>
<br>

ApplicationDbContext.cs 加入以下 override (可以把專案預設的 Table 名稱改成自己想要的，例如 : AspNetUsers -> Users)
<img width="953" alt="image" src="https://github.com/user-attachments/assets/a2bc6ade-72d2-4944-a7d0-53f688bce6c3">

在 IdentityUserContext 後面加上角括號包起來的User <User>

```
protected override void OnModelCreating(ModelBuilder builder)
{
    base.OnModelCreating(builder);
    builder.Entity<User>(b =>
    {
        b.ToTable("Users");
    });
}
```
<br>
<br>

## 開始擴展 DB

### 3. 新增 table

例如要產生一個 Meeting 的 table<br>
在 Models 資料夾下加上 Meeting.cs<br>
內容打需要的欄位<br>

```
using System.ComponentModel.DataAnnotations.Schema;
using System.ComponentModel.DataAnnotations;
using Microsoft.EntityFrameworkCore;
using Azure;

namespace BPMPlus.Models
{
    public class Meeting
    {

        [Column(TypeName = "VARCHAR")]
        [MaxLength(20)]
        public string MeetingId { get; set; }
        [Column(TypeName = "VARCHAR")]
        [MaxLength(20)]
        public string MeetingRoom { get; set; }
        public DateTime StartTime { get; set; }
        public DateTime EndTime { get; set; }
        public string? Note {  get; set; }
        public DateTime CreatedTime { get; set; }
        public DateTime UpdateTime { get; set; }
    }
}

```

<br>
<br>
到 ApplicationDbContext.cs 去新增一行 

```
public DbSet<Meeting> Meeting { get; set; }//table 名稱設為 Meeting
```
<img width="926" alt="image" src="https://github.com/user-attachments/assets/b3e451d5-a503-48e4-be96-b5cea7b49eb3">
<br>
<br>
再打上兩行指令，生成 migration script 以及套用到 DB 上

```
Add-Migration "Add Meeting" -context ApplicationDbContext
Update-Database  -context ApplicationDbContext
```

<br>
<br>

讓非key 的欄位也能變成 unique
去 DB Context 那邊加一行
<img width="470" alt="image" src="https://github.com/user-attachments/assets/f523ef41-04a9-4f2d-bd91-551aada11a30">

```
b.ToTable("Users").HasAlternateKey(b => b.EmployeeId); 
```

<br>
<br>
讓 Visual Studio 自動生成兩個表的 Mapping table

```
public class User
{
    public int Id { get; set; }
    public List<Meeting> Meetings { get; } = [];
}

public class Meeting
{
    public int Id { get; set; }
    public List<User> Users{ get; } = [];
}

```

再打上兩行指令，生成 migration script 以及套用到 DB 上

```
Add-Migration "Add mapping table" -context ApplicationDbContext
Update-Database  -context ApplicationDbContext
```

<br>
<br>

最後加上 Controller 驗一下
<img width="959" alt="image" src="https://github.com/user-attachments/assets/01b87995-810f-42e7-99a0-e8cd74156bf5">

<br>
<br>

<br>
<br>
<br>
<br>

<div align='center'> <h1> ➢ Migration 注入假資料範例 </h1></div>

```
namespace BPMPlus.Data.Migrations
{
    public partial class Insertmockdatatomeetingstable : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.InsertData(
                table: "Meetings", // 確保這裡的表名與你的模型相匹配
                columns: new[] { "MeetingId", "MeetingRoom", "StartTime", "EndTime", "Note", "CreatedTime", "UpdateTime" },
                values: new object[,]
                {
                    { "Meeting001", "Room101", new DateTime(2024, 8, 25, 9, 0, 0), new DateTime(2024, 8, 25, 10, 0, 0), "Team Sync", new DateTime(2024, 8, 1), new DateTime(2024, 8, 1) },
                    { "Meeting002", "Room102", new DateTime(2024, 8, 25, 11, 0, 0), new DateTime(2024, 8, 25, 12, 0, 0), "Project Discussion", new DateTime(2024, 8, 2), new DateTime(2024, 8, 2) },
                    { "Meeting003", "Room103", new DateTime(2024, 8, 25, 13, 0, 0), new DateTime(2024, 8, 25, 14, 0, 0), "Client Meeting", new DateTime(2024, 8, 3), new DateTime(2024, 8, 3) }
                });
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DeleteData(
                table: "Meetings", // 確保這裡的表名與你的模型相匹配
                keyColumn: "MeetingId",
                keyValues: new object[] { "Meeting001", "Meeting002", "Meeting003" });
        }
    }
}
```
<br>
<br>
<br>
<br>

```
public class BloggingContext : DbContext
{
    public DbSet<Blog> Blogs { get; set; }
    public DbSet<Post> Posts { get; set; }

    public BloggingContext(DbContextOptions<BloggingContext> options)
        : base(options)
    {
    }

    protected override void OnConfiguring(DbContextOptionsBuilder options)
    {
    }

    public class Blog
    {
        [Key]
        [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
        public int BlogId { get; set; }

        public string Url { get; set; }

        public List<Post> Posts { get; } = new();
    }

    public class Post
    {
        [Key]
        [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
        public int PostId { get; set; }

        public string Title { get; set; }
        public string Content { get; set; }

        public int BlogId { get; set; }
        public Blog Blog { get; set; }
    }

    async Task DoSomething()
    {
        var context = new BloggingContext(default);
        var blogs = new Blog
        {
            Url = "http://blogs.msdn.com/adonet",
            Posts =
            {
                new Post()
                {
                    Title = "Hello World",
                    Content = "I wrote an app using EF Core!",
                    Blog = new Blog()
                },
                new Post()
                {
                    Title = "Goodbye World",
                    Content = "I wrote an"
                }
            }
        };

        Console.WriteLine("Adding blog");
        context.Blogs.Add(blogs);
        context.SaveChanges();

        Console.WriteLine("Saving changes");
    }
}
```

<div align='center'> <h1> ➢ Migration 新增並使用 appsettings.json 範例 Chatgpt 教學 </h1></div>

[點我](https://chatgpt.com/share/dd00b3ae-9641-4d63-9fe1-9d48244f6b70)
