# Introduction to Data Exports

It is the current business process to request data exports every month from the complaint and case management systems.  This process may be replaced in the future with self service access via Metabase.   This page will describe the location of the exports and the process for running and distributing them.

## Location of Exports

The data exports can be found in the /export directory

## Connecting to the Production Database 

See https://github.com/bcgov/nr-compliance-enforcement/wiki/Openshift

## Export of Scripts

* Execute complaint-management-reporting.sql
* Export the results to a CSV File.

## Manual Adjustments to Export

* Convert the results to an XLSX File.
* Password Protect the XLSX File (See Alec or Miwa for the scheme).
* Format the date column (Column C 'Date Logged) to be of type Date in the format YYYY-MM-DD

![image](https://github.com/user-attachments/assets/d06f5922-a945-4f12-b556-8c66b66205ba)

* Format the datetime column (Column D 'Incident Datetime) to be of type Custom in the format YYYY-MM-DD hh:mm

![image](https://github.com/user-attachments/assets/36496955-bbfa-4dfe-80ee-06ea0cc486f2)

* Resize all the columns so that the whole thing is readable.   This can be done easily by highlighting all columns by clicking at the top left of the sheet, and then double clicking between column A and B

![image](https://github.com/user-attachments/assets/8953d3c5-484f-4834-8e28-9e489958e1d3)

* Save the file as <Month> <Year> Complaint data.xlsx

## Delivery of Export

* Once the file has been password protected it can be emailed.