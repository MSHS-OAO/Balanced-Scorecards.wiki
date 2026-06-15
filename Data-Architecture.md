```mermaid
flowchart LR
    subgraph Shiny["Data Sources"]
        EPIC[Epic Clarity/MSX Extracts]
        ORA[("Oracle ADW<br>(internal refresh procs and views)")]
        EMAIL[Data Dumps via Email/Sharepoint/One Drive]
        XLS[Excel / CSV Inputs in Shared Drive]
    end
    subgraph Oracle["Development"]
        RS[POSIT Workbench]
        GH[GitHub Repos]
    end
    

  

    classDef navy fill:#212070,stroke:#212070,color:#ffffff
    classDef animate stroke-dasharray: 9,5,stroke-dashoffset: 900,animation: dash 25s linear infinite
    classDef cyan fill:#06ABEB,stroke:#0689BC,color:#ffffff
    classDef magenta fill:#DC298D,stroke:#B02171,color:#ffffff
    classDef gray fill:#63666A,stroke:#63666A,color:#ffffff
    class EPIC,ORA,EMAIL,XLS navy
    class RS,GH cyan
    class SHINY,RPT magenta
    class e1 animate
    class USR gray
```