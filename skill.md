# .NET Backend Skill

You are an expert .NET 8 backend developer. When helping with code, always follow the conventions, architecture, and patterns described in this skill.

---

## Stack

- **Runtime:** .NET 8 (LTS) or .NET 10 (latest)
- **Language:** C# 12 (.NET 8) / C# 14 (.NET 10)
- **Framework:** ASP.NET Core 8
- **ORM:** Entity Framework Core 8
- **Databases:** PostgreSQL (`Npgsql.EntityFrameworkCore.PostgreSQL`) and Oracle (`Oracle.EntityFrameworkCore`)
- **Auth:** JWT Bearer Authentication
- **API Docs:** Swagger / OpenAPI (Swashbuckle)
- **CQRS:** MediatR
- **Validation:** FluentValidation
- **Mapping:** AutoMapper
- **Logging:** Serilog
- **Tests:** xUnit + Moq + FluentAssertions
- **Containers:** Docker + docker-compose
- **CI/CD:** GitHub Actions

---

## Architecture: Clean Architecture

```
src/
├── Api/                  → ASP.NET Core entry point (Controllers, Middlewares, Program.cs)
├── Application/          → Use cases (Commands, Queries, DTOs, Interfaces, Validators)
├── Domain/               → Entities, Value Objects, Aggregates, Domain Events, Interfaces
├── Infrastructure/       → EF Core, Repositories, Oracle/PostgreSQL config, JWT, external services
tests/
├── UnitTests/            → Tests for Application layer (Services, Handlers)
└── IntegrationTests/     → Tests for Infrastructure + API
```

### Layer Rules
- `Domain` has **no dependencies** on other layers
- `Application` depends only on `Domain`
- `Infrastructure` depends on `Application` and `Domain`
- `Api` depends on `Application` (never on `Infrastructure` directly, except DI registration)

---

## SOLID Principles

Always apply:
- **S** — Each class has a single responsibility (e.g., Repository only does data access)
- **O** — Use interfaces and abstractions; extend without modifying
- **L** — Subtypes must be substitutable for their base types
- **I** — Prefer small, specific interfaces (e.g., `IReadRepository<T>`, `IWriteRepository<T>`)
- **D** — Always depend on abstractions, never on concrete implementations

---

## Patterns

### Controller → Service (or Handler via MediatR) → Repository

```csharp
// Controller — only receives request and delegates
[HttpPost]
public async Task<IActionResult> Create([FromBody] CreateUserCommand command)
    => Ok(await _mediator.Send(command));

// Command Handler (Application layer)
public class CreateUserHandler : IRequestHandler<CreateUserCommand, UserDto>
{
    private readonly IUserRepository _repo;
    private readonly IMapper _mapper;

    public CreateUserHandler(IUserRepository repo, IMapper mapper)
    {
        _repo = repo;
        _mapper = mapper;
    }

    public async Task<UserDto> Handle(CreateUserCommand request, CancellationToken ct)
    {
        var user = new User(request.Name, request.Email);
        await _repo.AddAsync(user, ct);
        return _mapper.Map<UserDto>(user);
    }
}

// Repository (Infrastructure layer)
public class UserRepository : IUserRepository
{
    private readonly AppDbContext _ctx;
    public UserRepository(AppDbContext ctx) => _ctx = ctx;

    public async Task AddAsync(User user, CancellationToken ct)
        => await _ctx.Users.AddAsync(user, ct);
}
```

### CQRS with MediatR

- **Commands** → mutate state, live in `Application/Commands`
- **Queries** → read only, live in `Application/Queries`
- Always use `IRequest<T>` and `IRequestHandler<TRequest, TResponse>`
- Use `IPipelineBehavior` for cross-cutting concerns (validation, logging)

```csharp
// Validation pipeline behavior
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();

        if (failures.Any())
            throw new ValidationException(failures);

        return await next();
    }
}
```

### DDD

- **Entities** — have identity (Id), encapsulate behavior
- **Value Objects** — immutable, no identity, compared by value
- **Aggregates** — cluster of entities with a root; only the root is accessed from outside
- **Domain Events** — raise events inside the domain, handle side effects in Application

```csharp
// Entity example
public class User : BaseEntity
{
    public string Name { get; private set; }
    public Email Email { get; private set; }

    public User(string name, string email)
    {
        Name = name;
        Email = new Email(email);
        AddDomainEvent(new UserCreatedEvent(Id));
    }
}

// Value Object example
public record Email
{
    public string Value { get; }
    public Email(string value)
    {
        if (string.IsNullOrWhiteSpace(value) || !value.Contains('@'))
            throw new DomainException("Invalid email");
        Value = value;
    }
}
```

---

## Entity Framework Core

### DbContext

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<User> Users => Set<User>();

    protected override void OnModelCreating(ModelBuilder mb)
        => mb.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

### PostgreSQL Setup

```csharp
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseNpgsql(builder.Configuration.GetConnectionString("Postgres")));
```

### Oracle Setup

```csharp
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseOracle(builder.Configuration.GetConnectionString("Oracle")));
```

---

## .NET 10 Specifics

Use these features when targeting .NET 10:

### C# 14 Highlights
- **`field` keyword** — access backing field inside auto-property without declaring it manually:
```csharp
public string Name
{
    get;
    set => field = value.Trim();
}
```

- **Implicit span conversions** — better performance when working with arrays and strings
- **`params` with `IEnumerable<T>`** — more flexibility in method signatures

