This page explains how to use Version 1 of Claire's Daycare Manager.

Claire's Daycare Manager is a console-based application for a small daycare center. Version 1 allows daycare staff to view the daily attendance list, check whether a child is scheduled for the day, verify staff-to-child ratios, check allergy information, and verify pickup permissions.

## Starting the Application

When the application starts, the user will see the main menu:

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
6. Exit

Enter your choice:
```

The user should type the number of the option they want to use and press Enter.

## Feature 1: View Daily Attendance List

This feature supports **FR-1: View daily attendance list**.

To use this feature:

1. From the main menu, type `1`.
2. Press Enter.
3. The system displays the children scheduled to attend today.

Example result:

```text
Children scheduled to attend today:

ID: 1 | Name: Emma Johnson | Age: 4 | Classroom: Pre-K
ID: 2 | Name: Liam Smith | Age: 3 | Classroom: Toddler
ID: 3 | Name: Sophia Brown | Age: 5 | Classroom: Pre-K
```

## Feature 2: Check Child Attendance

This feature supports **FR-2: Search for a child in the attendance list**.

To use this feature:

1. From the main menu, type `2`.
2. Press Enter.
3. Enter a child name or ID.
4. The system displays whether the child is scheduled for today.

Example input:

```text
Enter child name or ID: Liam Smith
```

Example result:

```text
Liam Smith is scheduled to attend today.
```

## Feature 3: Verify Staff-to-Child Ratio

This feature supports **FR-3: Enter number of children and staff** and **FR-4: Display ratio status**.

To use this feature:

1. From the main menu, type `3`.
2. Press Enter.
3. Enter the number of children.
4. Enter the number of staff members.
5. The system displays whether the staff-to-child ratio is acceptable.

Example input:

```text
Enter number of children: 8
Enter number of staff members: 1
```

Example result:

```text
Warning: The staff-to-child ratio is not met. Please add more staff before starting the activity.
```

## Feature 4: Check Allergy Information

This feature supports **FR-5: Store child allergy information** and **FR-6: Display allergy warnings**.

To use this feature:

1. From the main menu, type `4`.
2. Press Enter.
3. Enter a child name or ID.
4. The system displays allergy information for that child.

Example input:

```text
Enter child name or ID: Liam Smith
```

Example result:

```text
Child: Liam Smith
Allergy Information:
- WARNING: Peanut allergy
```

## Feature 5: Verify Pickup Permission

This feature supports **FR-7: Store approved pickup contacts** and **FR-8: Verify pickup authorization**.

To use this feature:

1. From the main menu, type `5`.
2. Press Enter.
3. Enter a child name or ID.
4. Enter the pickup person's name.
5. The system displays whether the person is approved to pick up the child.

Example input:

```text
Enter child name or ID: Sophia Brown
Enter pickup person's name: Mark Brown
```

Example result:

```text
Result: Mark Brown is approved to pick up Sophia Brown.
```

## Exiting the Application

To exit the application:

1. From the main menu, type `6`.
2. Press Enter.

The system will display:

```text
Thank you for using Claire's Daycare Manager.
```
