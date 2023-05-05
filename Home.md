```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->A;
    B-->D;
    C-->D;
```
CancelAppointmentSchedular
This class is contains the schedulers which checks for canceled Appointments in both Pracsoft(offline) MSSQLdb and Lifeforce digital(online) db
What are canceled Appointments?
Whenever a patient books and appointment but is not able to attend it due to any reason the patient can cancel the appointment if the appointment is canceled in Pracsoft(offline) that should be reflected in the Lifeforce Database and vice versa.
 
The methods responsible for running the schedulers are
"fetchNewCancelAppointmentSchedule()"
This methods checks for new canceled appointment from the lifeforce database by calling a web Api and if any canceled appointment are it will insert those in Pracsoft MSSQLdb and then to Sync-database
 
 
"scanDelAppointmentSchedule()"
This method first checks the sync-database for the latest synced canceled appointment and searches for new cancellations after that by querying the Pracsoft MSSQLdb and if any canceled appointment are found the are inserted in to Pracsoft MSSQLdb(by calling web Api) if the insertion is successful the canceled appointment are also inserted in to sync-database
 
> Note : if the sync-database is empty scheduler reads the top five rows of of Pracsoft MSSQLdb and the loop continues
 
 -----------------------------------------------*----------------------------------------------------------------------------
 
PracScheduler
This class is contains the schedulers which checks for new Practitioners or any Updations in existing Practitioner's profile in Pracsoft(offline) MSSQLdb and inserts the same in lifeforce database by using web Apis

Practitioners need to be registered on both Pracsoft(offline) and lifeforce digital application(online) in order to book appointments with them

The methods of insertion and updation are  
"scanNewPracSchedule()"
This method first checks the sync-database for the latest synced practitioner and then searches for new practitioners registered in Pracsoft MSSQLdb by querying through it, if new Practitioner are found they are inserted firstly to the lifeforce database by calling web Api and if insertion is successful insertion in sync-database is performed.
 
"scanUpdatedPrac()"
This method is responsible for checking if any updates are made to the existing practitioner profile or not. In simple terms this is done by comparing all the practitioner in sync-database with the practitioner model in Pracsoft MSSQLdb if they are found to be the same no action is taken. If changes are found the sync-database and lifeforce database are updated with this new data.
Again if the sync-database is empty scheduler reads the top five rows of of Pracsoft MSSQLdb and the loop continues
 
> Note : Clinicalsync only for sends offline practitioner profile to the Lifeforce digital web application it is responsibility of web application to register and link that profile with offline profile
 
 
PatientScheduler
Similar to other schedulers this scheduler is responsible for checking new Patients in both Pracsoft(offline) MSSQLdb and Lifeforce digital(online) and if found creating the data-sync between them.
 
Whenever a new patient walks in the clinic to book their appointment a new patient profile is created in Pracsoft existing profile can be used for a revisiting patient this profile represents the patient model in Pracsoft and lifeforce databases.

The scheduler methods of this class are
"scanNewAPatientSchedule()"
This method first checks the sync-database for the latest synced patientID searches for next ID after that by querying the Pracsoft MSSQLdb and if any new patients are found they are inserted into the lifeforce database by calling web Api and if insertion is successful insertion in sync-database is performed.
 
"fetchNewPatientSchedule()"
Similar to above method this method searches for new patient that have registered themselves using the lifeforce digital web application for that a web Api is called which checks newly created patients if any patients are found they are inserted into the Pracsoft database and then to lifeforce database. 
