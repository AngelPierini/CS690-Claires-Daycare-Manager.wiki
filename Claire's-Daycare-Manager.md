# Claire's Daycare Manager

## Assigned Scenario

Scenario 9 of 48: **A Day in the Life of Claire**

Claire operates a small daycare center and needs a simple .NET terminal application to help manage daily daycare tasks. Throughout the day, Claire faces several problems: confirming which children are expected to attend, checking staff-to-child ratios before group activities, identifying allergy warnings before meals, verifying pickup permissions, and reviewing daily issues before closing.

## Business Requirement

Claire's daycare needs a simple and reliable terminal-based system that helps staff manage daily attendance, staff-to-child ratios, child allergy information, and pickup permissions. The system should reduce the risk of manual paper-based mistakes by making important child safety and daily operation information easier to access before decisions are made.

The main business goal is to help Claire and her staff operate the daycare more safely and efficiently by ensuring that children are expected, properly supervised, protected from known allergies, and released only to approved pickup contacts.

## Use Cases

### UC-1: Check Daily Attendance

**Actor:** Daycare Staff

**Description:**
A daycare staff member checks whether a child is scheduled to attend on a specific day. This helps Claire confirm if a child who arrives at the daycare is expected for that day.

**Main Flow:**

1. The staff member opens the daycare management system.
2. The staff member selects the attendance option.
3. The staff member enters the child's name or ID.
4. The system displays whether the child is scheduled for that day.

**Related Requirements:**

* [[FR-1: View daily attendance list](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/1)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/1)
* [[FR-2: Search for a child in the attendance list](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/2)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/2)
* [[NFR-1: Simple terminal usability](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/11)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/11)
* [[NFR-2: Fast search response time](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/12)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/12)

---

### UC-2: Verify Staff-to-Child Ratio

**Actor:** Daycare Staff

**Description:**
Before starting a group activity, a staff member checks whether the number of staff members is enough for the number of children participating.

**Main Flow:**

1. The staff member selects the staff ratio check option.
2. The staff member enters the number of children.
3. The staff member enters the number of available staff members.
4. The system calculates whether the required staff-to-child ratio is met.
5. The system displays either an approval message or a warning message.

**Related Requirements:**

* [[FR-3: Enter number of children and staff](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/3)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/3)
* [[FR-4: Display ratio status](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/4)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/4)
* [[NFR-3: Accurate ratio calculation](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/13)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/13)
* [[NFR-4: Clear warning messages](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/14)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/14)

---

### UC-3: Check Allergy Information Before Meals

**Actor:** Daycare Staff

**Description:**
Before serving a meal or snack, a staff member checks whether any child has allergy warnings, such as peanut allergies.

**Main Flow:**

1. The staff member selects the allergy check option.
2. The staff member enters the child's name or ID.
3. The system displays the child's allergy information.
4. The staff member reviews the warning before serving food.

**Related Requirements:**

* [[FR-5: Store child allergy information](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/5)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/5)
* [[FR-6: Display allergy warnings](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/6)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/6)
* [[NFR-4: Clear warning messages](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/14)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/14)
* [[NFR-5: Reliable safety information](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/15)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/15)

---

### UC-4: Verify Pickup Permission

**Actor:** Daycare Staff

**Description:**
Before releasing a child, a staff member checks whether the person picking up the child is listed as an approved pickup contact.

**Main Flow:**

1. The staff member selects the pickup permission option.
2. The staff member enters the child's name or ID.
3. The staff member enters or selects the pickup person's name.
4. The system displays whether the person is approved to pick up the child.
5. The staff member follows the system result before releasing the child.

**Related Requirements:**

* [[FR-7: Store approved pickup contacts](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/7)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/7)
* [[FR-8: Verify pickup authorization](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/8)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/8)
* [[NFR-5: Reliable safety information](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/15)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/15)
* [[NFR-6: Data privacy](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/16)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/16)

---

### UC-5: Review Daily Summary

**Actor:** Claire

**Description:**
At the end of the day, Claire reviews a summary of important daycare information, including unclear schedules, ratio warnings, allergy checks, and pickup authorization checks.

**Main Flow:**

