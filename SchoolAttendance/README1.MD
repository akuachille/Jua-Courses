# School Attendance System

## Steps of developing the project from Creating entities until you fetch the data and display them on the .razor page and then you can perform other functions like adding, updating, deleting and searching the data.(all clear step includeing the codes and all tools to use.)

Below is the complete step-by-step developer's guide for implementing Entity Framework Core (EF Core) with a Blazor Web App in a Clean/Onion Architecture (matching the `Domain`, `Application`, `Infrastructure`, and `Web` structure of this workspace).

---

### 🛠️ Prerequisites and Package Setup

To run database operations and migrations, install the necessary NuGet packages and CLI tools.

#### 1. Install EF Core Packages
Run these commands in your CLI from the solution root:
```bash
# Add SQLite Database Provider to the Infrastructure project
dotnet add Infrastructure/Infrastructure.csproj package Microsoft.EntityFrameworkCore.Sqlite

# Add EF Core Design (required for tooling/migrations) to the Web project
dotnet add Web/Web.csproj package Microsoft.EntityFrameworkCore.Design
```

#### 2. Install the EF Core Global Tool
To perform migrations from the command line, ensure the `dotnet-ef` global tool is installed:
```bash
dotnet tool install --global dotnet-ef
```

---

### 📂 Step 1: Create Domain Entities (`Core/Domain`)

Entities are pure C# classes representing database tables. We'll define `Student` and `AttendanceRecord` inside the Domain project.

#### `Student.cs`
Path: `Core/Domain/Entities/Student.cs`
```csharp
using System.ComponentModel.DataAnnotations;

namespace School_Attendance.Domain.Entities;

public class Student
{
    public int Id { get; set; }
    
    [Required(ErrorMessage = "First name is required.")]
    [StringLength(50, ErrorMessage = "First name cannot exceed 50 characters.")]
    public string FirstName { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Last name is required.")]
    [StringLength(50, ErrorMessage = "Last name cannot exceed 50 characters.")]
    public string LastName { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Email address is required.")]
    [EmailAddress(ErrorMessage = "Invalid email format.")]
    [StringLength(100, ErrorMessage = "Email cannot exceed 100 characters.")]
    public string Email { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Date of Birth is required.")]
    public DateTime DateOfBirth { get; set; } = DateTime.Today;
    
    // Navigation property for 1-to-many relationship
    public ICollection<AttendanceRecord> AttendanceRecords { get; set; } = new List<AttendanceRecord>();
}
```

#### `AttendanceRecord.cs`
Path: `Core/Domain/Entities/AttendanceRecord.cs`
```csharp
using System.ComponentModel.DataAnnotations;

namespace School_Attendance.Domain.Entities;

public class AttendanceRecord
{
    public int Id { get; set; }
    
    [Required]
    public int StudentId { get; set; }
    
    [Required]
    public DateTime Date { get; set; } = DateTime.Today;
    
    [Required]
    public bool IsPresent { get; set; }
    
    [StringLength(200)]
    public string Remarks { get; set; } = string.Empty;

    // Navigation property back to Student
    public Student? Student { get; set; }
}
```

---

### 💾 Step 2: Set Up DbContext (`Infrastructure`)

The `DbContext` coordinates Entity Framework features for our database.

