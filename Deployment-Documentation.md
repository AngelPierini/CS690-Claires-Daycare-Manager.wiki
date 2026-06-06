This page explains how to download and run Version 1 of Claire's Daycare Manager.

Claire's Daycare Manager is a console-based .NET application. To run the application, the user needs Git and .NET 10 installed.

## Requirements

Before running the application, make sure the following tools are installed:

* Git
* .NET 10 SDK
* A terminal or command prompt

## Repository URL

The project repository is available at:

```text id="0j9ods"
https://github.com/AngelPierini/CS690-Claires-Daycare-Manager
```

## Option 1: Run the Application Using Git Clone

Open a terminal and run the following commands:

```bash id="hxplqb"
git clone https://github.com/AngelPierini/CS690-Claires-Daycare-Manager.git
```

Then enter the project folder:

```bash id="x0zfg6"
cd CS690-Claires-Daycare-Manager
```

Then enter the application folder:

```bash id="6jnz6w"
cd ClairesDaycareManager
```

Run the application:

```bash id="pbfwt9"
dotnet run
```

The application should start and display the main menu:

```text id="ecjckx"
--------------------------------------------------
Claire's Daycare Manager
--------------------------------------------------

Please select an option:
1. View Daily Attendance List
2. Check Child Attendance
3. Verify Staff-to-Child Ratio
4. Check Allergy Information
5. Verify Pickup Permission
6. Exit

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

```bash id="dtojf4"
cd ClairesDaycareManager
dotnet run
```

The application should start and display the main menu.

## Using the Application

After the application starts, select an option from the menu by typing a number from `1` to `6` and pressing Enter.

Recommended quick test:

1. Type `1` to view the daily attendance list.
2. Press Enter to return to the main menu.
3. Type `3` to verify staff-to-child ratio.
4. Enter `8` for number of children.
5. Enter `1` for number of staff members.
6. The system should display a ratio warning.
7. Press Enter to return to the main menu.
8. Type `6` to exit.

## Version 1 Release

Version 1 is released as:

```text id="yc47v9"
v1.0.0
```

The release page is available in the GitHub repository under **Releases**.
