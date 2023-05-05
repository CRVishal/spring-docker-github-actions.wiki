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
    participant dotcom
    participant iframe
    participant viewscreen
    dotcom->>iframe: loads html w/ iframe url
    iframe->>viewscreen: request template
    viewscreen->>iframe: html & javascript
    iframe->>dotcom: iframe ready
    dotcom->>iframe: set mermaid data on iframe
    iframe->>iframe: render mermaid
```