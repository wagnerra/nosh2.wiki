# NOSH2 Database Data Dictionary

## demographics
* **reminder_to** - Cell phone number or email to be used to send SMS or email for reminder purposes.

## demographics_relate
* **appointment_reminder** - Date that a sms or email must be sent to patient with an appointment reminder. Useful when you need to remember your patients to come back for a regular routine encounter for exams, etc.

## practiceinfo
* **appointment_sent_date** - Date of batch process last run. Process is the php script that run on crontab to send sms and emails for appointment reminders.
