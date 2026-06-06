This page shows the architecture design for Claire's Daycare Manager. The system is designed as a simple console-based .NET terminal application.

## Architecture Diagram

This architecture diagram was created using Mermaid in GitHub Wiki as an equivalent to Excalidraw.

```mermaid id="7f2shp"
flowchart TD
    A[User: Claire or Daycare Staff] --> B[Console User Interface]

    B --> C[Application Menu Controller]

    C --> D[Attendance Service]
    C --> E[Ratio Check Service]
    C --> F[Allergy Service]
    C --> G[Pickup Permission Service]
    C --> H[Daily Summary Service]

    D --> I[Child Data]
    D --> J[Attendance Records]

    E --> K[Staff Data]
    E --> L[Ratio Check Records]

    F --> I
    F --> M[Allergy Data]

    G --> I
    G --> N[Pickup Contact Data]

    H --> J
    H --> L
    H --> M
    H --> N
```

## Architecture Explanation

The application uses a simple layered architecture because the project is a small console-based .NET system.

The **Console User Interface** is responsible for showing the menu, asking the user for input, and displaying results or warning messages.

The **Application Menu Controller** receives the user's menu choice and sends the request to the correct service.

The service classes contain the main application logic:

* The **Attendance Service** checks whether a child is scheduled for the day.
* The **Ratio Check Service** verifies whether the staff-to-child ratio is acceptable.
* The **Allergy Service** displays allergy warnings before meals or snacks.
* The **Pickup Permission Service** checks whether a person is approved to pick up a child.
* The **Daily Summary Service** collects important information from the day and displays a summary.

The data section represents the information used by the system, such as child data, staff data, attendance records, allergy data, pickup contact data, and ratio check records.

This architecture matches the project because the system is small, console-based, and focused on a few clear daycare management tasks.
