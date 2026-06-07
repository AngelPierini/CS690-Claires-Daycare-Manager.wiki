This page explains the development setup, modular structure, and tests for Version 2 of Claire's Daycare Manager.

## Project Overview

Claire's Daycare Manager is a console-based .NET application for a small daycare center. Version 2 continues the project by adding more functional requirements, improving the code structure, and adding automated tests.

Version 2 includes all Version 1 features and adds the following functional requirements:

* FR-9: Generate daily summary
* FR-10: Display important daily warnings
* FR-11: Add a new child record
* FR-12: View all children

## Development Environment

The application was developed using:

* C#
* .NET 10
* GitHub Codespaces
* Visual Studio Code
* GitHub for version control
* xUnit for automated tests

## Project Structure

The project is now organized into modules using separate folders and classes.

```text
CS690-Claires-Daycare-Manager/
├── ClairesDaycareManager/
│   ├── Models/
│   │   └── Child.cs
│   ├── Services/
│   │   ├── AllergyService.cs
│   │   ├── AttendanceService.cs
│   │   ├── DailySummaryService.cs
│   │   ├── DaycareDataService.cs
│   │   ├── PickupService.cs
│   │   └── RatioService.cs
│   ├── ClairesDaycareManager.csproj
│   └── Program.cs
├── ClairesDaycareManager.Tests/
│   ├── ClairesDaycareManager.Tests.csproj
│   └── ServiceTests.cs
├── ClairesDaycareManagerSolution.slnx
├── .gitignore
└── README.md
```

## Main Modules

### Child Model

The `Child` model represents a child in the daycare system.

It stores information such as:

* Child ID
* Name
* Age
* Classroom
* Scheduled attendance status
* Allergy information
* Approved pickup contacts

File:

```text
ClairesDaycareManager/Models/Child.cs
```

### DaycareDataService

The `DaycareDataService` stores the sample child data used by the application.

It also supports adding a new child record in Version 2.

File:

```text
ClairesDaycareManager/Services/DaycareDataService.cs
```

### AttendanceService

The `AttendanceService` handles attendance-related logic.

It can:

* Return children scheduled for today
* Find a child by name or ID
* Return a child's attendance status

File:

```text
ClairesDaycareManager/Services/AttendanceService.cs
```

### RatioService

The `RatioService` handles staff-to-child ratio calculations.

It can:

* Calculate required staff
* Check whether the ratio is met
* Return a ratio status message

File:

```text
ClairesDaycareManager/Services/RatioService.cs
```

### AllergyService

The `AllergyService` handles allergy-related checks.

It can:

* Find a child for allergy lookup
* Check whether a child has an allergy warning

File:

```text
ClairesDaycareManager/Services/AllergyService.cs
```

### PickupService

The `PickupService` handles pickup permission logic.

It can:

* Find a child for pickup verification
* Check whether a pickup person is approved

File:

```text
ClairesDaycareManager/Services/PickupService.cs
```

### DailySummaryService

The `DailySummaryService` supports Version 2 summary features.

It can:

* Count children scheduled today
* Count allergy warnings
* Generate important daily warnings

File:

```text
ClairesDaycareManager/Services/DailySummaryService.cs
```

## Tests

Version 2 includes automated tests using xUnit.

The tests are located in:

```text
ClairesDaycareManager.Tests/ServiceTests.cs
```

The tests cover important service modules, including:

* AttendanceService
* RatioService
* PickupService
* DailySummaryService

The tests verify that:

* Scheduled children are returned correctly.
* Children can be found by name.
* Required staff is calculated correctly.
* Ratio checks return the correct result.
* Approved pickup contacts are recognized.
* Important daily warnings are generated.

## Running the Application

From the root repository folder, run:

```bash
cd ClairesDaycareManager
dotnet run
```

The application should display the Version 2 console menu with options 1 through 10.

## Running the Tests

From the root repository folder, run:

```bash
dotnet test ClairesDaycareManager.Tests/ClairesDaycareManager.Tests.csproj
```

Expected result:

```text
Test summary: total: 7, failed: 0, succeeded: 7, skipped: 0
```

## Version 2 Notes

Version 2 makes the application more useful and easier to maintain. The code is now divided into separate modules instead of keeping everything in `Program.cs`. This makes the project easier to understand, update, and test.

If development stopped after Version 2, daycare staff could still use the application in a meaningful way because it supports attendance checks, ratio checks, allergy checks, pickup authorization, daily summaries, important warnings, adding new child records, and viewing all children.