#### `SchoolDbContext.cs`
Path: `Infrastructure/Data/SchoolDbContext.cs`
```csharp
using Microsoft.EntityFrameworkCore;
using School_Attendance.Domain.Entities;

namespace School_Attendance.Infrastructure.Data;

public class SchoolDbContext : DbContext
{
    public SchoolDbContext(DbContextOptions<SchoolDbContext> options) : base(options)
    {
    }

    public DbSet<Student> Students => Set<Student>();
    public DbSet<AttendanceRecord> AttendanceRecords => Set<AttendanceRecord>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Configure Student relationships, constraints, and cascading deletes
        modelBuilder.Entity<Student>(entity =>
        {
            entity.HasKey(e => e.Id);
        });

        modelBuilder.Entity<AttendanceRecord>()
            .HasOne(ar => ar.Student)
            .WithMany(s => s.AttendanceRecords)
            .HasForeignKey(ar => ar.StudentId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

---

### ⚙️ Step 3: Configure Connection String & Run Migrations

#### 1. Add SQLite Connection String in `appsettings.json`
Path: `Web/appsettings.json`
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=school_attendance.db"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

#### 2. Execute EF Core Migration Commands
Run these commands from the root directory to generate and apply migrations:
```bash
# Generate the initial migration files
dotnet ef migrations add InitialCreate --project Infrastructure/Infrastructure.csproj --startup-project Web/Web.csproj

# Create the SQLite database file and tables
dotnet ef database update --project Infrastructure/Infrastructure.csproj --startup-project Web/Web.csproj
```

---

### 🔌 Step 4: Define Services (`Core/Application` & `Infrastructure`)

To keep clean architectural boundaries, define interface abstractions in `Application` and implement them in `Infrastructure`.

#### `IStudentService.cs`
Path: `Core/Application/Interfaces/IStudentService.cs`
```csharp
using School_Attendance.Domain.Entities;

namespace School_Attendance.Application.Interfaces;

public interface IStudentService
{
    Task<List<Student>> GetAllStudentsAsync(string? searchTerm = null);
    Task<Student?> GetStudentByIdAsync(int id);
    Task AddStudentAsync(Student student);
    Task UpdateStudentAsync(Student student);
    Task DeleteStudentAsync(int id);
}
```

#### `StudentService.cs`
Path: `Infrastructure/Services/StudentService.cs`

> [!NOTE]
> **Important Blazor Lifetimes Practice:** Standard Scoped `DbContext` objects shouldn't be injected directly into long-lived Interactive Blazor Server circuits, as they can lead to concurrent query operations throwing exceptions. Instead, we use `IDbContextFactory<SchoolDbContext>` to generate short-lived, transient DbContext contexts for each operation.

```csharp
using Microsoft.EntityFrameworkCore;
using School_Attendance.Application.Interfaces;
using School_Attendance.Domain.Entities;
using School_Attendance.Infrastructure.Data;

namespace School_Attendance.Infrastructure.Services;

public class StudentService : IStudentService
{
    private readonly IDbContextFactory<SchoolDbContext> _contextFactory;

    public StudentService(IDbContextFactory<SchoolDbContext> contextFactory)
    {
        _contextFactory = contextFactory;
    }

    public async Task<List<Student>> GetAllStudentsAsync(string? searchTerm = null)
    {
        using var context = await _contextFactory.CreateDbContextAsync();
        var query = context.Students.AsQueryable();

        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            searchTerm = searchTerm.Trim().ToLower();
            query = query.Where(s => s.FirstName.ToLower().Contains(searchTerm) 
                                  || s.LastName.ToLower().Contains(searchTerm)
                                  || s.Email.ToLower().Contains(searchTerm));
        }

        return await query.ToListAsync();
    }

    public async Task<Student?> GetStudentByIdAsync(int id)
    {
        using var context = await _contextFactory.CreateDbContextAsync();
        return await context.Students.FirstOrDefaultAsync(s => s.Id == id);
    }

    public async Task AddStudentAsync(Student student)
    {
        using var context = await _contextFactory.CreateDbContextAsync();
        await context.Students.AddAsync(student);
        await context.SaveChangesAsync();
    }

    public async Task UpdateStudentAsync(Student student)
    {
        using var context = await _contextFactory.CreateDbContextAsync();
        context.Students.Update(student);
        await context.SaveChangesAsync();
    }

    public async Task DeleteStudentAsync(int id)
    {
        using var context = await _contextFactory.CreateDbContextAsync();
        var student = await context.Students.FindAsync(id);
        if (student != null)
        {
            context.Students.Remove(student);
            await context.SaveChangesAsync();
        }
    }
}
```

---

### 🔗 Step 5: Register Services inside Dependency Injection (`Web/Program.cs`)

Register the DbContextFactory and the StudentService dependencies inside the application builder.

Path: `Web/Program.cs`
```csharp
using Microsoft.EntityFrameworkCore;
using School_Attendance.Infrastructure.Data;
using School_Attendance.Application.Interfaces;
using School_Attendance.Infrastructure.Services;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

