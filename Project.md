# Project
* Allows groups of users or developers to work together

* Defines ownership of resources, allows project administrators and collaborators to manage resources

* Restricts and tracks use of resources with quotas and limits

* Kubernetes namespace with additional annotations

* Central vehicle for managing resource access for regular users

* Lets community of users organize and manage content in isolation from other communities

## Users:
* Receive access to projects from administrators

* Have access to own projects if allowed to create them

## Each project has own:
* Objects: Pods, services, replication controllers, etc.

* Policies: Rules that specify which users can or cannot perform actions on objects

* Constraints: Quotas for objects that can be limited

* Service accounts: Users that act automatically with access to project objects

## Users and User Types
* Interactions with OpenShift always associated with user

* System permissions granted by adding roles to users or groups

## User types:
| Regular Users        | System Users            | 
| ------------- |:-------------:| 
| How most interactive OpenShift users are represented            | Many created automatically when infrastructure defined   |
| Created automatically in system upon first login, or via API    | Let infrastructure interact with API securely            |
| Represented with user object                                    |                                                           |


## Web Console Authentication
* Every user must authenticate to access OpenShift

* Requests lacking valid authentication are authenticated as anonymous user

* Policy determines what user is authorized to do

* Access web console at "master-public-addr":8443 (default)

* Automatically redirected to login page

* Provide login credentials to obtain token to make API calls

* Use web console to navigate projects


## Resource Quotas
* OpenShift can limit:

* Number of objects created in project

* Amount of compute/memory/storage resources requested across objects in project

* According to specified label, this could be to limit department of developers or environment such as "test"

* Several teams can share single OpenShift cluster

* Each team in own project or projects

* Resource quotas prevent teams from depriving each other of cluster resources

* ResourceQuota object enumerates hard resource usage limits per project

## Quotas and Limits

Compute Resources Managed by Quota Across all Pods in Non-terminal State


| Resource Name        | Description           | 
| ------------- |:-------------:| 
| cpu requests.cpu            | Sum of CPU requests cannot exceed this value   |
| cpu requests.cpu            | Sum of CPU requests cannot exceed this value   |
| memory requests.memory            | Sum of memory requests cannot exceed this value   |
| limits.cpu | Sum of CPU limits cannot exceed this value  |
| limits.memory | Sum of memory limits cannot exceed this value |
| pods | Total number of pods in non-terminal state that can exist in project (pod is in terminal state if status.phase in (Failed, Succeeded) is true)|
| replicationcontrollers | Total number of replication controllers that can exist in project|
| resourcequotas | Total number of resource quotas that can exist in project |
| services | Total number of services that can exist in project |


## Quota Enforcement
* After quota created in project:

* * Project restricts ability to create resources that may violate quota constraint

* * Usage statistics are calculated every few seconds (configurable)

* If project modification will exceed quota:

* * Server denies action

* * Returns error message

* Error message includes:

* * Quota constraint violated

* *  Current system usage statistics


to view quota 
```
$ oc get quota -n demoproject
```

