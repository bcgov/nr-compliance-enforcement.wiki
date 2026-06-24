# N8N POC
As part of a POC we have deployed N8N into `f208ae-tools` to demonstrate composable operational runbooks. 

It can be accessed on the VPN at https://n8n-f208ae-tools.apps.emerald.devops.gov.bc.ca/
* You need to request an invite via email

In the future if we move forward beyond this POC, onboarding other devs on the community edition has some rough edges. This is all detailed below but keep in mind that if we move to the community edition then we'd simply have an IDIR style login (no invite needed) and you'd be able to view and share workflows with your fellow devs. For now, see the below section for details to login, and what changing/sharing workflows is like:

## Community edition hiccups

### First login
* ask an admin for an invite so your account gets provisioned

### Using workflows
You need to install `jq` and `oc` and ensure they're generally available on the PATH.

Ensure you've run `oc login` and `oc project f208ae-tools`

In community workflows are not sharable so we need to share/update workflows via the API. I have provided scripts to make this easy. To get the workflows we've created this requires a 1-time setup:

login to n8n, go to settings and `n8n api`
<img width="487" height="678" alt="image" src="https://github.com/user-attachments/assets/21c68ca9-a8e8-47ed-a1b3-dccde3e6b6de" />

then create an API key. Keep it on hand but it's trivial to make more if you lose it. You don't need it everytime you run a workflow, just to get access to premade workflows.

`export N8N_API_KEY="....."`

then in `tools/n8n/` run `./push.sh`

you should get this error:

<img width="693" height="178" alt="image (24)" src="https://github.com/user-attachments/assets/30c44dc4-cd5f-47f7-a8dd-28e7a6f60e7b" />

this is because the n8n api is behind the vpn, so in a separate terminal run: `oc port-forward svc/n8n 5678:5678` this allows your machine to POST to the api.

rerun `./push.sh`

<img width="565" height="104" alt="image (23)" src="https://github.com/user-attachments/assets/e48f192f-a5cf-401d-9c59-af6d2a706148" />

Now you'll have access to the workflows on your user account. If we look at the crunchy workflow:
<img width="2072" height="387" alt="image" src="https://github.com/user-attachments/assets/9616345a-890b-494f-8f8c-48d028f1865b" />

You need to hit the publish button so N8N exposes the workflow as a webhook url: 
<img width="177" height="68" alt="image" src="https://github.com/user-attachments/assets/7e3f0525-689b-4786-a485-c33d1bfa96d3" />


you can trigger this workflow by clicking the URL in the sticky note.

> Note that webhook paths are global so they can conflict between user space. If publish fails due to overlapping webhook paths then edit the path by `double-clicking` the leftmost node in the workflow and editing the path and suffix it with something like your name:
<img width="820" height="633" alt="image" src="https://github.com/user-attachments/assets/c91b3b87-39cc-4680-804e-c8fe5a2928ac" />

and edit the sticky note url to match:

<img width="388" height="242" alt="image" src="https://github.com/user-attachments/assets/fa92646a-17ad-42bb-9969-90432030d420" />

### Version controlling changes
Similar to `push.sh` using `pull.sh` will pull all the json down and scrub it of uuids, allowing you to version control it and share it with the team who can `push.sh` the changes to receive them.

## Enterprise notes
* enterprise fully supports gitops based workflows
* sharing enabled in the UI on enterprise