```mermaid
graph LR;
    A[User]--Books Appointment Offline-->B[Pracsoft]
    B-->C[MSSQL Database];
    D[User]--Books Appointment Online-->E[Lifeforce Digital Application];
    E-->F[Lifeforce Database];
    G[ClinicalSync]--Storing or fetching initial.properties-->H[Uam Database];
    G--Reading/Writing Data-->I[SyncDatabase];
    G--read/write medical records-->C;
    G--read/write medical records-->F;
 
```

```mermaid
flowchart TD
    subgraph Offlne Mode
    A[User]--Books Appointment Offline-->B[Pracsoft];
    B-->C[MSSQL Database]
    end
    subgraph Online Mode
    D[User]--Books Appointment Online-->E[Lifeforce Digital Application]
    E-->F[Lifeforce Database]
    end
    subgraph ClinicalSync
    G[ClinicalSync]--Storing or fetching initial.properties-->H[Uam Database];
    G--Reading/Writing Data-->I[SyncDatabase];
    end
    subgraph from web to Pracsoft
    G--read medical records-->F;
    G--write medical records-->C;
    end
    subgraph from Pracsoft to Web
    G--read medical records-->C;
    G--write medical records-->F;
    end
```