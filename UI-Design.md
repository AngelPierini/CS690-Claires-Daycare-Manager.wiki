This page shows the user interface design for Claire's Daycare Manager. Since the project is required to be console-based, the UI is designed as a simple terminal menu with clear options, prompts, results, and warning messages.

## Main Menu

```text
--------------------------------------------------
        Claire's Daycare Manager
--------------------------------------------------

Please select an option:

1. Check Daily Attendance
2. Verify Staff-to-Child Ratio
3. Check Allergy Information Before Meals
4. Verify Pickup Permission
5. Review Daily Summary
6. Exit

Enter your choice:
```

## UI Screen 1: Check Daily Attendance

```text
--------------------------------------------------
Check Daily Attendance
--------------------------------------------------

Enter child name or ID: Emma Johnson

Result:
Emma Johnson is scheduled to attend today.

Press Enter to return to the main menu.
```

## UI Screen 2: Verify Staff-to-Child Ratio

```text
--------------------------------------------------
Verify Staff-to-Child Ratio
--------------------------------------------------

Enter number of children: 8
Enter number of staff members: 1

Warning:
The staff-to-child ratio may not be met.
Please add more staff before starting the activity.

Press Enter to return to the main menu.
```

## UI Screen 3: Check Allergy Information Before Meals

```text
--------------------------------------------------
Check Allergy Information Before Meals
--------------------------------------------------

Enter child name or ID: Liam Smith

Allergy Warning:
Liam Smith has a peanut allergy.
Do not serve food that may contain peanuts.

Press Enter to return to the main menu.
```

## UI Screen 4: Verify Pickup Permission

```text
--------------------------------------------------
Verify Pickup Permission
--------------------------------------------------

Enter child name or ID: Sophia Brown
Enter pickup person's name: Mark Brown

Result:
Mark Brown is approved to pick up Sophia Brown.

Press Enter to return to the main menu.
```

## UI Screen 5: Review Daily Summary

```text
--------------------------------------------------
Daily Summary
--------------------------------------------------

Attendance checks completed: 4
Ratio warnings: 1
Allergy warnings reviewed: 2
Pickup authorizations checked: 3

Important warnings:
- Playground activity required a ratio warning.
- Peanut allergy warning was displayed before lunch.

Press Enter to return to the main menu.
```

## UI Design Explanation

The UI is intentionally simple because daycare staff need to use the system quickly during a busy workday. The main menu gives users direct access to the five main use cases. Each screen follows the same structure: a title, user input, system result, and an option to return to the main menu. Warning messages are written clearly so staff can quickly understand safety-related issues.
