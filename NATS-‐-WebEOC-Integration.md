# Reading Data from WebEOC

Integration with WebEOC is provided via the WebEOC component and the NATS container for integrating complaint data entered in the WebEOC system into NatSuite.

To start the NATS container, issue the command `docker-compose up nats`

To start WebEOC, navigate to the webeoc directory and exetute `npm start`

Note that an .env file is required to start WebEOC.  Here are the required parameters:

* WEBEOC_USERNAME="API_COS_Complaints"
* WEBEOC_PASSWORD=<webeoc password>
* WEBEOC_POSITION="API - COS Complaint"
* WEBEOC_INCIDENT="Daily Operations"
* WEBEOC_URL="https://bc.demo.webeocasp.com/bc/api/rest.svc"
* WEBEOC_COMPLAINT_HISTORY_SECONDS=600
* WEBEOC_CRON_EXPRESSION="*/5 * * * *"  -- note this is "*/1 * * * *" in production
* NATS_HOST="nats://host.docker.internal:4222" 
* COMPLAINTS_MANAGEMENT_API_URL="http://host.docker.internal:3001/api/v1"
* COMPLAINTS_API_KEY=<secret key>
* WEBEOC_LOG_PATH="/mnt/data"
* WEBEOC_DATE_FILTER="2025-01-01T08:00:00Z"
* WEBEOC_LOG_RETENTION_DAYS="1"
* WEBEOC_SESSION_TIME_MILLISECONDS="1800000"

Also note that if you're starting this via docker-compose that you'll want the .env file in your root directory.

## High level process overview
* The webEOC scheduler has a cron job that will poll the webEOC APIs on a set interval
* To authenticate to the WebEOC API we have to make a POST request to the Session URL.   To end the session a DELETE request is initiated.
* WebEOC has requested that we create a maximum of one session per day.
* There is an idle timeout of 20 minutes on the WebEOC sessions, however given that we are polling every 5 minutes, this is not encountered.
* When items are found, they are published to a Staging NATS Topic
* The subscriber to that topic calls the backend REST api to stage the complaint and then publishes a message to a Processing NATS Topic
* The subscriber to the processing topic calls the backend REST api to load the complaint into the live tables
* The process records the last time the pull was successful (even if no data was found) and during the next poll we only query for data that has been added or updated to WebEOC during that time.   

## Troubleshooting
* If an item gets stuck in the processing state the stored procedures to load them into the live tables can be re-executed:
  * first update staging_complaint.staging_status_code to be 'PENDING'
  * then run the stored procedure: insert_complaint_from_staging (or insert_complaint_update_from_staging)
* If an item never made it to the processing state but you have the JSON from the webEOC API you can insert the JSON into the staging_complaint table and then execute the stored procedure as per above.
* If an item was not picked up by the poll, you can "trick" the process into picking it up by extending the complaint history window
  * mount the PVC where the log files are being written
  * navigate to the /mnt/data directory - in this directory there should be a log file for each API, and for each day
    * Complaint(s)_2025-08-15.log
    * Complaint Update(s)_2025-08-15.log
    * Action(s) Taken_2025-08-15.log
    * Action Taken Update(s)_2025-08-15.log
  * edit the file of the API you want to expand the window of and add a new line with the new date (all records since this date will be pulled - the system will sort out the duplicates)
    * if the last line in the file is: 2025-08-15 17:40:01: Logged 3 Complaint(s)
    * add the following below it to grab all the complaints from the start of the day:  2025-08-15 00:00:00: Logged 0 Complaint(s)

# Writing Data to WebEOC

WebEOC has provided an API that we can write to in order to indicate an officer has been assigned to a complaint.  This a REST API and is called from our backend container.   NATS is not involved.

The following entries will need to be added to the backend .env file

* WEBEOC_WRITE_USERNAME="API_ECC_NatCom"
* WEBEOC_WRITE_PASSWORD=<password>
* WEBEOC_WRITE_POSITION="API - ECC NatCom"
* WEBEOC_INCIDENT="Daily Operations"
* WEBEOC_URL="https://bc.demo.webeocasp.com/bc/api/rest.svc"

## High level process overview

* When a complaint moves from unassigned to assigned construct a message and send to webEOC.
* The message only has a single parameter "data" which is contains JSON (note when calling via Postman the JSON must be escaped)
  * "nc_off_assign": "Yes"
  * "nc_dt_assign": <Current Datetime in UTC e.g. 08/11/2025 18:31:24"
* Currently a session is created and deleted per assignment - however this is still under discussion at the time of writing this article

## Troubleshooting

* Check backend container logs for errors. 
* A missed message can be resent via the application by editing the complaint to remove the current assignee and then reassigning that officer to the complaint.

## WebEOC URL (Dev/Test)

* https://bc.demo.webeocasp.com/bc/samlsso