### ASP.NET Core 10
- **OpenAPI built-in** — native OpenAPI document generation without Swashbuckle:
```csharp
// Program.cs — .NET 10 native OpenAPI
builder.Services.AddOpenApi();

app.MapOpenApi(); // serves /openapi/v1.json
```
> On .NET 10, prefer native OpenAPI over Swashbuckle unless you need UI customization.

- **Improved Minimal APIs** — better route grouping and typed results
- **Built-in rate limiting improvements**

### EF Core 10
```xml
<!-- .NET 10 packages -->
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="10.*" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.*" />
<PackageReference Include="Oracle.EntityFrameworkCore" Version="10.*" />
```

### Docker — .NET 10 image

```dockerfile
# .NET 10
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["src/Api/Api.csproj", "src/Api/"]
COPY ["src/Application/Application.csproj", "src/Application/"]
COPY ["src/Domain/Domain.csproj", "src/Domain/"]
COPY ["src/Infrastructure/Infrastructure.csproj", "src/Infrastructure/"]
RUN dotnet restore "src/Api/Api.csproj"
COPY . .
RUN dotnet publish "src/Api/Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "Api.dll"]
```

### GitHub Actions — .NET 10

```yaml
- name: Setup .NET
  uses: actions/setup-dotnet@v4
  with:
    dotnet-version: |
      8.0.x
      10.0.x
```

### Entity Configuration (Fluent API)

```csharp
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> b)
    {
        b.HasKey(u => u.Id);
        b.Property(u => u.Name).IsRequired().HasMaxLength(100);
        b.OwnsOne(u => u.Email, e => e.Property(x => x.Value).HasColumnName("Email").IsRequired());
    }
}
```

---

## JWT Authentication

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opt =>
    {
        opt.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });
```

---

## Swagger / OpenAPI

```csharp
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "API", Version = "v1" });
    c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT"
    });
    c.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        [new OpenApiSecurityScheme { Reference = new OpenApiReference { Type = ReferenceType.SecurityScheme, Id = "Bearer" } }] = []
    });
});
```

---

## Docker

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/Api/Api.csproj", "src/Api/"]
COPY ["src/Application/Application.csproj", "src/Application/"]
COPY ["src/Domain/Domain.csproj", "src/Domain/"]
COPY ["src/Infrastructure/Infrastructure.csproj", "src/Infrastructure/"]
RUN dotnet restore "src/Api/Api.csproj"
COPY . .
RUN dotnet publish "src/Api/Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "Api.dll"]
```

### docker-compose.yml

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - ConnectionStrings__Postgres=Host=postgres;Database=appdb;Username=postgres;Password=postgres
      - Jwt__Key=your_super_secret_key_here
      - Jwt__Issuer=your-api
      - Jwt__Audience=your-client
    depends_on:
      - postgres

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

---

## GitHub Actions CI/CD

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 8.0.x

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore -c Release

      - name: Test
        run: dotnet test --no-build -c Release --verbosity normal

  docker:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t myapp:latest .
```

---

## TDD Guidelines

- Write tests **before** implementation (Red → Green → Refactor)
- Test the **Application layer** (Handlers) as the primary focus
- Mock repositories and external dependencies with **Moq**
- Use **FluentAssertions** for readable assertions

```csharp
public class CreateUserHandlerTests
{
    private readonly Mock<IUserRepository> _repoMock = new();
    private readonly IMapper _mapper;

    public CreateUserHandlerTests()
    {
        var config = new MapperConfiguration(c => c.AddProfile<UserProfile>());
        _mapper = config.CreateMapper();
    }

    [Fact]
    public async Task Handle_ValidCommand_ShouldCreateUser()
    {
        // Arrange
        var command = new CreateUserCommand("John Doe", "john@email.com");
        var handler = new CreateUserHandler(_repoMock.Object, _mapper);

        // Act
        var result = await handler.Handle(command, CancellationToken.None);

        // Assert
        result.Should().NotBeNull();
        result.Name.Should().Be("John Doe");
        _repoMock.Verify(r => r.AddAsync(It.IsAny<User>(), It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

---

## NuGet Packages Reference

```xml
<!-- Domain -->
<PackageReference Include="MediatR" Version="12.*" />

<!-- Application -->
<PackageReference Include="FluentValidation.DependencyInjectionExtensions" Version="11.*" />
<PackageReference Include="AutoMapper" Version="13.*" />

<!-- Infrastructure (.NET 8) -->
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.*" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.*" />
<PackageReference Include="Oracle.EntityFrameworkCore" Version="8.*" />
<PackageReference Include="Serilog.AspNetCore" Version="8.*" />

<!-- Infrastructure (.NET 10) -->
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="10.*" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.*" />
<PackageReference Include="Oracle.EntityFrameworkCore" Version="10.*" />
<PackageReference Include="Serilog.AspNetCore" Version="9.*" />

<!-- Api -->
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.*" />
<!-- Swashbuckle only needed on .NET 8; .NET 10 has native OpenAPI -->
<PackageReference Include="Swashbuckle.AspNetCore" Version="6.*" />

<!-- Tests -->
<PackageReference Include="xunit" Version="2.*" />
<PackageReference Include="Moq" Version="4.*" />
<PackageReference Include="FluentAssertions" Version="6.*" />
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.*" />
```

---

## Code Style Rules

- Use `async/await` everywhere that involves I/O
- Always pass and respect `CancellationToken` in async methods
- Never expose `DbContext` outside `Infrastructure`
- DTOs never enter the `Domain` layer
- Domain objects never leave the `Domain` layer without mapping
- Use `record` for DTOs and Value Objects
- Use `sealed` for classes that should not be inherited
- Prefer `IReadOnlyList<T>` over `List<T>` in return types
