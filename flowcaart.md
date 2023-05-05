```mermaid
graph TD;
    A[User]--Books Appointment Offline-->B[Pracsoft]
    B-->C[MSSQL Database];
    A-->C;
    B-->A;
    B-->D;
    C-->D;
```