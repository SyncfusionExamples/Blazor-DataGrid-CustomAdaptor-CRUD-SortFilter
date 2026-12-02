# Blazor DataGrid with CustomAdaptor

A complete example demonstrating how to build a data-driven Blazor application using Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) with a custom data adaptor for CRUD operations and advanced data operations like sorting, filtering, and paging.

## Overview

This sample project showcases best practices for building scalable data management solutions in Blazor. It demonstrates:

- **Server-side Data Binding** - Efficiently load and manage data on the server
- **CRUD Operations** - Seamlessly perform Create, Read, Update, and Delete operations
- **Advanced Filtering** - Filter data with multiple conditions
- **Sorting** - Sort data by multiple columns in ascending or descending order
- **Paging** - Handle large datasets with efficient pagination

The application uses Syncfusion's `CustomAdaptor` pattern, which extends the `DataAdaptor` class to implement custom Read, Insert, Update, and Remove methods, giving you full control over how data is fetched and manipulated.

## Features

- **Sorting and Filtering**:  Define custom logic for fetching data with sorting and filtering
- **Insert Operation**: Handle INSERT operations when users add new records
- **Update Operation**: Handle UPDATE operations when users modify existing records
- **Delete Operation**: Handle DELETE operations when users remove records

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomAdaptorSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomAdaptorSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

## References

**Documentation**: https://help.syncfusion.com/grid-sdk/blazor/data-grid/connecting-to-adaptors/custom-adaptor

**Online example**: https://blazor.syncfusion.com/demos/datagrid/custom-binding?theme=fluent2
