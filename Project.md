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