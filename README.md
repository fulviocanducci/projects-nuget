# Canducci Projects

A collection of .NET libraries, integrations, and developer tools published under the **Canducci** name.

The projects focus on practical components for application development, including data access, ASP.NET Core, security, validation, productivity, and integrations.

- **NuGet profile:** [canducci](https://www.nuget.org/profiles/canducci)
- **GitHub:** [fulviocanducci](https://github.com/fulviocanducci)
- **Packages:** [Browse all Canducci packages on NuGet](https://www.nuget.org/profiles/canducci)

<!-- nuget-stats:start -->
**Published packages:** 38 &nbsp; | &nbsp; **Total downloads:** 575,274
<!-- nuget-stats:end -->

> This catalog groups related packages together where that makes the ecosystem easier to understand. The package count and combined download total above are refreshed automatically from NuGet. Version and per-package download badges are also loaded dynamically through Shields.io. Use each NuGet page for full release history and package details.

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

![Version](https://img.shields.io/nuget/v/Canducci.MongoDB.Repository.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.MongoDB.Repository.svg?label=downloads)

A repository abstraction for MongoDB with dependency injection, dynamic proxy support, synchronous and asynchronous operations, and pagination. Version 4 introduces an interface-first approach: applications can declare repository interfaces based on `IRepository<TEntity>` and let the library generate implementations dynamically.

- NuGet: [Canducci.MongoDB.Repository](https://www.nuget.org/packages/Canducci.MongoDB.Repository/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.MongoDB.Repository)

### Canducci.EntityFrameworkCore.Relationships

![Version](https://img.shields.io/nuget/v/Canducci.EntityFrameworkCore.Relationships.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.EntityFrameworkCore.Relationships.svg?label=downloads)

Entity Framework Core extensions for synchronizing navigation collections. Synchronization adds missing relationships and removes relationships that are no longer requested, using entity keys or tracked related entities. It provides synchronous and asynchronous APIs for both `DbContext` and `DbSet<TEntity>`, and leaves saving changes to the application.

- NuGet: [Canducci.EntityFrameworkCore.Relationships](https://www.nuget.org/packages/Canducci.EntityFrameworkCore.Relationships/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.EntityFrameworkCore.Relationships)

### Canducci.Pagination

![Version](https://img.shields.io/nuget/v/Canducci.Pagination.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Pagination.svg?label=downloads)

A pagination library for .NET applications. It provides paginated result collections that can be used to expose page information and navigate through data sets.

- NuGet: [Canducci.Pagination](https://www.nuget.org/packages/Canducci.Pagination/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Paginated)

### Canducci.Pagination.Mvc

![Version](https://img.shields.io/nuget/v/Canducci.Pagination.Mvc.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Pagination.Mvc.svg?label=downloads)

MVC and Razor Pages integration for the Canducci pagination ecosystem. It provides helpers for rendering pagination navigation in ASP.NET Core views.

- NuGet: [Canducci.Pagination.Mvc](https://www.nuget.org/packages/Canducci.Pagination.Mvc/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Paginated)

### Canducci.SoftDelete

![Version](https://img.shields.io/nuget/v/Canducci.SoftDelete.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SoftDelete.svg?label=downloads)

Entity Framework Core functionality for soft deletion, allowing records to be logically deleted instead of being physically removed from the database.

- NuGet: [Canducci.SoftDelete](https://www.nuget.org/packages/Canducci.SoftDelete/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.SoftDelete)

### Canducci.EntityFrameworkCore.Timestamps

![Version](https://img.shields.io/nuget/v/Canducci.EntityFrameworkCore.Timestamps.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.EntityFrameworkCore.Timestamps.svg?label=downloads)

Entity Framework Core support for timestamp properties such as creation and update dates.

- NuGet: [Canducci.EntityFrameworkCore.Timestamps](https://www.nuget.org/packages/Canducci.EntityFrameworkCore.Timestamps/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.EntityFrameworkCore.Timestamps)

### Canducci.SqlKata.Dapper family

A set of integrations combining [SqlKata](https://sqlkata.com/) and [Dapper](https://github.com/DapperLib/Dapper), with database-specific packages.

#### Canducci.SqlKata.Dapper

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.svg?label=downloads)


Core integration. [NuGet package](https://www.nuget.org/packages/Canducci.SqlKata.Dapper/) · [Source](https://github.com/fulviocanducci/Canducci.SqlKata.Dapper)

#### Canducci.SqlKata.Dapper.Postgres

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.Postgres.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.Postgres.svg?label=downloads)


PostgreSQL. [NuGet package](https://www.nuget.org/packages/Canducci.SqlKata.Dapper.Postgres/) · [Source](https://github.com/fulviocanducci/Canducci.SqlKata.Dapper)

#### Canducci.SqlKata.Dapper.MySql

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.MySql.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.MySql.svg?label=downloads)


MySQL. [NuGet package](https://www.nuget.org/packages/Canducci.SqlKata.Dapper.MySql/) · [Source](https://github.com/fulviocanducci/Canducci.SqlKata.Dapper)

#### Canducci.SqlKata.Dapper.SqlServer

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.SqlServer.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.SqlServer.svg?label=downloads)


SQL Server. [NuGet package](https://www.nuget.org/packages/Canducci.SqlKata.Dapper.SqlServer/) · [Source](https://github.com/fulviocanducci/Canducci.SqlKata.Dapper)


## ASP.NET Core and web development

### Canducci.Select2

![Version](https://img.shields.io/nuget/v/Canducci.Select2.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Select2.svg?label=downloads)

ASP.NET Core MVC model binding and conversion helpers for Select2. It binds Select2 request parameters (`term`, `q`, `_type`, and `page`) to an `ISelectTerm` contract and converts `IEnumerable<T>` or `IQueryable<T>` sources into Select2-compatible result items. Supports synchronous and asynchronous query conversion, selected/disabled states, and the `{ results: [...] }` response shape.

- NuGet: [Canducci.Select2](https://www.nuget.org/packages/Canducci.Select2/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Select2)

### Canducci.Validations

![Version](https://img.shields.io/nuget/v/Canducci.Validations.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Validations.svg?label=downloads)

Validation components for .NET applications, designed to provide reusable validation rules for common Brazilian data formats and application forms.

- NuGet: [Canducci.Validations](https://www.nuget.org/packages/Canducci.Validations/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Validations)

### Canducci.Slug

![Version](https://img.shields.io/nuget/v/Canducci.Slug.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Slug.svg?label=downloads)

Utilities for generating URL-friendly slugs from text.

- NuGet: [Canducci.Slug](https://www.nuget.org/packages/Canducci.Slug/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Slug)

## Security and validation

### Canducci.DataMasker

![Version](https://img.shields.io/nuget/v/Canducci.DataMasker.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.DataMasker.svg?label=downloads)

An attribute-based .NET library for masking sensitive information in objects. It supports built-in rules for personal, contact, and financial data; configurable masking strategies; nested objects and supported collections; and cloning that keeps the source object unchanged.

- NuGet: [Canducci.DataMasker](https://www.nuget.org/packages/Canducci.DataMasker/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.DataMasker)

### Canducci.GeneratePassword

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.svg?label=downloads)

A password-generation and password-hashing package for .NET applications.

- NuGet: [Canducci.GeneratePassword](https://www.nuget.org/packages/Canducci.GeneratePassword/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.GeneratePassword)

### Canducci.GeneratePassword.Extensions.DependencyInjection

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.Extensions.DependencyInjection.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.Extensions.DependencyInjection.svg?label=downloads)

Dependency injection integration for the Canducci.GeneratePassword package.

- NuGet: [Canducci.GeneratePassword.Extensions.DependencyInjection](https://www.nuget.org/packages/Canducci.GeneratePassword.Extensions.DependencyInjection/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.GeneratePassword)

### Canducci.GeneratePassword.Argon2id

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.Argon2id.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.Argon2id.svg?label=downloads)

An Argon2id password-hashing integration for applications that need this password-hashing algorithm.

- NuGet: [Canducci.GeneratePassword.Argon2id](https://www.nuget.org/packages/Canducci.GeneratePassword.Argon2id/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.GeneratePassword)

### Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection.svg?label=downloads)

Dependency injection extensions for the Argon2id password-hashing package.

- NuGet: [Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection](https://www.nuget.org/packages/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.GeneratePassword)

## Data, files, and productivity

### Canducci.Excel

![Version](https://img.shields.io/nuget/v/Canducci.Excel.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Excel.svg?label=downloads)

Extension methods for working with Excel spreadsheets and queryable or enumerable data sources, built on the ClosedXML ecosystem.

- NuGet: [Canducci.Excel](https://www.nuget.org/packages/Canducci.Excel/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Excel)

### Canducci.GraphQLQuery

![Version](https://img.shields.io/nuget/v/Canducci.GraphQLQuery.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GraphQLQuery.svg?label=downloads)

A utility library for building GraphQL query representations and working with query data in .NET applications.

- NuGet: [Canducci.GraphQLQuery](https://www.nuget.org/packages/Canducci.GraphQLQuery/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.GraphQLQuery)

### Canducci.GraphQLQuery.CustomTypes

![Version](https://img.shields.io/nuget/v/Canducci.GraphQLQuery.CustomTypes.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GraphQLQuery.CustomTypes.svg?label=downloads)

Additional custom type support for Canducci.GraphQLQuery, including custom scalar-type scenarios.

- NuGet: [Canducci.GraphQLQuery.CustomTypes](https://www.nuget.org/packages/Canducci.GraphQLQuery.CustomTypes/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.GraphQLQuery)

### Canducci.Zip

![Version](https://img.shields.io/nuget/v/Canducci.Zip.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Zip.svg?label=downloads)

Utilities for working with Brazilian postal-code (CEP) and address-related data.

- NuGet: [Canducci.Zip](https://www.nuget.org/packages/Canducci.Zip/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.ZipCode)

### Canducci.OpenZip

![Version](https://img.shields.io/nuget/v/Canducci.OpenZip.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.OpenZip.svg?label=downloads)

Integration with the OpenCEP service for querying Brazilian postal-code information.

- NuGet: [Canducci.OpenZip](https://www.nuget.org/packages/Canducci.OpenZip/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.OpenZip)

### Canducci.OpenCnpj

![Version](https://img.shields.io/nuget/v/Canducci.OpenCnpj.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.OpenCnpj.svg?label=downloads)

Integration with the OpenCNPJ service for querying Brazilian company registration information.

- NuGet: [Canducci.OpenCnpj](https://www.nuget.org/packages/Canducci.OpenCnpj/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.OpenCnpj)


### Canducci.FileUpload family

A set of ASP.NET Core file-upload packages for handling uploaded files through reusable abstractions, validation, and pluggable storage integrations.

#### Canducci.FileUpload

- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.FileUpload)
![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.svg?label=downloads)


Core file-upload abstractions and upload handling for ASP.NET Core. [NuGet package](https://www.nuget.org/packages/Canducci.FileUpload/)

#### Canducci.FileUpload.Core

- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.FileUpload)
![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.Core.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.Core.svg?label=downloads)


Core components for the file-upload ecosystem. [NuGet package](https://www.nuget.org/packages/Canducci.FileUpload.Core/)

#### Canducci.FileUpload.FluentValidation

- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.FileUpload)
![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.FluentValidation.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.FluentValidation.svg?label=downloads)


FluentValidation integration for file-upload validation. [NuGet package](https://www.nuget.org/packages/Canducci.FileUpload.FluentValidation/)

#### Canducci.FileUpload.Database

- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.FileUpload)
![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.Database.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.Database.svg?label=downloads)


Database storage integration for uploaded files. [NuGet package](https://www.nuget.org/packages/Canducci.FileUpload.Database/)

#### Canducci.FileUpload.Mongo

- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.FileUpload)
![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.Mongo.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.Mongo.svg?label=downloads)


MongoDB storage integration for uploaded files. [NuGet package](https://www.nuget.org/packages/Canducci.FileUpload.Mongo/)


## Integrations and utilities

### Canducci.HubDev

![Version](https://img.shields.io/nuget/v/Canducci.HubDev.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.HubDev.svg?label=downloads)

Client/helper library for the HubDev service.

- NuGet: [Canducci.HubDev](https://www.nuget.org/packages/Canducci.HubDev/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.HubDev)

### Canducci.HubDev.Web

![Version](https://img.shields.io/nuget/v/Canducci.HubDev.Web.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.HubDev.Web.svg?label=downloads)

Web integration package for the HubDev ecosystem.

- NuGet: [Canducci.HubDev.Web](https://www.nuget.org/packages/Canducci.HubDev.Web/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.HubDev)

### Canducci.Huggy

![Version](https://img.shields.io/nuget/v/Canducci.Huggy.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Huggy.svg?label=downloads)

Integration/helper package for Huggy.

- NuGet: [Canducci.Huggy](https://www.nuget.org/packages/Canducci.Huggy/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Huggy)

### Wrapper.VLC

- Source: [GitHub repository](https://github.com/fulviocanducci/Wrapper.VLC)
![Version](https://img.shields.io/nuget/v/Wrapper.VLC.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Wrapper.VLC.svg?label=downloads)

A .NET wrapper package for working with VLC media playback functionality.

- NuGet: [Wrapper.VLC](https://www.nuget.org/packages/Wrapper.VLC/)


### Canducci.Forms.Mask

![Version](https://img.shields.io/nuget/v/Canducci.Forms.Mask.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Forms.Mask.svg?label=downloads)

A form-oriented masking package for ASP.NET Core applications. See the NuGet package page for its current API and usage details.

- NuGet: [Canducci.Forms.Mask](https://www.nuget.org/packages/Canducci.Forms.Mask/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.Forms.Mask)

### Canducci.SelectList

![Version](https://img.shields.io/nuget/v/Canducci.SelectList.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SelectList.svg?label=downloads)

A SelectList helper package for ASP.NET Core MVC, providing conversion helpers for enumerable and queryable data sources.

- NuGet: [Canducci.SelectList](https://www.nuget.org/packages/Canducci.SelectList/)
- Source: [GitHub repository](https://github.com/fulviocanducci/Canducci.SelectList)

## Legacy packages

The following packages are part of the published catalog but target older frameworks, represent earlier integrations, or are marked deprecated on NuGet. Check their NuGet pages before choosing them for a new application.

### CanducciCep

![Version](https://img.shields.io/nuget/v/CanducciCep.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/CanducciCep.svg?label=downloads)

An earlier package for Brazilian postal-code (CEP) functionality.

- NuGet: [CanducciCep](https://www.nuget.org/packages/CanducciCep/)
- Source: [GitHub repository](https://github.com/fulviocanducci/SlnCanducciZip)

### Canducci.Zip.Mvc

![Version](https://img.shields.io/nuget/v/Canducci.Zip.Mvc.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Zip.Mvc.svg?label=downloads)

MVC integration for the Canducci.Zip package.

- NuGet: [Canducci.Zip.Mvc](https://www.nuget.org/packages/Canducci.Zip.Mvc/)
- Source: [GitHub repository](https://github.com/fulviocanducci/SlnCanducciZip)

### Canducci.Zip.Mvc.Core

![Version](https://img.shields.io/nuget/v/Canducci.Zip.Mvc.Core.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Zip.Mvc.Core.svg?label=downloads)

An earlier ASP.NET Core MVC integration for Canducci.Zip. NuGet currently marks this package as deprecated.

- NuGet: [Canducci.Zip.Mvc.Core](https://www.nuget.org/packages/Canducci.Zip.Mvc.Core/)
- Source: [GitHub repository](https://github.com/fulviocanducci/SlnCanducciZip)

---

## Contributing

Issues, suggestions, and pull requests are welcome. Before opening an issue, check the relevant package documentation and include a minimal reproducible example when reporting a problem.

- GitHub profile: https://github.com/fulviocanducci/
- NuGet profile: https://www.nuget.org/profiles/canducci

## License

Each package/repository may have its own license. Check the corresponding NuGet package page or source repository for license details.
