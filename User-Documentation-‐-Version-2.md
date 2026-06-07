# User Documentation

This page explains how to use Version 2 of Claire's Daycare Manager.

Claire's Daycare Manager is a console-based application for a small daycare center. Version 2 allows daycare staff to view the daily attendance list, check whether a child is scheduled for the day, verify staff-to-child ratios, check allergy information, verify pickup permissions, generate a daily summary, display important daily warnings, add a new child record, and view all children stored in the system.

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
6. Generate Daily Summary
7. Display Important Daily Warnings
8. Add a New Child Record
9. View All Children
10. Exit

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

## Feature 6: Generate Daily Summary

This feature supports **FR-9: Generate daily summary**.

To use this feature:

1. From the main menu, type `6`.
2. Press Enter.
3. The system displays a daily summary with the total number of children, children scheduled today, and allergy warnings found.

Example result:

```text
Total children in system: 4
Children scheduled today: 3
Allergy warnings found: 3
```

## Feature 7: Display Important Daily Warnings

This feature supports **FR-10: Display important daily warnings**.

To use this feature:

1. From the main menu, type `7`.
2. Press Enter.
3. The system displays important warnings related to allergies and children who are not scheduled for the day.

Example result:

```text
- Liam Smith has allergy warning: Peanut allergy
- Sophia Brown has allergy warning: Milk allergy
- Noah Wilson has allergy warning: Egg allergy
- Noah Wilson is not scheduled to attend today.
```

## Feature 8: Add a New Child Record

This feature supports **FR-11: Add a new child record**.

To use this feature:

1. From the main menu, type `8`.
2. Press Enter.
3. Enter the child ID.
4. Enter the child's full name.
5. Enter the child's age.
6. Enter the classroom.
7. Enter whether the child is scheduled today.
8. Enter allergy information or type `none`.
9. Enter an approved pickup contact.
10. The system adds the child record.

Example input:

```text
Enter child ID: 5
Enter child full name: Olivia Davis
Enter child age: 4
Enter classroom: Pre-K
Is the child scheduled today? (yes/no): yes
Enter allergy information or type none: none
Enter approved pickup contact name: Daniel Davis
```

Example result:

```text
Olivia Davis was added to the daycare system.
```

## Feature 9: View All Children

This feature supports **FR-12: View all children**.

To use this feature:

1. From the main menu, type `9`.
2. Press Enter.
3. The system displays all child records currently stored in the system.

Example result:

```text
ID: 1 | Name: Emma Johnson | Age: 4 | Classroom: Pre-K | Scheduled Today
ID: 2 | Name: Liam Smith | Age: 3 | Classroom: Toddler | Scheduled Today
ID: 3 | Name: Sophia Brown | Age: 5 | Classroom: Pre-K | Scheduled Today
ID: 4 | Name: Noah Wilson | Age: 4 | Classroom: Pre-K | Not Scheduled Today
```

## Exiting the Application

To exit the application:

1. From the main menu, type `10`.
2. Press Enter.

The system will display:

```text
Thank you for using Claire's Daycare Manager.
```
