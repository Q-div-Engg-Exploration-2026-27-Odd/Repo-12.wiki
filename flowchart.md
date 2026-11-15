
# Automated Food Washing Machine
### (Using Salt Water)

```mermaid
flowchart TD

    A([START]) --> B[/Initialize System/]
    B --> C[/Check Lid Sensor/]
    C --> D{Is Lid Closed?}

    D -->|YES| E[/Press Start Button/]
    D -->|NO| C

    E --> F[Start DC Motor<br/>Rotate Basket]
    F --> G[Start Water Pump]
    G --> H[Spray Salt Water<br/>Through Nozzles]
    H --> I[Continue Washing]
    I --> J{Washing Time<br/>Completed?}

    J -->|NO| I
    J -->|YES| K[Stop Water Pump]
    K --> L[Stop DC Motor]
    L --> M([WASHING COMPLETED])

    F -->|Emergency Pressed| N[Emergency Stop]
    N --> O[Stop Motor<br/>and Water Pump]
    O --> P([SYSTEM STOPPED])

    classDef start fill:#d5f5c5,stroke:#218838,stroke-width:2px,color:#000
    classDef process fill:#ffe5a8,stroke:#946200,stroke-width:2px,color:#000
    classDef decision fill:#e5d5ff,stroke:#6040a0,stroke-width:2px,color:#000
    classDef operation fill:#cce5ff,stroke:#1769aa,stroke-width:2px,color:#000
    classDef emergency fill:#ffcaca,stroke:#b52b2b,stroke-width:2px,color:#000

    class A,M,P start
    class F,G,H,I,K,L,O process
    class D,J decision
    class B,C,E operation
    class N emergency
```

---

**Automated Food Washing Machine Project**
