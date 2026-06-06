This prototype shows the overall console-based flow of the Claire's Daycare Manager application. The system is designed as a simple .NET terminal application with a main menu and separate options for attendance, staff ratios, allergies, pickup permissions, and daily summary review.

## Console Menu Sketch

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

## Application Flow Prototype

```mermaid
flowchart TD
    A[Start Application] --> B[Display Main Menu]

    B --> C[1. Check Daily Attendance]
    B --> D[2. Verify Staff-to-Child Ratio]
    B --> E[3. Check Allergy Information]
    B --> F[4. Verify Pickup Permission]
    B --> G[5. Review Daily Summary]
    B --> H[6. Exit]

    C --> C1[Enter child name or ID]
    C1 --> C2[Display attendance status]
    C2 --> B

    D --> D1[Enter number of children]
    D1 --> D2[Enter number of staff]
    D2 --> D3[Display ratio result or warning]
    D3 --> B

    E --> E1[Enter child name or ID]
    E1 --> E2[Display allergy information or warning]
    E2 --> B

    F --> F1[Enter child name or ID]
    F1 --> F2[Enter pickup person's name]
    F2 --> F3[Display approved or not approved]
    F3 --> B

    G --> G1[Display attendance, ratio, allergy, and pickup checks]
    G1 --> B

    H --> I[End Application]
```

## Screen Sketches

### Attendance Check

```text
--------------------------------------------------
Check Daily Attendance
--------------------------------------------------

Enter child name or ID: Emma Johnson

Result:
Emma Johnson is scheduled to attend today.

Press Enter to return to the main menu.
```

### Staff-to-Child Ratio Check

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

### Allergy Check

```text
--------------------------------------------------
Check Allergy Information
--------------------------------------------------

Enter child name or ID: Liam Smith

Allergy Warning:
Liam Smith has a peanut allergy.
Do not serve food that may contain peanuts.

Press Enter to return to the main menu.
```

### Pickup Permission Check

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

### Daily Summary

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
