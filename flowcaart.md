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
================================================================================
================================================================================

```mermaid
flowchart LR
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
    G--read/write medical records-->F;
    G--read/write medical records-->C;
```

===================================================================================
===================================================================================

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
    G--read/write medical records-->F;
    G--read/write medical records-->C;
```