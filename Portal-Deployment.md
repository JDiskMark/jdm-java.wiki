
```mermaid
graph LR
    subgraph Clients ["Local Client Apps"]
        WIN["java windows<br/>(derby db)"]
        LIN["java on linux<br/>(derby db)"]
        MAC["java on macos<br/>(derby db)"]
    end

    PORTAL["www.jdiskmark.net Portal<br/>(ec2 instance)"]
    MONGO[("atlas mongo<br/>instance")]

    WIN & LIN & MAC -- "REST/pub" --> PORTAL
    PORTAL --> MONGO

    style PORTAL fill:#1a1a1a,stroke:#fff,color:#fff
    style MONGO fill:#1a1a1a,stroke:#fff,color:#fff
    style WIN fill:#1a1a1a,stroke:#fff,color:#fff
    style LIN fill:#1a1a1a,stroke:#fff,color:#fff
    style MAC fill:#1a1a1a,stroke:#fff,color:#fff
```