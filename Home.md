CancelAppointmentSchedular
This class contains the schedulers which checks for canceled Appointments in both Pracsoft(offline) MSSQLdb and Lifeforce digital(online) db which triggers in every 5 seconds

What are canceled Appointments?
Whenever a patient books an appointment but due to any reason the patient cancels the appointment through Pracsoft(offline)/Lifeforce(online) that should be reflected in the Lifeforce Database and vice-versa.
 
Name of the scheduler inside the CancelAppointmentSchedular class are
1- "fetchNewCancelAppointmentSchedule()"
This methods checks for new canceled appointment from the lifeforce database by calling a web Api and if any canceled appointments are found it will cancel those appointment in Pracsoft MSSQLdb also.
> Note: When we cancel appointment from Pracsoft database it removes that particular appointment data from appointment table
and inserts it into respective table of MSSQLdb(history Table) then to Sync-database
 
 
2- "scanDelAppointmentSchedule()"
This method first checks the sync-database for the latest synced canceled appointmentID and searches for new cancellations after the latest synced canceled appointmentID by querying the Pracsoft MSSQLdb and if any canceled appointments are found in "history table" of MSSQLdb then that canceled appointment is synced with lifeforce database. If the insertion is successful the canceled appointment are also inserted in to sync-database
 
> Note : if the sync-database is empty scheduler reads the top five rows of of Pracsoft MSSQLdb and the loop continues
 
 
 
PracScheduler
This class contains the schedulers which checks for new Practitioners or any Updations for existing Practitioner's profile in Pracsoft(offline) MSSQLdb and inserts the same in lifeforce database by using web Apis.
Similar to other schedulers this scheduler also triggers in every 5 seconds

Practitioners need to be registered on both Pracsoft(offline) and lifeforce digital application(online) in order to book appointments with them

Note: If the Practitioners profile is not registered through lifeforce digital(online) then they won't be able to see their appointments or no one will be able to book appointment in respect to that practitioner through Lifeforce Digital.

The methods of insertion and updation are  
"scanNewPracSchedule()"
This method first checks the sync-database for the latest synced practitionerID and then searches for any new practitioners registered after the latest synced practitionerID in Pracsoft MSSQLdb by querying through it, if new Practitioner are found they are inserted firstly to the lifeforce database by calling web Api and if insertion is successful insertion in sync-database is performed.
 
"scanUpdatedPrac()"
This method is responsible for checking if any updates are made to the existing practitioner profile or not. In simple terms this is done by comparing the practitioner's generated hash value with hash value of sync database of that practitioner.
If they are found to be the same no action is taken. If changes are found  then the updated value of practitioner are sent to lifeforce database by calling
web Api and if insertion is successful insertion in sync-database is performed.
Again if the sync-database is empty scheduler reads the top five rows of of Pracsoft MSSQLdb and the loop continues
 
> Note : Clinicalsync only sends offline practitioner profile to the Lifeforce digital web application it is responsibility of web application to register and link that
profile with offline profile
 
 
 
PatientScheduler
Similar to other schedulers this scheduler is responsible for checking new Patients in both Pracsoft(offline) MSSQLdb and Lifeforce digital(online) and if found creating the data-sync between them. Similar to other schedulers this scheduler also triggers in every 5 seconds
 
Whenever a new patient walks in the clinic to book their appointment a new patient profile is created in Pracsoft existing profile can be used for a revisiting patient this profile represents the patient model in Pracsoft and lifeforce databases.

The scheduler methods of this class are
"scanNewAPatientSchedule()"
This method first checks the sync-database for the latest synced patientID and then searches for any new patient after latest synced patientID, by querying the Pracsoft MSSQLdb and if any new patients are found they are inserted into the lifeforce database by calling web Api and if insertion is successful insertion in sync-database is performed.
 
"fetchNewPatientSchedule()"
Similar to above method this method searches for new patient that have registered themselves using the lifeforce digital web application for that a web Api is called which checks newly created patients if any patients are found they are inserted into the Pracsoft database and then to the sync database.

Note : If a patient profile is created in Lifeforce(online) Application and same Patient is created in Pracsoft(offline) or vice-versa in such scenario clinical sync compares these profiles on basis of "DOB", "Email" , "PhnHome", "Phnwork" and "PhnMobile" if these values are same, then new profile is not created but if the values are different then new Patient profile is created.
