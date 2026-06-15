```mermaid
flowchart LR
    subgraph Shiny["Shiny"]
        UI[ui.R]
        SRVR[server.R]
    end
    subgraph Oracle["Oracle"]
      SUMREPO[(SUMMARY REPO)]
      BSCMDF[(BSC_METRICS_FINAL_DF)]
    end
    
    USR[User] <--> UI
    UI <--> SRVR


    classDef navy fill:#212070,stroke:#212070,color:#ffffff
    classDef animate stroke-dasharray: 9,5,stroke-dashoffset: 900,animation: dash 25s linear infinite
    classDef cyan fill:#06ABEB,stroke:#0689BC,color:#ffffff
    classDef magenta fill:#DC298D,stroke:#B02171,color:#ffffff
    classDef gray fill:#63666A,stroke:#63666A,color:#ffffff
    class SUMREPO navy
    class UI,SRVR cyan
    class BSCMDF magenta
    class USR gray
```