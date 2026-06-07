This page explains how to download, run, and test Version 2 of Claire's Daycare Manager.

Claire's Daycare Manager is a console-based .NET application. Version 2 includes modular code, automated tests, and additional daycare management features.

## Requirements

Before running the application, make sure the following tools are installed:

* Git
* .NET 10 SDK
* A terminal or command prompt

## Repository URL

The project repository is available at:

```text
https://github.com/AngelPierini/CS690-Claires-Daycare-Manager
```

## Option 1: Run the Application Using Git Clone

Open a terminal and run the following command:

```bash
git clone https://github.com/AngelPierini/CS690-Claires-Daycare-Manager.git
```

Then enter the repository folder:

```bash
cd CS690-Claires-Daycare-Manager
```

Then enter the application folder:

```bash
cd ClairesDaycareManager
```

Run the application:

```bash
dotnet run
```

The application should start and display the Version 2 main menu:

```text
--------------------------------------------------
Claire's Daycare Manager
--------------------------------------------------

Please select an option:
1. View Daily Attendance List
2. Check Child Attendance
3. Verify Staff-to-Child Ratio
4. Check Allergy Information
5. Verify Pickup Permission
6. Generate Daily Summary
7. Display Important Daily Warnings
8. Add a New Child Record
9. View All Children
10. Exit

Enter your choice:
```

## Option 2: Run the Application From GitHub Codespaces

1. Open the GitHub repository.
2. Click the green **Code** button.
3. Select **Codespaces**.
4. Click **Create codespace on main**.
5. Wait for the Codespace to load.
6. Open the terminal.
7. Run the following commands:

```bash
cd ClairesDaycareManager
dotnet run
```

The application should start and display the Version 2 main menu.

## Running the Tests

Version 2 includes automated tests.

From the root repository folder, run:

```bash
dotnet test ClairesDaycareManager.Tests/ClairesDaycareManager.Tests.csproj
```

Expected result:

```text
Test summary: total: 7, failed: 0, succeeded: 7, skipped: 0
```

## Quick Application Test

After the application starts, you can quickly test Version 2 using the following menu options:

### Test Daily Summary

1. Type `6`.
2. Press Enter.
3. The system should display the total children in the system, children scheduled today, and allergy warnings found.

### Test Important Daily Warnings

1. Type `7`.
2. Press Enter.
3. The system should display allergy warnings and children who are not scheduled today.

### Test Add a New Child Record

1. Type `8`.
2. Press Enter.
3. Enter the requested child information.
4. The system should confirm that the new child was added.

Example:

```text
Enter child ID: 5
Enter child full name: Olivia Davis
Enter child age: 4
Enter classroom: Pre-K
Is the child scheduled today? (yes/no): yes
Enter allergy information or type none: none
Enter approved pickup contact name: Daniel Davis
```

### Test View All Children

1. Type `9`.
2. Press Enter.
3. The system should display all child records.

## Version 2 Release

Version 2 is released as:

```text
v2.0.0
```

The release page is available in the GitHub repository under **Releases**.

## Notes

Version 2 builds on Version 1 by adding more functionality, modular code structure, and automated tests. The project should run without problems using the steps above.
