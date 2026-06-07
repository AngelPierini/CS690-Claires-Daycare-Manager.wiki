This page explains the development setup, project structure, modules, and tests for the final version of Claire's Daycare Manager.

## Project Overview

Claire's Daycare Manager is a console-based .NET application for a small daycare center. The final version implements all functional requirements created during the requirements phase and provides a working, useful application for daycare staff.

The final version supports the following functional requirements:

* FR-1: View daily attendance list
* FR-2: Search for a child in the attendance list
* FR-3: Enter number of children and staff
* FR-4: Display ratio status
* FR-5: Store child allergy information
* FR-6: Display allergy warnings
* FR-7: Store approved pickup contacts
* FR-8: Verify pickup authorization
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

The final version is organized using separate model, service, application, and test files.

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

It stores:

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

The `DaycareDataService` stores the sample child data used by the application and supports adding new child records.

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

The `DailySummaryService` handles daily summary and warning logic.

It can:

* Count children scheduled today
* Count allergy warnings
* Generate important daily warnings

File:

```text
ClairesDaycareManager/Services/DailySummaryService.cs
```

## Tests

The final version includes automated tests using xUnit.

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

The application should display the final console menu with options 1 through 10.

## Running the Tests

From the root repository folder, run:

```bash
dotnet test ClairesDaycareManager.Tests/ClairesDaycareManager.Tests.csproj
```

Expected result:

```text
Test summary: total: 7, failed: 0, succeeded: 7, skipped: 0
```

## Final Version Notes

The final version is functional, useful, modular, and tested. It implements all functional requirements from the requirements phase and can be used by daycare staff to manage daily attendance, staff ratios, allergy information, pickup permissions, daily summaries, important warnings, and child records.

If the project stopped after this final version, Claire and her staff could still use the software in a meaningful way during daily daycare operations.
