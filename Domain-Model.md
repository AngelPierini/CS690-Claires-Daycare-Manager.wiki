This domain model represents the main objects used in the Claire's Daycare Manager system. The model focuses on the daycare domain, including children, staff members, attendance records, allergies, pickup contacts, ratio checks, and daily summaries.

## Class Diagram

This class diagram was created using Mermaid in GitHub Wiki as an equivalent visual modeling tool.

```mermaid
classDiagram
    class Child {
        +int childId
        +string fullName
        +int age
        +string classroom
        +bool isScheduledToday
    }

    class StaffMember {
        +int staffId
        +string fullName
        +string role
        +bool isAvailable
    }

    class AttendanceRecord {
        +int attendanceId
        +date attendanceDate
        +string status
        +checkAttendance()
    }

    class AllergyInfo {
        +int allergyId
        +string allergyName
        +string severity
        +string warningMessage
    }

    class PickupContact {
        +int contactId
        +string fullName
        +string relationship
        +bool isApproved
    }

    class RatioCheck {
        +int ratioCheckId
        +int numberOfChildren
        +int numberOfStaff
        +bool ratioMet
        +calculateRatio()
    }

    class DailySummary {
        +int summaryId
        +date summaryDate
        +int attendanceChecks
        +int ratioWarnings
        +int allergyWarnings
        +int pickupChecks
        +generateSummary()
    }

    Child "1" --> "many" AttendanceRecord
    Child "1" --> "many" AllergyInfo
    Child "1" --> "many" PickupContact
    StaffMember "many" --> "many" RatioCheck
    RatioCheck "many" --> "1" DailySummary
    AttendanceRecord "many" --> "1" DailySummary
    AllergyInfo "many" --> "1" DailySummary
    PickupContact "many" --> "1" DailySummary
```

## Domain Model Explanation

The **Child** class is the center of the system because most daycare tasks are related to children. Each child can have attendance records, allergy information, and approved pickup contacts.

The **StaffMember** class represents daycare employees who help supervise children and participate in ratio checks.

The **AttendanceRecord** class stores whether a child is scheduled or present on a specific day.

The **AllergyInfo** class stores important allergy warnings that staff must review before meals or snacks.

The **PickupContact** class stores approved people who are allowed to pick up a child.

The **RatioCheck** class supports the staff-to-child ratio use case by comparing the number of children and staff.

The **DailySummary** class collects important information from the day, such as attendance checks, ratio warnings, allergy warnings, and pickup authorization checks.