// 1. Configure the DbContextFactory for SQLite
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
builder.Services.AddDbContextFactory<SchoolDbContext>(options =>
    options.UseSqlite(connectionString));

// 2. Register the IStudentService application service as Scoped
builder.Services.AddScoped<IStudentService, StudentService>();

var app = builder.Build();
// ... (rest of the standard pipeline configuration)
```

---

### 🖥️ Step 6: Create Interactive Razor Page for CRUD & Search (`Web/Components/Pages`)

Now we build a single page `Students.razor` implementing search, show (Read), edit (Update), add (Create), and delete (Delete).

Path: `Web/Components/Pages/Students.razor`
```razor
@page "/students"
@using School_Attendance.Domain.Entities
@using School_Attendance.Application.Interfaces
@inject IStudentService StudentService
@rendermode InteractiveServer

<PageTitle>Students Directory</PageTitle>

<div class="container mt-4">
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h2 class="text-primary"><i class="bi bi-people-fill"></i> Student Directory</h2>
        <button class="btn btn-primary" @onclick="OpenAddModal">
            <span class="oi oi-plus" aria-hidden="true"></span> Add New Student
        </button>
    </div>

    <!-- Search / Filter Component (SEARCH) -->
    <div class="card mb-4 shadow-sm">
        <div class="card-body">
            <div class="row g-3 align-items-center">
                <div class="col-md-8">
                    <div class="input-group">
                        <span class="input-group-text bg-white"><i class="bi bi-search"></i></span>
                        <input type="text" class="form-control" placeholder="Search by first name, last name, or email..." 
                               @bind="searchTerm" @bind:event="oninput" @onkeyup="HandleSearch" />
                    </div>
                </div>
                <div class="col-md-4 d-grid gap-2 d-md-flex">
                    <button class="btn btn-outline-secondary w-100" @onclick="ClearSearch">Clear</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Data Display (READ) -->
    @if (students == null)
    {
        <div class="text-center my-5">
            <div class="spinner-border text-primary" role="status">
                <span class="visually-hidden">Loading records...</span>
            </div>
            <p class="mt-2 text-muted">Retrieving student logs...</p>
        </div>
    }
    else if (!students.Any())
    {
        <div class="alert alert-info text-center shadow-sm" role="alert">
            <i class="bi bi-info-circle-fill"></i> No student logs found. Try adding a new student or refining your search parameters.
        </div>
    }
    else
    {
        <div class="table-responsive shadow-sm rounded">
            <table class="table table-striped table-hover align-middle mb-0">
                <thead class="table-dark">
                    <tr>
                        <th scope="col">ID</th>
                        <th scope="col">First Name</th>
                        <th scope="col">Last Name</th>
                        <th scope="col">Email</th>
                        <th scope="col">Date of Birth</th>
                        <th scope="col" class="text-center">Actions</th>
                    </tr>
                </thead>
                <tbody>
                    @foreach (var student in students)
                    {
                        <tr>
                            <td>@student.Id</td>
                            <td><strong>@student.FirstName</strong></td>
                            <td>@student.LastName</td>
                            <td>@student.Email</td>
                            <td>@student.DateOfBirth.ToString("yyyy-MM-dd")</td>
                            <td class="text-center">
                                <div class="btn-group" role="group">
                                    <button class="btn btn-sm btn-outline-warning" @onclick="() => EditStudent(student)">
                                        Edit
                                    </button>
                                    <button class="btn btn-sm btn-outline-danger" @onclick="() => DeleteStudent(student.Id)">
                                        Delete
                                    </button>
                                </div>
                            </td>
                        </tr>
                    }
                </tbody>
            </table>
        </div>
    }
