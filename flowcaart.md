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
flowchart TD
    subgraph one
    A[User]--Books Appointment Offline-->B[Pracsoft];
    B-->C[MSSQL Database]
    end
    subgraph two
    D[User]--Books Appointment Online-->E[Lifeforce Digital Application]
    E-->F[Lifeforce Database]
    end
    subgraph three
    G[ClinicalSync]--Storing or fetching initial.properties-->H[Uam Database];
    G--Reading/Writing Data-->I[SyncDatabase];
    end
    G--read/write medical records-->C;
    G--read/write medical records-->F;
```