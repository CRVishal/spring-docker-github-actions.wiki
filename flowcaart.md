```mermaid
graph TD;
    A[User]--Books Appointment Offline-->B[Pracsoft]
    B-->C[MSSQL Database];
    D[User]--Books Appointment Online-->E[Lifeforce Digital Application];
    E-->f[Lifeforce Database];
    G[ClinicalSync]--Storing or fetching initial.properties-->h[Uam Database];
    g--Reading/Writing Data-->i[SyncDatabase];
    g--read/write medical records-->c;
    g--read/write medical records-->f;
 
```