# Canducci Projects

A collection of .NET libraries, integrations, and developer tools published under the **Canducci** name.

The projects focus on practical components for application development, including data access, ASP.NET Core, security, validation, productivity, and integrations.

- **NuGet profile:** [canducci](https://www.nuget.org/profiles/canducci)
- **GitHub:** [fulviocanducci](https://github.com/fulviocanducci)
- **Packages:** [Browse all Canducci packages on NuGet](https://www.nuget.org/profiles/canducci)

> The NuGet profile currently lists 38 packages. This catalog groups related packages together where that makes the ecosystem easier to understand. This catalog is a curated overview. Package versions and download counts change over time; use the NuGet package pages for the latest release information.

## Contents

- [Data access and persistence](#data-access-and-persistence)
- [ASP.NET Core and web development](#aspnet-core-and-web-development)
- [Security and validation](#security-and-validation)
- [Data, files, and productivity](#data-files-and-productivity)
- [Integrations and utilities](#integrations-and-utilities)
- [Legacy packages](#legacy-packages)
- [Contributing](#contributing)

## Data access and persistence

### Canducci.MongoDB.Repository

A repository abstraction for MongoDB with dependency injection, dynamic proxy support, synchronous and asynchronous operations, and pagination. Version 4 introduces an interface-first approach: applications can declare repository interfaces based on `IRepository<TEntity>` and let the library generate implementations dynamically.

- NuGet: [Canducci.MongoDB.Repository](https://www.nuget.org/packages/Canducci.MongoDB.Repository/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.MongoDB.Repository)

### Canducci.EntityFrameworkCore.Relationships

Entity Framework Core extensions for synchronizing navigation collections. Synchronization adds missing relationships and removes relationships that are no longer requested, using entity keys or tracked related entities. It provides synchronous and asynchronous APIs for both `DbContext` and `DbSet<TEntity>`, and leaves saving changes to the application.

- NuGet: [Canducci.EntityFrameworkCore.Relationships](https://www.nuget.org/packages/Canducci.EntityFrameworkCore.Relationships/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.EntityFrameworkCore.Relationships)

### Canducci.Pagination

A pagination library for .NET applications. It provides paginated result collections that can be used to expose page information and navigate through data sets.

- NuGet: [Canducci.Pagination](https://www.nuget.org/packages/Canducci.Pagination/)

### Canducci.Pagination.Mvc

MVC and Razor Pages integration for the Canducci pagination ecosystem. It provides helpers for rendering pagination navigation in ASP.NET Core views.

- NuGet: [Canducci.Pagination.Mvc](https://www.nuget.org/packages/Canducci.Pagination.Mvc/)

### Canducci.SoftDelete

Entity Framework Core functionality for soft deletion, allowing records to be logically deleted instead of being physically removed from the database.

- NuGet: [Canducci.SoftDelete](https://www.nuget.org/packages/Canducci.SoftDelete/)

### Canducci.EntityFrameworkCore.Timestamps

Entity Framework Core support for timestamp properties such as creation and update dates.

- NuGet: [Canducci.EntityFrameworkCore.Timestamps](https://www.nuget.org/packages/Canducci.EntityFrameworkCore.Timestamps/)

### Canducci.SqlKata.Dapper family

A set of integrations combining [SqlKata](https://sqlkata.com/) and [Dapper](https://github.com/DapperLib/Dapper), with database-specific packages for PostgreSQL, MySQL, and SQL Server.

| Package | Database |
| --- | --- |
| [Canducci.SqlKata.Dapper](https://www.nuget.org/packages/Canducci.SqlKata.Dapper/) | Core integration |
| [Canducci.SqlKata.Dapper.Postgres](https://www.nuget.org/packages/Canducci.SqlKata.Dapper.Postgres/) | PostgreSQL |
| [Canducci.SqlKata.Dapper.MySql](https://www.nuget.org/packages/Canducci.SqlKata.Dapper.MySql/) | MySQL |
| [Canducci.SqlKata.Dapper.SqlServer](https://www.nuget.org/packages/Canducci.SqlKata.Dapper.SqlServer/) | SQL Server |

## ASP.NET Core and web development

### Canducci.Select2

ASP.NET Core MVC model binding and conversion helpers for Select2. It binds Select2 request parameters (`term`, `q`, `_type`, and `page`) to an `ISelectTerm` contract and converts `IEnumerable<T>` or `IQueryable<T>` sources into Select2-compatible result items. Supports synchronous and asynchronous query conversion, selected/disabled states, and the `{ results: [...] }` response shape.

- NuGet: [Canducci.Select2](https://www.nuget.org/packages/Canducci.Select2/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Select2)

### Canducci.Validations

Validation components for .NET applications, designed to provide reusable validation rules for common Brazilian data formats and application forms.

- NuGet: [Canducci.Validations](https://www.nuget.org/packages/Canducci.Validations/)

### Canducci.Slug

Utilities for generating URL-friendly slugs from text.

- NuGet: [Canducci.Slug](https://www.nuget.org/packages/Canducci.Slug/)

## Security and validation

### Canducci.DataMasker

An attribute-based .NET library for masking sensitive information in objects. It supports built-in rules for personal, contact, and financial data; configurable masking strategies; nested objects and supported collections; and cloning that keeps the source object unchanged.

- NuGet: [Canducci.DataMasker](https://www.nuget.org/packages/Canducci.DataMasker/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.DataMasker)

### Canducci.GeneratePassword

A password-generation and password-hashing package for .NET applications.

- NuGet: [Canducci.GeneratePassword](https://www.nuget.org/packages/Canducci.GeneratePassword/)

### Canducci.GeneratePassword.Extensions.DependencyInjection

Dependency injection integration for the Canducci.GeneratePassword package.

- NuGet: [Canducci.GeneratePassword.Extensions.DependencyInjection](https://www.nuget.org/packages/Canducci.GeneratePassword.Extensions.DependencyInjection/)

### Canducci.GeneratePassword.Argon2id

An Argon2id password-hashing integration for applications that need this password-hashing algorithm.

- NuGet: [Canducci.GeneratePassword.Argon2id](https://www.nuget.org/packages/Canducci.GeneratePassword.Argon2id/)

### Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection

Dependency injection extensions for the Argon2id password-hashing package.

- NuGet: [Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection](https://www.nuget.org/packages/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection/)

## Data, files, and productivity

### Canducci.Excel

Extension methods for working with Excel spreadsheets and queryable or enumerable data sources, built on the ClosedXML ecosystem.

- NuGet: [Canducci.Excel](https://www.nuget.org/packages/Canducci.Excel/)

### Canducci.GraphQLQuery

A utility library for building GraphQL query representations and working with query data in .NET applications.

- NuGet: [Canducci.GraphQLQuery](https://www.nuget.org/packages/Canducci.GraphQLQuery/)

### Canducci.GraphQLQuery.CustomTypes

Additional custom type support for Canducci.GraphQLQuery, including custom scalar-type scenarios.

- NuGet: [Canducci.GraphQLQuery.CustomTypes](https://www.nuget.org/packages/Canducci.GraphQLQuery.CustomTypes/)

### Canducci.Zip

Utilities for working with Brazilian postal-code (CEP) and address-related data.

- NuGet: [Canducci.Zip](https://www.nuget.org/packages/Canducci.Zip/)

### Canducci.OpenZip

Integration with the OpenCEP service for querying Brazilian postal-code information.

- NuGet: [Canducci.OpenZip](https://www.nuget.org/packages/Canducci.OpenZip/)

### Canducci.OpenCnpj

Integration with the OpenCNPJ service for querying Brazilian company registration information.

- NuGet: [Canducci.OpenCnpj](https://www.nuget.org/packages/Canducci.OpenCnpj/)


### Canducci.FileUpload family

A set of ASP.NET Core file-upload packages for handling uploaded files through reusable abstractions, validation, and pluggable storage integrations.

| Package | Purpose |
| --- | --- |
| [Canducci.FileUpload](https://www.nuget.org/packages/Canducci.FileUpload/) | Core file-upload abstractions and upload handling for ASP.NET Core. |
| [Canducci.FileUpload.Core](https://www.nuget.org/packages/Canducci.FileUpload.Core/) | Core components for the file-upload ecosystem. |
| [Canducci.FileUpload.FluentValidation](https://www.nuget.org/packages/Canducci.FileUpload.FluentValidation/) | FluentValidation integration for file-upload validation. |
| [Canducci.FileUpload.Database](https://www.nuget.org/packages/Canducci.FileUpload.Database/) | Database storage integration for uploaded files. |
| [Canducci.FileUpload.Mongo](https://www.nuget.org/packages/Canducci.FileUpload.Mongo/) | MongoDB storage integration for uploaded files. |

## Integrations and utilities

### Canducci.HubDev

Client/helper library for the HubDev service.

- NuGet: [Canducci.HubDev](https://www.nuget.org/packages/Canducci.HubDev/)

### Canducci.HubDev.Web

Web integration package for the HubDev ecosystem.

- NuGet: [Canducci.HubDev.Web](https://www.nuget.org/packages/Canducci.HubDev.Web/)

### Canducci.Huggy

Integration/helper package for Huggy.

- NuGet: [Canducci.Huggy](https://www.nuget.org/packages/Canducci.Huggy/)

### Wrapper.VLC

A .NET wrapper package for working with VLC media playback functionality.

- NuGet: [Wrapper.VLC](https://www.nuget.org/packages/Wrapper.VLC/)


### Canducci.Forms.Mask

A form-oriented masking package for ASP.NET Core applications. See the NuGet package page for its current API and usage details.

- NuGet: [Canducci.Forms.Mask](https://www.nuget.org/packages/Canducci.Forms.Mask/)

### Canducci.SelectList

A SelectList helper package for ASP.NET Core MVC, providing conversion helpers for enumerable and queryable data sources.

- NuGet: [Canducci.SelectList](https://www.nuget.org/packages/Canducci.SelectList/)

## Legacy packages

The following packages are part of the published catalog but target older frameworks, represent earlier integrations, or are marked deprecated on NuGet. Check their NuGet pages before choosing them for a new application.

### CanducciCep

An earlier package for Brazilian postal-code (CEP) functionality.

- NuGet: [CanducciCep](https://www.nuget.org/packages/CanducciCep/)

### Canducci.Zip.Mvc

MVC integration for the Canducci.Zip package.

- NuGet: [Canducci.Zip.Mvc](https://www.nuget.org/packages/Canducci.Zip.Mvc/)

### Canducci.Zip.Mvc.Core

An earlier ASP.NET Core MVC integration for Canducci.Zip. NuGet currently marks this package as deprecated.

- NuGet: [Canducci.Zip.Mvc.Core](https://www.nuget.org/packages/Canducci.Zip.Mvc.Core/)

---

## Contributing

Issues, suggestions, and pull requests are welcome. Before opening an issue, check the relevant package documentation and include a minimal reproducible example when reporting a problem.

- GitHub profile: https://github.com/fulviocanducci/
- NuGet profile: https://www.nuget.org/profiles/canducci

## License

Each package/repository may have its own license. Check the corresponding NuGet package page or source repository for license details.
