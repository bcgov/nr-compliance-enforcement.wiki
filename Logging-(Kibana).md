# Introduction

If you already have created an index in Kibana, here's the URL to view logs: [Kibana Logging](https://kibana-openshift-logging.apps.silver.devops.gov.bc.ca/app/kibana#/discover?_g=(filters:!(('$state':(store:globalState),meta:(alias:'Dev%20Namespace',disabled:!t,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-dev,type:phrase),type:phrase,value:c1c7ed-dev),query:(match:(kubernetes.namespace_name:(query:c1c7ed-dev,type:phrase)))),('$state':(store:globalState),meta:(alias:'Test%20Namespace',disabled:!t,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-test,type:phrase),type:phrase,value:c1c7ed-test),query:(match:(kubernetes.namespace_name:(query:c1c7ed-test,type:phrase)))),('$state':(store:globalState),meta:(alias:Kube-Probes,disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:message,negate:!t,params:(query:kube-probe,type:phrase),type:phrase,value:kube-probe),query:(match:(message:(query:kube-probe,type:phrase)))),('$state':(store:globalState),meta:(alias:'Static%20Content',disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:message,negate:!t,params:(query:static,type:phrase),type:phrase,value:static),query:(match:(message:(query:static,type:phrase))))),refreshInterval:(pause:!t,value:0),time:(from:now-2w,mode:relative,to:now%2B2s))&_a=(columns:!(message),filters:!(('$state':(store:appState),meta:(alias:'Prod%20Namespace',disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-prod,type:phrase),type:phrase,value:c1c7ed-prod),query:(match:(kubernetes.namespace_name:(query:c1c7ed-prod,type:phrase))))),index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc)))

Logs can be queried via [Kibana](https://kibana-openshift-logging.apps.silver.devops.gov.bc.ca/app/kibana#/discover?_g=(filters:!(('$state':(store:globalState),meta:(alias:'Dev%20Namespace',disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-dev,type:phrase),type:phrase,value:c1c7ed-dev),query:(match:(kubernetes.namespace_name:(query:c1c7ed-dev,type:phrase)))),('$state':(store:globalState),meta:(alias:'Test%20Namespace',disabled:!t,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-test,type:phrase),type:phrase,value:c1c7ed-test),query:(match:(kubernetes.namespace_name:(query:c1c7ed-test,type:phrase)))),('$state':(store:globalState),meta:(alias:Kube-Probes,disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:message,negate:!t,params:(query:kube-probe,type:phrase),type:phrase,value:kube-probe),query:(match:(message:(query:kube-probe,type:phrase)))),('$state':(store:globalState),meta:(alias:'Static%20Content',disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:message,negate:!t,params:(query:static,type:phrase),type:phrase,value:static),query:(match:(message:(query:static,type:phrase))))),refreshInterval:(pause:!t,value:0),time:(from:now-2w,mode:relative,to:now%2B2s))&_a=(columns:!(message),filters:!(),index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))).  Kibana is an open-source data visualization and exploration tool developed by Elastic. It is designed to work in conjunction with Elasticsearch, a distributed search and analytics engine, to provide a user-friendly interface for analyzing and visualizing data stored in Elasticsearch. 

The first time you use Kibana, you'll be asked to create an index (see below).  Kibana scrapes the consoles from the OpenShift containers, so you'll need to login to Kibana using the same account that has access to the OpenShift containers. 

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

# Helpful Filters

There doesn't appear to be a way to save filters; however, we can save a bookmark that contains the filter logic.  For example, [this link](https://kibana-openshift-logging.apps.silver.devops.gov.bc.ca/app/kibana#/discover?_g=(filters:!(('$state':(store:globalState),meta:(alias:'Dev%20Namespace',disabled:!t,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-dev,type:phrase),type:phrase,value:c1c7ed-dev),query:(match:(kubernetes.namespace_name:(query:c1c7ed-dev,type:phrase)))),('$state':(store:globalState),meta:(alias:'Test%20Namespace',disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:kubernetes.namespace_name,negate:!f,params:(query:c1c7ed-test,type:phrase),type:phrase,value:c1c7ed-test),query:(match:(kubernetes.namespace_name:(query:c1c7ed-test,type:phrase)))),('$state':(store:globalState),meta:(alias:Kube-Probes,disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:message,negate:!t,params:(query:kube-probe,type:phrase),type:phrase,value:kube-probe),query:(match:(message:(query:kube-probe,type:phrase)))),('$state':(store:globalState),meta:(alias:'Static%20Content',disabled:!f,index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',key:message,negate:!t,params:(query:static,type:phrase),type:phrase,value:static),query:(match:(message:(query:static,type:phrase))))),refreshInterval:(pause:!t,value:0),time:(from:'2023-05-19T07:00:00.000Z',mode:absolute,to:'2023-06-08T06:59:59.999Z'))&_a=(columns:!(message),filters:!(),index:'32a2bb60-03df-11ee-85a9-1f3423f1dda5',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))) contains filters that users can enable/disable for the dev and test environments.  There are also some excluding filters to remove some of the noise.

