# 🚀 Canducci Projects

A collection of .NET libraries, integrations, and developer tools published under the **Canducci** name.

The projects focus on practical components for application development, including data access, ASP.NET Core, security, validation, productivity, and integrations.

- **NuGet profile:** [canducci](https://www.nuget.org/profiles/canducci)
- **GitHub:** [fulviocanducci](https://github.com/fulviocanducci)
- **Packages:** [Browse all Canducci packages on NuGet](https://www.nuget.org/profiles/canducci)

<!-- nuget-stats:start -->
📦 **Published packages:** 38 &nbsp; | &nbsp; ⬇️ **Total downloads:** 575,274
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

## 🗄️ Data access and persistence

### Canducci.MongoDB.Repository

![Version](https://img.shields.io/nuget/v/Canducci.MongoDB.Repository.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.MongoDB.Repository.svg?label=downloads)

A repository abstraction for MongoDB with dependency injection, dynamic proxy support, synchronous and asynchronous operations, and pagination. Version 4 introduces an interface-first approach: applications can declare repository interfaces based on `IRepository<TEntity>` and let the library generate implementations dynamically.

<a href="https://www.nuget.org/packages/Canducci.MongoDB.Repository/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.MongoDB.Repository"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.EntityFrameworkCore.Relationships

![Version](https://img.shields.io/nuget/v/Canducci.EntityFrameworkCore.Relationships.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.EntityFrameworkCore.Relationships.svg?label=downloads)

Entity Framework Core extensions for synchronizing navigation collections. Synchronization adds missing relationships and removes relationships that are no longer requested, using entity keys or tracked related entities. It provides synchronous and asynchronous APIs for both `DbContext` and `DbSet<TEntity>`, and leaves saving changes to the application.

<a href="https://www.nuget.org/packages/Canducci.EntityFrameworkCore.Relationships/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.EntityFrameworkCore.Relationships"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Pagination

![Version](https://img.shields.io/nuget/v/Canducci.Pagination.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Pagination.svg?label=downloads)

A pagination library for .NET applications. It provides paginated result collections that can be used to expose page information and navigate through data sets.

<a href="https://www.nuget.org/packages/Canducci.Pagination/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Paginated"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Pagination.Mvc

![Version](https://img.shields.io/nuget/v/Canducci.Pagination.Mvc.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Pagination.Mvc.svg?label=downloads)

MVC and Razor Pages integration for the Canducci pagination ecosystem. It provides helpers for rendering pagination navigation in ASP.NET Core views.

<a href="https://www.nuget.org/packages/Canducci.Pagination.Mvc/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Paginated"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.SoftDelete

![Version](https://img.shields.io/nuget/v/Canducci.SoftDelete.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SoftDelete.svg?label=downloads)

Entity Framework Core functionality for soft deletion, allowing records to be logically deleted instead of being physically removed from the database.

<a href="https://www.nuget.org/packages/Canducci.SoftDelete/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.SoftDelete"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.EntityFrameworkCore.Timestamps

![Version](https://img.shields.io/nuget/v/Canducci.EntityFrameworkCore.Timestamps.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.EntityFrameworkCore.Timestamps.svg?label=downloads)

Entity Framework Core support for timestamp properties such as creation and update dates.

<a href="https://www.nuget.org/packages/Canducci.EntityFrameworkCore.Timestamps/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.EntityFrameworkCore.Timestamps"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.SqlKata.Dapper family

A set of integrations combining [SqlKata](https://sqlkata.com/) and [Dapper](https://github.com/DapperLib/Dapper), with database-specific packages.

#### Canducci.SqlKata.Dapper

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.svg?label=downloads)


Core integration. <a href="https://www.nuget.org/packages/Canducci.SqlKata.Dapper/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.SqlKata.Dapper"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.SqlKata.Dapper.Postgres

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.Postgres.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.Postgres.svg?label=downloads)


PostgreSQL. <a href="https://www.nuget.org/packages/Canducci.SqlKata.Dapper.Postgres/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.SqlKata.Dapper"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.SqlKata.Dapper.MySql

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.MySql.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.MySql.svg?label=downloads)


MySQL. <a href="https://www.nuget.org/packages/Canducci.SqlKata.Dapper.MySql/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.SqlKata.Dapper"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.SqlKata.Dapper.SqlServer

![Version](https://img.shields.io/nuget/v/Canducci.SqlKata.Dapper.SqlServer.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SqlKata.Dapper.SqlServer.svg?label=downloads)


SQL Server. <a href="https://www.nuget.org/packages/Canducci.SqlKata.Dapper.SqlServer/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.SqlKata.Dapper"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>


## 🌐 ASP.NET Core and web development

### Canducci.Select2

![Version](https://img.shields.io/nuget/v/Canducci.Select2.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Select2.svg?label=downloads)

ASP.NET Core MVC model binding and conversion helpers for Select2. It binds Select2 request parameters (`term`, `q`, `_type`, and `page`) to an `ISelectTerm` contract and converts `IEnumerable<T>` or `IQueryable<T>` sources into Select2-compatible result items. Supports synchronous and asynchronous query conversion, selected/disabled states, and the `{ results: [...] }` response shape.

<a href="https://www.nuget.org/packages/Canducci.Select2/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Select2"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Validations

![Version](https://img.shields.io/nuget/v/Canducci.Validations.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Validations.svg?label=downloads)

Validation components for .NET applications, designed to provide reusable validation rules for common Brazilian data formats and application forms.

<a href="https://www.nuget.org/packages/Canducci.Validations/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Validations"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Slug

![Version](https://img.shields.io/nuget/v/Canducci.Slug.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Slug.svg?label=downloads)

Utilities for generating URL-friendly slugs from text.

<a href="https://www.nuget.org/packages/Canducci.Slug/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Slug"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

## 🔐 Security and validation

### Canducci.DataMasker

![Version](https://img.shields.io/nuget/v/Canducci.DataMasker.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.DataMasker.svg?label=downloads)

An attribute-based .NET library for masking sensitive information in objects. It supports built-in rules for personal, contact, and financial data; configurable masking strategies; nested objects and supported collections; and cloning that keeps the source object unchanged.

<a href="https://www.nuget.org/packages/Canducci.DataMasker/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.DataMasker"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.GeneratePassword

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.svg?label=downloads)

A password-generation and password-hashing package for .NET applications.

<a href="https://www.nuget.org/packages/Canducci.GeneratePassword/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.GeneratePassword"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.GeneratePassword.Extensions.DependencyInjection

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.Extensions.DependencyInjection.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.Extensions.DependencyInjection.svg?label=downloads)

Dependency injection integration for the Canducci.GeneratePassword package.

<a href="https://www.nuget.org/packages/Canducci.GeneratePassword.Extensions.DependencyInjection/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.GeneratePassword"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.GeneratePassword.Argon2id

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.Argon2id.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.Argon2id.svg?label=downloads)

An Argon2id password-hashing integration for applications that need this password-hashing algorithm.

<a href="https://www.nuget.org/packages/Canducci.GeneratePassword.Argon2id/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.GeneratePassword"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection

![Version](https://img.shields.io/nuget/v/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection.svg?label=downloads)

Dependency injection extensions for the Argon2id password-hashing package.

<a href="https://www.nuget.org/packages/Canducci.GeneratePassword.Argon2id.Extensions.DependencyInjection/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.GeneratePassword"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

## 📁 Data, files, and productivity

### Canducci.Excel

![Version](https://img.shields.io/nuget/v/Canducci.Excel.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Excel.svg?label=downloads)

Extension methods for working with Excel spreadsheets and queryable or enumerable data sources, built on the ClosedXML ecosystem.

<a href="https://www.nuget.org/packages/Canducci.Excel/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Excel"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.GraphQLQuery

![Version](https://img.shields.io/nuget/v/Canducci.GraphQLQuery.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GraphQLQuery.svg?label=downloads)

A utility library for building GraphQL query representations and working with query data in .NET applications.

<a href="https://www.nuget.org/packages/Canducci.GraphQLQuery/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.GraphQLQuery"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.GraphQLQuery.CustomTypes

![Version](https://img.shields.io/nuget/v/Canducci.GraphQLQuery.CustomTypes.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.GraphQLQuery.CustomTypes.svg?label=downloads)

Additional custom type support for Canducci.GraphQLQuery, including custom scalar-type scenarios.

<a href="https://www.nuget.org/packages/Canducci.GraphQLQuery.CustomTypes/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.GraphQLQuery"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Zip

![Version](https://img.shields.io/nuget/v/Canducci.Zip.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Zip.svg?label=downloads)

Utilities for working with Brazilian postal-code (CEP) and address-related data.

<a href="https://www.nuget.org/packages/Canducci.Zip/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.ZipCode"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.OpenZip

![Version](https://img.shields.io/nuget/v/Canducci.OpenZip.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.OpenZip.svg?label=downloads)

Integration with the OpenCEP service for querying Brazilian postal-code information.

<a href="https://www.nuget.org/packages/Canducci.OpenZip/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.OpenZip"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.OpenCnpj

![Version](https://img.shields.io/nuget/v/Canducci.OpenCnpj.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.OpenCnpj.svg?label=downloads)

Integration with the OpenCNPJ service for querying Brazilian company registration information.

<a href="https://www.nuget.org/packages/Canducci.OpenCnpj/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.OpenCnpj"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>


### Canducci.FileUpload family

A set of ASP.NET Core file-upload packages for handling uploaded files through reusable abstractions, validation, and pluggable storage integrations.

#### Canducci.FileUpload

![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.svg?label=downloads)


Core file-upload abstractions and upload handling for ASP.NET Core.

<a href="https://www.nuget.org/packages/Canducci.FileUpload/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.FileUpload"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.FileUpload.Core

![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.Core.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.Core.svg?label=downloads)


Core components for the file-upload ecosystem.

<a href="https://www.nuget.org/packages/Canducci.FileUpload.Core/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.FileUpload"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.FileUpload.FluentValidation

![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.FluentValidation.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.FluentValidation.svg?label=downloads)


FluentValidation integration for file-upload validation.

<a href="https://www.nuget.org/packages/Canducci.FileUpload.FluentValidation/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.FileUpload"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.FileUpload.Database

![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.Database.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.Database.svg?label=downloads)


Database storage integration for uploaded files.

<a href="https://www.nuget.org/packages/Canducci.FileUpload.Database/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.FileUpload"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

#### Canducci.FileUpload.Mongo

![Version](https://img.shields.io/nuget/v/Canducci.FileUpload.Mongo.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.FileUpload.Mongo.svg?label=downloads)


MongoDB storage integration for uploaded files.

<a href="https://www.nuget.org/packages/Canducci.FileUpload.Mongo/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.FileUpload"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>


## 🔌 Integrations and utilities

### Canducci.HubDev

![Version](https://img.shields.io/nuget/v/Canducci.HubDev.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.HubDev.svg?label=downloads)

Client/helper library for the HubDev service.

<a href="https://www.nuget.org/packages/Canducci.HubDev/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.HubDev"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.HubDev.Web

![Version](https://img.shields.io/nuget/v/Canducci.HubDev.Web.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.HubDev.Web.svg?label=downloads)

Web integration package for the HubDev ecosystem.

<a href="https://www.nuget.org/packages/Canducci.HubDev.Web/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.HubDev"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Huggy

![Version](https://img.shields.io/nuget/v/Canducci.Huggy.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Huggy.svg?label=downloads)

Integration/helper package for Huggy.

<a href="https://www.nuget.org/packages/Canducci.Huggy/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Huggy"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Wrapper.VLC

![Version](https://img.shields.io/nuget/v/Wrapper.VLC.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Wrapper.VLC.svg?label=downloads)

A .NET wrapper package for working with VLC media playback functionality.

<a href="https://www.nuget.org/packages/Wrapper.VLC/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Wrapper.VLC"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>


### Canducci.Forms.Mask

![Version](https://img.shields.io/nuget/v/Canducci.Forms.Mask.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Forms.Mask.svg?label=downloads)

A form-oriented masking package for ASP.NET Core applications. See the NuGet package page for its current API and usage details.

<a href="https://www.nuget.org/packages/Canducci.Forms.Mask/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.Forms.Mask"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.SelectList

![Version](https://img.shields.io/nuget/v/Canducci.SelectList.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.SelectList.svg?label=downloads)

A SelectList helper package for ASP.NET Core MVC, providing conversion helpers for enumerable and queryable data sources.

<a href="https://www.nuget.org/packages/Canducci.SelectList/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/Canducci.SelectList"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

## 🕰️ Legacy packages

The following packages are part of the published catalog but target older frameworks, represent earlier integrations, or are marked deprecated on NuGet. Check their NuGet pages before choosing them for a new application.

### CanducciCep

![Version](https://img.shields.io/nuget/v/CanducciCep.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/CanducciCep.svg?label=downloads)

An earlier package for Brazilian postal-code (CEP) functionality.

<a href="https://www.nuget.org/packages/CanducciCep/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/SlnCanducciZip"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Zip.Mvc

![Version](https://img.shields.io/nuget/v/Canducci.Zip.Mvc.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Zip.Mvc.svg?label=downloads)

MVC integration for the Canducci.Zip package.

<a href="https://www.nuget.org/packages/Canducci.Zip.Mvc/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/SlnCanducciZip"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

### Canducci.Zip.Mvc.Core

![Version](https://img.shields.io/nuget/v/Canducci.Zip.Mvc.Core.svg?label=version) ![Downloads](https://img.shields.io/nuget/dt/Canducci.Zip.Mvc.Core.svg?label=downloads)

An earlier ASP.NET Core MVC integration for Canducci.Zip. NuGet currently marks this package as deprecated.

<a href="https://www.nuget.org/packages/Canducci.Zip.Mvc.Core/"><img src="https://cdn.simpleicons.org/nuget/004880" alt="NuGet" height="18"></a> <a href="https://github.com/fulviocanducci/SlnCanducciZip"><img src="https://cdn.simpleicons.org/github/181717" alt="Source" height="18"></a>

---

## 🤝 Contributing

Issues, suggestions, and pull requests are welcome. Before opening an issue, check the relevant package documentation and include a minimal reproducible example when reporting a problem.

- GitHub profile: https://github.com/fulviocanducci/
- NuGet profile: https://www.nuget.org/profiles/canducci

## 📄 License

Each package/repository may have its own license. Check the corresponding NuGet package page or source repository for license details.
