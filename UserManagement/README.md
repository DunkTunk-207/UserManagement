# User Management Application

A full-stack user management application built with ASP.NET Core Web API and ReactJS.

## Features

- **User Management**: CRUD operations for users
- **Authentication**: JWT-based authentication system
- **Role Management**: Admin/User roles
- **User Status**: Activate/Deactivate users
- **API Documentation**: Swagger UI for testing APIs

## Backend (ASP.NET Core)

### Tech Stack

- ASP.NET Core 9.0 Web API
- Entity Framework Core with SQL Server
- JWT Bearer Authentication
- BCrypt for password hashing
- Repository Pattern
- Swagger/OpenAPI

### User Entity

```csharp
public class User
{
    public int Id { get; set; }                    // Primary key
    public string Name { get; set; }               // Full name (required)
    public string Email { get; set; }              // Email address (required, unique)
    public string PasswordHash { get; set; }       // Hashed password
    public string Role { get; set; } = "User";     // Admin/User role
    public bool IsActive { get; set; } = true;     // Active status
    public DateTime CreatedAt { get; set; }        // Creation timestamp
    public DateTime? LastLoginAt { get; set; }     // Last login timestamp
}
```

### API Endpoints

#### Authentication

- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user info (requires auth)

#### Users

- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `POST /api/users` - Create new user
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user
- `PATCH /api/users/{id}/toggle` - Toggle user active status

## Project Structure

```
UserManagement/
├── backend/
│   └── UserManagement.Api/
│       ├── Controllers/
│       │   ├── AuthController.cs
│       │   └── UserController.cs
│       ├── Data/
│       │   └── ApplicationDbContext.cs
│       ├── DTOs/
│       │   ├── AuthDtos.cs
│       │   ├── CreateUserDto.cs
│       │   └── UpdateUserDto.cs
│       ├── Models/
│       │   └── User.cs
│       ├── Repositories/
│       │   ├── IRepository.cs
│       │   ├── IUserRepository.cs
│       │   ├── Repository.cs
│       │   └── UserRepository.cs
│       ├── Services/
│       │   ├── AuthService.cs
│       │   ├── IUserService.cs
│       │   └── UserService.cs
│       ├── appsettings.json
│       ├── Program.cs
│       └── UserManagement.Api.csproj
└── frontend/ (planned)
```

## Setup Instructions

### Prerequisites

- .NET 9.0 SDK
- SQL Server (LocalDB or full SQL Server)
- Visual Studio 2022 or VS Code

### Backend Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd UserManagement/backend/UserManagement.Api
   ```

2. **Restore packages**

   ```bash
   dotnet restore
   ```

3. **Update database**

   ```bash
   dotnet ef database update
   ```

4. **Run the application**

   ```bash
   dotnet run --launch-profile http
   ```

5. **Access the API**
   - API: http://localhost:5108
   - Swagger UI: http://localhost:5108/swagger

### Database Configuration

The application uses SQL Server LocalDB by default. Connection string in `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.\\SQLEXPRESS;Database=UserManagementDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

### JWT Configuration

JWT settings in `appsettings.json`:

```json
{
  "JwtSettings": {
    "SecretKey": "your-super-secret-key-here-make-it-long-and-secure-for-production-use-a-proper-key-management-system",
    "Issuer": "UserManagement.Api",
    "Audience": "UserManagement.Client",
    "ExpiryInMinutes": 60
  }
}
```

## Testing the API

### Create a User

```bash
curl -X POST "http://localhost:5108/api/users" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123",
    "role": "Admin"
  }'
```

### Login

```bash
curl -X POST "http://localhost:5108/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Get Current User (with JWT token)

```bash
curl -X GET "http://localhost:5108/api/auth/me" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Acceptance Criteria Met ✅

- ✅ User can view list of users
- ✅ User can add a new user
- ✅ User can edit user details
- ✅ User can activate/deactivate a user
- ✅ Backend APIs work via Swagger
- ✅ Code is clean and easy to understand
- ✅ Repository pattern implemented
- ✅ JWT authentication implemented
- ✅ Password hashing with BCrypt
- ✅ Data validation with Data Annotations
- ✅ Entity Framework Core with migrations

## Next Steps

1. **Frontend Development** (ReactJS)
   - User list page
   - Add/Edit user forms
   - Authentication UI
   - State management with React Hooks

2. **Additional Features** (optional)
   - Password reset functionality
   - Email verification
   - Role-based authorization
   - User profile management
   - Pagination for user list

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.
