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
sequenceDiagram
    participant User-1
    participant User-2
    participant Pracsoft
    participant MSSQL Database
    participant Lifeforce Web Application
    participant Lifeforce Database
    participant Clinicalsync
    participant Uam Embedded Database
    participant Embedded Sync Database
    User-1->>Pracsoft: Books Appointment Offline
    User-2->>Lifeforce Web Application: Books Appointment Online
    viewscreen->>iframe: html & javascript
    iframe->>dotcom: iframe ready
    dotcom->>iframe: set mermaid data on iframe
    iframe->>iframe: render mermaid
```