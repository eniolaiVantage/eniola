flowchart TD

%% Entry points
A[Patient / Family] -->|Emergency Button| B[Mobile App - Emergency Request]
A2[Hospital / Clinic / Care Home] -->|Schedule Transport| C[Web Dashboard - Non-Emergency Request]

%% Emergency Flow
B --> D[GPS Location Auto-Capture]
D --> E[Dispatch Center Alerted]
E --> F{Nearest Vehicle Available?}
F -->|Yes| G[ALS/BLS Ambulance Assigned]
F -->|No| H[Escalate / Partner Network]
G --> I[Ambulance En Route with Tracking]
I --> J[Patient Pickup + Hospital Transport]
J --> K[Completion + Billing via Wallet/Insurance]

%% Non-Emergency Flow
C --> L{Routine or One-off?}
L -->|Routine| M[Recurring Schedule Created]
L -->|One-off| N[Single Trip Booking]
M --> O[Assign Shuttle/Van/Ambulance]
N --> O
O --> P[Patient Transport Completed]
P --> K

%% Parallel Notes
subgraph Service Types
G
O
end

subgraph Stakeholders
A
A2
E
end