1. Claire selects the daily summary option.
2. The system displays the day's attendance checks, ratio checks, allergy warnings, and pickup permission checks.
3. Claire reviews the summary before closing the daycare.

**Related Requirements:**

* [[FR-9: Generate daily summary](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/9)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/9)
* [[FR-10: Display important daily warnings](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/10)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/10)
* [[NFR-1: Simple terminal usability](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/11)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/11)
* [[NFR-7: Organized and readable output](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/17)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/17)

## Functional Requirements

Functional requirements are listed as GitHub issues.

* [[FR-1: View daily attendance list](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/1)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/1)
* [[FR-2: Search for a child in the attendance list](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/2)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/2)
* [[FR-3: Enter number of children and staff](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/3)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/3)
* [[FR-4: Display ratio status](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/4)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/4)
* [[FR-5: Store child allergy information](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/5)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/5)
* [[FR-6: Display allergy warnings](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/6)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/6)
* [[FR-7: Store approved pickup contacts](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/7)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/7)
* [[FR-8: Verify pickup authorization](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/8)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/8)
* [[FR-9: Generate daily summary](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/9)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/9)
* [[FR-10: Display important daily warnings](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/10)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/10)

## Non-Functional Requirements

Non-functional requirements are listed as GitHub issues.

* [[NFR-1: Simple terminal usability](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/11)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/11)
* [[NFR-2: Fast search response time](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/12)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/12)
* [[NFR-3: Accurate ratio calculation](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/13)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/13)
* [[NFR-4: Clear warning messages](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/14)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/14)
* [[NFR-5: Reliable safety information](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/15)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/15)
* [[NFR-6: Data privacy](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/16)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/16)
* [[NFR-7: Organized and readable output](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/17)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/issues/17)

## Constraints

The following constraints are hard requirements for this project:

* The user interface will be console-based.
* The application must use the latest version of .NET, which is currently .NET 10.
* The application must be a terminal application.
* The system should be simple enough for daycare staff to use without technical training.

## Prioritization

The use cases and requirements are prioritized based on child safety, daily daycare operations, and project scope.

### High Priority

The highest priority items are the features related to attendance, staff-to-child ratio checks, allergy warnings, and pickup authorization. These are high priority because they directly affect child safety and daily daycare decisions.

High priority use cases:

* UC-1: Check Daily Attendance
* UC-2: Verify Staff-to-Child Ratio
* UC-3: Check Allergy Information Before Meals
* UC-4: Verify Pickup Permission

High priority functional requirements:

* FR-1: View daily attendance list
* FR-2: Search for a child in the attendance list
* FR-3: Enter number of children and staff
* FR-4: Display ratio status
* FR-5: Store child allergy information
* FR-6: Display allergy warnings
* FR-7: Store approved pickup contacts
* FR-8: Verify pickup authorization

High priority non-functional requirements:

* NFR-1: Simple terminal usability
* NFR-3: Accurate ratio calculation
* NFR-4: Clear warning messages
* NFR-5: Reliable safety information

### Medium Priority

The medium priority items are still important, but they are less urgent than the safety-related checks. The daily summary is useful for reviewing the day, but it does not need to happen before every immediate safety decision.

Medium priority use case:

* UC-5: Review Daily Summary

Medium priority functional requirements:

* FR-9: Generate daily summary
* FR-10: Display important daily warnings

Medium priority non-functional requirements:

* NFR-2: Fast search response time
* NFR-6: Data privacy
* NFR-7: Organized and readable output

### Prioritization Reasoning

Attendance, allergy warnings, staff ratio checks, and pickup authorization are prioritized first because they help prevent the most serious daycare problems. These features support immediate decisions that staff need to make during the day. The daily summary is prioritized lower because it is mainly used for review at the end of the day, not for urgent decisions. Non-functional requirements such as usability, clear warnings, reliable information, and accurate calculations are important because the system needs to be easy to use and trustworthy in a busy daycare environment.

## Prototype

The prototype shows the overall console-based application flow for Claire's Daycare Manager.

Prototype page: [[Claire's Daycare Manager Prototype](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/wiki/Claire's-Daycare-Manager-Prototype)](https://github.com/AngelPierini/CS690-Claires-Daycare-Manager/wiki/Claire's-Daycare-Manager-Prototype)