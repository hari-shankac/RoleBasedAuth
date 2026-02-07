# Role-Based Authentication System

ASP.NET Core MVC application with PostgreSQL, Entity Framework Core, and Identity for role-based authentication.

## Features

- ✅ User Registration & Login
- ✅ Role-Based Authorization (Admin & User roles)
- ✅ PostgreSQL Database with Entity Framework Core
- ✅ ASP.NET Core Identity for authentication
- ✅ Student CRUD Operations with role-based permissions
- ✅ Responsive UI with Bootstrap 5

## Prerequisites

- .NET 10.0 SDK or later
- PostgreSQL Server
- Visual Studio 2022 or VS Code (optional)

## Database Configuration

1. Make sure PostgreSQL is installed and running
2. Update the connection string in `appsettings.json` if needed:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=RoleBasedAuthDb;Username=postgres;Password=postgres"
  }
}
```

## Setup Instructions

### 1. Apply Database Migrations

```bash
dotnet ef database update
```

This will create the database and all necessary tables.

### 2. Run the Application

```bash
dotnet run
```

The application will start on `https://localhost:5001` (or the port shown in the console).

## Default Users

The application automatically seeds two users on first run:

### Admin User
- **Email**: admin@admin.com
- **Password**: Admin@123
- **Permissions**: Full CRUD access (View, Create, Edit, Delete students)

### Regular User
- **Email**: user@user.com
- **Password**: User@123
- **Permissions**: Limited access (View and Create students only)

## Role Permissions

### User Role (Student)
- ✅ View all students
- ✅ Create new students
- ✅ View student details
- ❌ Cannot edit students
- ❌ Cannot delete students

### Admin Role
- ✅ View all students
- ✅ Create new students
- ✅ View student details
- ✅ Edit students
- ✅ Delete students

## Project Structure

```
RoleBasedAuth/
├── Controllers/
│   ├── AccountController.cs      # Handles registration, login, logout
│   ├── StudentController.cs      # CRUD operations with role-based auth
│   └── HomeController.cs         # Home page
├── Data/
│   └── ApplicationDbContext.cs   # EF Core DbContext
├── Models/
│   ├── ApplicationUser.cs        # Custom Identity user
│   └── Student.cs                # Student entity
├── ViewModels/
│   ├── RegisterViewModel.cs      # Registration form model
│   └── LoginViewModel.cs         # Login form model
├── Views/
│   ├── Account/                  # Login, Register, AccessDenied views
│   ├── Student/                  # CRUD views for students
│   ├── Home/                     # Home page
│   └── Shared/                   # Layout and shared views
├── Migrations/                   # EF Core migrations
├── Program.cs                    # Application configuration
└── appsettings.json             # Configuration settings
```

## Key Technologies

- **ASP.NET Core 10.0** - Web framework
- **Entity Framework Core 10.0** - ORM
- **ASP.NET Core Identity** - Authentication & authorization
- **PostgreSQL** - Database
- **Npgsql** - PostgreSQL provider for EF Core
- **Bootstrap 5** - UI framework
- **Bootstrap Icons** - Icon library

## Usage

1. Navigate to the home page
2. Click "Login" or "Register" to create an account
3. New users are automatically assigned the "User" role
4. Login with either the admin or user account to test different permissions
5. Navigate to "Students" to see the CRUD operations
6. Try editing/deleting as a User (should be denied)
7. Login as Admin to access all features

## Security Features

- Password requirements (uppercase, lowercase, digit, minimum 6 characters)
- Anti-forgery tokens on all forms
- Role-based authorization on controller actions
- Secure cookie-based authentication
- Email confirmation ready (can be enabled)

## Troubleshooting

### Database Connection Issues
- Ensure PostgreSQL is running
- Verify connection string in `appsettings.json`
- Check PostgreSQL credentials

### Migration Issues
```bash
# Remove migrations
dotnet ef migrations remove

# Create new migration
dotnet ef migrations add InitialCreate

# Update database
dotnet ef database update
```

### Port Already in Use
- Check `Properties/launchSettings.json` to change the port
- Or use: `dotnet run --urls "https://localhost:5002"`

## License

This project is for educational purposes.
