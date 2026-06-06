This page contains the activity diagrams for the main use cases in the Claire's Daycare Manager system. Each diagram shows the flow of actions between the daycare staff and the console-based application.

These activity diagrams were created using Mermaid in GitHub Wiki as an equivalent visual modeling tool.

## UC-1: Check Daily Attendance

```mermaid
flowchart TD
    A([Start]) --> B[Staff selects Check Daily Attendance]
    B --> C[System asks for child name or ID]
    C --> D[Staff enters child name or ID]
    D --> E{Is the child scheduled today?}
    E -->|Yes| F[Display child is scheduled]
    E -->|No| G[Display child is not scheduled]
    F --> H[Return to main menu]
    G --> H
    H --> I([End])
```

## UC-2: Verify Staff-to-Child Ratio

```mermaid
flowchart TD
    A([Start]) --> B[Staff selects Verify Staff-to-Child Ratio]
    B --> C[System asks for number of children]
    C --> D[Staff enters number of children]
    D --> E[System asks for number of staff members]
    E --> F[Staff enters number of staff members]
    F --> G{Is the ratio acceptable?}
    G -->|Yes| H[Display activity can begin]
    G -->|No| I[Display ratio warning]
    H --> J[Return to main menu]
    I --> J
    J --> K([End])
```

## UC-3: Check Allergy Information Before Meals

```mermaid
flowchart TD
    A([Start]) --> B[Staff selects Check Allergy Information]
    B --> C[System asks for child name or ID]
    C --> D[Staff enters child name or ID]
    D --> E{Does the child have allergies?}
    E -->|Yes| F[Display allergy warning]
    E -->|No| G[Display no allergy warning found]
    F --> H[Staff reviews warning before serving food]
    G --> I[Staff may continue meal service]
    H --> J[Return to main menu]
    I --> J
    J --> K([End])
```

## UC-4: Verify Pickup Permission

```mermaid
flowchart TD
    A([Start]) --> B[Staff selects Verify Pickup Permission]
    B --> C[System asks for child name or ID]
    C --> D[Staff enters child name or ID]
    D --> E[System asks for pickup person's name]
    E --> F[Staff enters pickup person's name]
    F --> G{Is the pickup person approved?}
    G -->|Yes| H[Display pickup is approved]
    G -->|No| I[Display pickup is not approved]
    H --> J[Staff may release child]
    I --> K[Staff does not release child]
    J --> L[Return to main menu]
    K --> L
    L --> M([End])
```

## UC-5: Review Daily Summary

```mermaid
flowchart TD
    A([Start]) --> B[Claire selects Review Daily Summary]
    B --> C[System collects daily attendance checks]
    C --> D[System collects ratio warnings]
    D --> E[System collects allergy warnings]
    E --> F[System collects pickup authorization checks]
    F --> G[System displays daily summary]
    G --> H{Are there important warnings?}
    H -->|Yes| I[Claire reviews warnings]
    H -->|No| J[Claire confirms day is complete]
    I --> K[Return to main menu]
    J --> K
    K --> L([End])
```

## Activity Diagram Explanation

These activity diagrams describe the main user actions and system responses for each use case. They are designed at a high level because the project is a console-based daycare management application. Each diagram begins with a menu selection, shows the input needed from the user, and ends by returning to the main menu.
