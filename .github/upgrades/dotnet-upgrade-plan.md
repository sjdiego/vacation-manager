# .NET 10.0 Upgrade Plan

## Execution Steps

Execute steps below sequentially one by one in the order they are listed.

1. Validate that an .NET 10.0 SDK required for this upgrade is installed on the machine and if not, help to get it installed.
2. Ensure that the SDK version specified in global.json files is compatible with the .NET 10.0 upgrade.
3. Upgrade VacationManager.Core/VacationManager.Core.csproj
4. Upgrade VacationManager.Data/VacationManager.Data.csproj
5. Upgrade VacationManager.Api/VacationManager.Api.csproj
6. Upgrade VacationManager.Tests/VacationManager.Tests.csproj

## Settings

This section contains settings and data used by execution steps.

### Excluded projects

Table below contains projects that do belong to the dependency graph for selected projects and should not be included in the upgrade.

| Project name | Description |
|:-------------|:-----------:|
| None         | N/A         |

### Aggregate NuGet packages modifications across all projects

NuGet packages used across all selected projects or their dependencies that need version update in projects that reference them.

| Package Name                                         | Current Version | New Version | Description                                                                 |
|:-----------------------------------------------------|:---------------:|:-----------:|:----------------------------------------------------------------------------|
| AutoMapper                                           | 12.0.1          | 16.1.1      | Security vulnerability                                                      |
| AutoMapper.Extensions.Microsoft.DependencyInjection  | 12.0.1          | 12.0.1      | Deprecated package; functionality is included directly in AutoMapper        |
| Microsoft.AspNetCore.Authentication.JwtBearer        | 8.0.0           | 10.0.9      | Recommended for .NET 10.0                                                   |
| Microsoft.AspNetCore.TestHost                        | 8.0.0           | 10.0.9      | Recommended for .NET 10.0                                                   |
| Microsoft.EntityFrameworkCore                        | 8.0.0           | 10.0.9      | Recommended for .NET 10.0                                                   |
| Microsoft.EntityFrameworkCore.InMemory               | 8.0.0           | 10.0.9      | Recommended for .NET 10.0                                                   |
| Microsoft.EntityFrameworkCore.Sqlite                 | 8.0.0           | 10.0.9      | Recommended for .NET 10.0                                                   |
| Microsoft.EntityFrameworkCore.Tools                  | 8.0.0           | 10.0.9      | Recommended for .NET 10.0                                                   |
| Microsoft.Identity.Web                               | 2.16.0          | 4.10.0      | Deprecated package line; move to latest Microsoft.Identity.Web.* LTS line   |
| Microsoft.Identity.Web.DownstreamApi                 | 2.16.0          | 4.10.0      | Deprecated package line; move to latest Microsoft.Identity.Web.* LTS line   |
| xunit                                                | 2.6.6           | 2.9.3       | Deprecated major line; v2 receives security fixes only                      |

### Project upgrade details

This section contains details about each project upgrade and modifications that need to be done in the project.

#### VacationManager.Core/VacationManager.Core.csproj modifications

Project properties changes:
- Target framework should be changed from `net8.0` to `net10.0`

NuGet packages changes:
- AutoMapper should be updated from `12.0.1` to `16.1.1` (*security vulnerability*)

Other changes:
- Verify AutoMapper mapping configuration compatibility with newer major version.

#### VacationManager.Data/VacationManager.Data.csproj modifications

Project properties changes:
- Target framework should be changed from `net8.0` to `net10.0`

NuGet packages changes:
- Microsoft.EntityFrameworkCore should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- Microsoft.EntityFrameworkCore.Sqlite should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)

Other changes:
- Validate Entity Framework Core runtime and migration tooling compatibility after package updates.

#### VacationManager.Api/VacationManager.Api.csproj modifications

Project properties changes:
- Target framework should be changed from `net8.0` to `net10.0`

NuGet packages changes:
- AutoMapper should be updated from `12.0.1` to `16.1.1` (*security vulnerability*)
- Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- Microsoft.EntityFrameworkCore should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- Microsoft.EntityFrameworkCore.Sqlite should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- Microsoft.EntityFrameworkCore.Tools should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- Microsoft.Identity.Web should be updated from `2.16.0` to `4.10.0` (*deprecated package line*)
- Microsoft.Identity.Web.DownstreamApi should be updated from `2.16.0` to `4.10.0` (*deprecated package line*)
- AutoMapper.Extensions.Microsoft.DependencyInjection should be reviewed per deprecation guidance (*functionality included in AutoMapper*)

Other changes:
- Validate authentication, token validation, and downstream API integration behavior after Identity package updates.

#### VacationManager.Tests/VacationManager.Tests.csproj modifications

Project properties changes:
- Target framework should be changed from `net8.0` to `net10.0`

NuGet packages changes:
- Microsoft.AspNetCore.TestHost should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- Microsoft.EntityFrameworkCore.InMemory should be updated from `8.0.0` to `10.0.9` (*recommended for .NET 10.0*)
- xunit should be updated from `2.6.6` to `2.9.3` (*deprecated major line*)

Other changes:
- Validate test host bootstrapping and in-memory database behavior after package updates.