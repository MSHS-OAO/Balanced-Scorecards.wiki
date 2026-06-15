```mermaid
flowchart LR
    subgraph Shiny["Shiny"]
        UI[ui.R]
        SRVR[server.R]
    end
    subgraph Oracle["Oracle Database"]
      BSCMDF[(BSC_METRICS_FINAL_DF)]
      SUMREPO[(SUMMARY REPO)]
      BSCMAPPING[(BSC_MAPPING_TABLE)]
      BSCPTEXP[(BSC_PATIENT_EXPERIENCE_<br>REPO)]
      BSCTARGET[(BSC_TARGET_STATUS)]

    end
    
    USR[User] <--> UI
    UI <--> SRVR
     
    SUMREPO --> BSCMDF
    BSCMAPPING --> BSCMDF

   SRVR --> SUMREPO
   BSCMDF --> SRVR
   BSCTARGET --> SRVR
   BSCMAPPING --> SRVR
   BSCPTEXP <--> SRVR

 


    classDef navy fill:#212070,stroke:#ffffff,color:#ffffff
    classDef animate stroke-dasharray: 9,5,stroke-dashoffset: 900,animation: dash 25s linear infinite
    classDef cyan fill:#06ABEB,stroke:#06ABEB,color:#ffffff
    classDef magenta fill:#DC298D,stroke:#ffffff,color:#ffffff
    classDef gray fill:#63666A,stroke:#63666A,color:#ffffff
    class SUMREPO,BSCMAPPING,BSCTARGET,BSCPTEXP navy
    class UI,SRVR cyan
    class BSCMDF magenta
    class USR gray
```