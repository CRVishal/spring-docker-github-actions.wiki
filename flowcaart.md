```mermaid
graph TD;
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
flowchart TB
    subgraph one
    A[User]--Books Appointment Offline-->B[Pracsoft];
    B-->C[MSSQL Database]
    end
    subgraph two
    b1-->b2
    end
    subgraph three
    c1-->c2
    end
```