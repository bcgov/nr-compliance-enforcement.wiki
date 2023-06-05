# Introduction

Logs can be queried via Kibana (https://kibana-openshift-logging.apps.silver.devops.gov.bc.ca/app/kibana).  Kibana is an open-source data visualization and exploration tool developed by Elastic. It is designed to work in conjunction with Elasticsearch, a distributed search and analytics engine, to provide a user-friendly interface for analyzing and visualizing data stored in Elasticsearch.  

# Setting up Kibana

1. Create an index (e.g. app-*), then click "Next step"

<img width="1228" alt="image" src="https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/cff3c7ec-e243-4c1d-a2a1-e58c6ab2daa1">

2. Select a Time filter field name (@timestamp) and click "Create index pattern"

<img width="962" alt="image" src="https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/86d87b47-8e91-4e93-9ae2-060647128bba">

3. Click "Discover" (see blue arrow in below screenshot) to begin your search.  By default, any output from a console log will be captured here, in any of your applications associated with your idir.  You can narrow down the results using the search field (green arrow in below screenshot).  For example, you can filter logs by pod name or even by text (e.g. typing "backend" will return all the logs that contain the text "backend").  

Note: Ensure that the time period is set correctly, by default only the last 15 minutes of logs are displayed (see orange arrow in below screenshot).

<img width="1799" alt="image" src="https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/92997dc7-712a-40cd-a424-555a1ff8077c">

# Alternate Methods of Viewing Logs

Logs can be viewed for specific pods in specific OpenShift namespaces.  To do so:

1. Select the pod of your choice (https://console.apps.silver.devops.gov.bc.ca/k8s/ns/c1c7ed-test/core~v1~Pod)
2. Click the "Logs" tab, and then click "Show in Kibana"

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/bd4d0adb-c272-41ec-b345-5859a135e56d)

