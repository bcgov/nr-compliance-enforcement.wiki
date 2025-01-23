# Connecting to Sysdig

* URL: https://app.sysdigcloud.com
* Select "OpenID" (see below)
* You'll be prompted for the Company Name.  Use BcDevOps
* Enter your IDIR username/password when prompted
* That'll get you into Sysdig

<img width="523" alt="image" src="https://github.com/user-attachments/assets/7558fd15-5394-4d00-9c30-547df0c14c37">

# Adding Team Members:

https://developer.gov.bc.ca/docs/default/component/platform-developer-docs/docs/app-monitoring/sysdig-monitor-setup-team/#create-sysdig-team-access

# Architecture Overview

![image](https://github.com/user-attachments/assets/5437df36-45b6-4eb1-b67d-3d85a9dc924a)

***
# Updating & Adding Alerts

Once you have access to the sysdig UI, you can be added to available alerts via version control at `terraform/channels.tf` by adding your email.

for updating alerts, you can modify test or prod alerts in `terraform/alerts_test.tf` or `terraform/alerts_prod.tf` and new alerts can be added as 1 of 2 terraform resource types: a [sysdig alert](https://registry.terraform.io/providers/sysdiglabs/sysdig/latest/docs/resources/monitor_alert_v2_metric) or a [promql based alert](https://registry.terraform.io/providers/sysdiglabs/sysdig/latest/docs/resources/monitor_alert_v2_prometheus) 

> Generally, promql based alerts are preferred as prometheus is common on all platforms and transferable.

> If you're unfamiliar with writing prometheus queries, you can use the explorer to experiment in the [sysdig UI](https://app.sysdigcloud.com/#/explore/query/advanced?last=3600) and copy out the query. Be aware that double quotes need to be escaped when in the terraform.

***
# Subscribing to Alerts

By default you are not subscribed to alerts.  To add a subscription see the following terraform file:
* terraform/channels.tf

Inside that file, you can add your email address to the recipient list for test and/or prod:

recipients              = ["jonathan.funk@gov.bc.ca", "Alec.2.Wilcox@gov.bc.ca"]