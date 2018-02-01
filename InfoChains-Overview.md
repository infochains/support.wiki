# What is Info-Chains?

Info-Chains is a simple tool that helps with deployments of software into multiple environments.

# Terminology

* Environment is a deployment environment. Typical environments can be Development, Quality Assurance, Integration, User Acceptance, Production. 
* Chain describes deployment workflow and consists of tasks. Users can send change requests. For example, a chain can describe deployment of a web application, support requests including simple data changes in dictionary tables, or changes in the data warehouse.
* Request are instructions for changes in the software for a particular chain. Each request always has an author - user who created the request and an owner - a user who can 
 

# Users

* Sysadmin - can do everything. Setup 
* Chain owner - has full access to requests for a particular chain. The owner can run tasks in any order, close or delete requests.
* Chain user  - can create requests or execute some of the tasks in order defined by the chain

# Requests

Requests can be in on of the following states

* Draft - state of the request before it is ready for execution. sometimes it is necessary to modify request several times before submitting.
* New - the request was sent to exeсution, but no tasks were run yet.
* In Progress - some of the tasks were executed or skipped
* Completed - all request tasks were executed successfully or skipped. Author of the request have to verify before it is closed
* Closed  - request is closed.

![Chain workflow](https://static.docsapp.io/upload/144/upload-1517181001042.png "Chain Status")

# Request Tasks

A task can be in one of the following states

* Pending Execution
* Executed (once or multiple times ). Each execution should have success/failure code, execution date, and log.
