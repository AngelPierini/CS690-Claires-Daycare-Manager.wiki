This page explains the development setup and structure for Version 1 of Claire's Daycare Manager.

## Project Overview

Claire's Daycare Manager is a console-based .NET application created for a small daycare center. The goal of Version 1 is to provide a useful working application that supports important daily daycare tasks.

Version 1 implements the following high-priority functional requirements:

* FR-1: View daily attendance list
* FR-2: Search for a child in the attendance list
* FR-3: Enter number of children and staff
* FR-4: Display ratio status
* FR-5: Store child allergy information
* FR-6: Display allergy warnings
* FR-7: Store approved pickup contacts
* FR-8: Verify pickup authorization

## Development Environment

The application was developed using:

* C#
* .NET 10
* GitHub Codespaces
* Visual Studio Code
* GitHub repository for version control

## Project Structure

The main application is located in the following folder:

```text
ClairesDaycareManager/
```

Important files:

```text
ClairesDaycareManager/
├── ClairesDaycareManager.csproj
└── Program.cs
```

## Main Code File

The main logic is currently implemented in:

```text
ClairesDaycareManager/Program.cs
```

For Version 1, the project does not require modularity or testing. The focus is to provide a working, useful, and functional console application.

## Application Data

Version 1 uses sample in-memory data for children, allergies, attendance status, and approved pickup contacts.

The sample child records include:

* Emma Johnson
* Liam Smith
* Sophia Brown
* Noah Wilson

Each child has information such as:

* ID
* Name
* Age
* Classroom
* Scheduled attendance status
* Allergy information
* Approved pickup contacts

## Implemented Features

### View Daily Attendance List

This feature displays all children scheduled to attend the daycare today.

Related requirement:

* FR-1: View daily attendance list

### Check Child Attendance

This feature allows staff to search by child name or ID and see whether the child is scheduled for today.

Related requirement:

* FR-2: Search for a child in the attendance list

### Verify Staff-to-Child Ratio

This feature allows staff to enter the number of children and staff members. The system calculates whether the ratio is acceptable using a simple rule of 1 staff member per 4 children.

Related requirements:

* FR-3: Enter number of children and staff
* FR-4: Display ratio status

### Check Allergy Information

This feature allows staff to search for a child and review allergy information before serving meals or snacks.

Related requirements:

* FR-5: Store child allergy information
* FR-6: Display allergy warnings

### Verify Pickup Permission

This feature allows staff to confirm whether a pickup person is approved to pick up a specific child.

Related requirements:

* FR-7: Store approved pickup contacts
* FR-8: Verify pickup authorization

## Running the Application During Development

From the root repository folder, run:

```bash
cd ClairesDaycareManager
dotnet run
```

The application should display the console menu.

## Version 1 Notes

Version 1 is intentionally simple. It focuses on making the application functional and useful for daycare staff. If development stopped after Version 1, Claire and her staff could still use the system to check attendance, staff ratios, allergies, and pickup permissions in a meaningful way.