</div>

<!-- Modal Form Dialog (ADD/UPDATE & VALIDATION) -->
@if (isModalOpen)
{
    <div class="modal show d-block" tabindex="-1" style="background: rgba(0,0,0,0.5); z-index: 1050;">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content shadow-lg">
                <div class="modal-header bg-primary text-white">
                    <h5 class="modal-title">
                        @(currentStudent.Id == 0 ? "Add New Student Record" : "Update Student Record")
                    </h5>
                    <button type="button" class="btn-close btn-close-white" @onclick="CloseModal"></button>
                </div>
                <EditForm Model="currentStudent" OnValidSubmit="SaveStudent">
                    <DataAnnotationsValidator />
                    <div class="modal-body">
                        <div class="mb-3">
                            <label class="form-label font-weight-bold">First Name</label>
                            <InputText class="form-control" @bind-Value="currentStudent.FirstName" placeholder="Enter first name" />
                            <ValidationMessage For="@(() => currentStudent.FirstName)" class="text-danger small" />
                        </div>
                        
                        <div class="mb-3">
                            <label class="form-label font-weight-bold">Last Name</label>
                            <InputText class="form-control" @bind-Value="currentStudent.LastName" placeholder="Enter last name" />
                            <ValidationMessage For="@(() => currentStudent.LastName)" class="text-danger small" />
                        </div>
                        
                        <div class="mb-3">
                            <label class="form-label font-weight-bold">Email Address</label>
                            <InputText class="form-control" @bind-Value="currentStudent.Email" placeholder="example@school.com" />
                            <ValidationMessage For="@(() => currentStudent.Email)" class="text-danger small" />
                        </div>
                        
                        <div class="mb-3">
                            <label class="form-label font-weight-bold">Date of Birth</label>
                            <InputDate class="form-control" @bind-Value="currentStudent.DateOfBirth" />
                            <ValidationMessage For="@(() => currentStudent.DateOfBirth)" class="text-danger small" />
                        </div>
                    </div>
                    <div class="modal-footer bg-light">
                        <button type="button" class="btn btn-secondary" @onclick="CloseModal">Cancel</button>
                        <button type="submit" class="btn btn-success px-4">Save Record</button>
                    </div>
                </EditForm>
            </div>
        </div>
    </div>
}

@code {
    private List<Student>? students;
    private string searchTerm = string.Empty;
    private bool isModalOpen = false;
    private Student currentStudent = new();

    protected override async Task OnInitializedAsync()
    {
        await LoadStudents();
    }

    private async Task LoadStudents()
    {
        students = await StudentService.GetAllStudentsAsync(searchTerm);
    }

    private async Task HandleSearch()
    {
        await LoadStudents();
    }

    private async Task ClearSearch()
    {
        searchTerm = string.Empty;
        await LoadStudents();
    }

    private void OpenAddModal()
    {
        currentStudent = new Student { DateOfBirth = DateTime.Today.AddYears(-15) };
        isModalOpen = true;
    }

    private void EditStudent(Student student)
    {
        // Clone mapping to prevent modifying data values on grid instantly before save
        currentStudent = new Student
        {
            Id = student.Id,
            FirstName = student.FirstName,
            LastName = student.LastName,
            Email = student.Email,
            DateOfBirth = student.DateOfBirth
        };
        isModalOpen = true;
    }

    private async Task SaveStudent()
    {
        if (currentStudent.Id == 0)
        {
            await StudentService.AddStudentAsync(currentStudent);
        }
        else
        {
            await StudentService.UpdateStudentAsync(currentStudent);
        }
        
        CloseModal();
        await LoadStudents();
    }

    private async Task DeleteStudent(int id)
    {
        await StudentService.DeleteStudentAsync(id);
        await LoadStudents();
    }

    private void CloseModal()
    {
        isModalOpen = false;
    }
}
```


