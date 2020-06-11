This plan refers to the proposed architecture described in this [GoogleDoc](https://docs.google.com/document/d/1D6ntim-iOWe6OvPwWSQhFqiwF7vnAdIO30pxG4BfZZ4/)

Unless otherwise stated completing each step requires a machine readable pass/fail test to verify it works. Unit tests are developed alongside the code, using an appropriate code coverage tool. (*) _Both of these targets are moot until we have the infrastructure to implement them._

## Milestone Jun20 - target end of June 2020

## Project planning

### Architecture design document
- Service definitions, outline of functionality

### Milestone documents
- Describe 6 milestones, one for each month

### User experience
* Document the user experience in GAVIP as a template to work from
* How a user gets access (entry point)
* What resources they can book (policy)
   * Deliverable: A wiki page to address this

* Expand the user experience section in the design document

### Our own portal or all in Zeppelin ?
- What are the +ve and -ve for each ?
- List the components we will need to implement the user experience we want
- How many of them could be fitted into Zeppelin ?
- How many before the cost/benefit favours a separate site
   - Deliverable: A wiki page to address all of the above

### Shared vs individual clusters - proposed design has both
- I think we need to look at both.
- Shared clusters for anon and beginners
- Reserved clusters for large analyses

### Interaction between portal and Zeppelin
* User experience (what the users sees)
* Technical detail (how we implement it)

### Authentication
* How do we identify who they are (name/pass | OAuth) ?
* How do new users register ?
   * Deliverable: wiki page describing registration and login
* How do we propagate identity between services (tokens)
   * Deliverable: wiki page describing token handling

### Authorisation
* What are they allowed to access (policy)
   * Deliverable: wiki page describing initial policies
* How do we enforce the access rules
   * Deliverable: wiki page describing tokens and code




### Reservation vs queue - need to describe how the queue would work

### Roles & groups - what roles and groups do we need
### Single Zeppelin vs per user - is this different to #1 
### Separate Github project per service


How we ensure the storage is separate - technical issue



### Example YAML|JSON object descriptions
- YAML|JSON description of a user account
- YAML|JSON description of resource packages [tiny|small|medium|large]
- YAML|JSON Zeppelin configuration
- YAML|JSON Spark configuration
- YAML|JSON description of storage resources for a user
- YAML|JSON for a quick (tiny for a day) resource booking
- YAML|JSON for a longer (medium for weeks) resource booking

### Data storage
- Shared instance of Gaia DR2 (Swift S3)
- Shared instance of Gaia DR2 (Manila CephFS)
- Scripted process for downloading, building and publishing

### Python package to access Spark REST API
- Evaluate Apache Livy

### Auth & Auth
- Develop targets and steps for Authentication
- Develop targets and steps for Authorisation

### Science examples
- todo

### Technical examples
- todo

## Project infrastructure

### Continuous Integration
- Prototype Cambridge internal component
- Prototype gateway from GitHub to internal system
- Wiki page report describing the costs, benefits and issues

### Terraform prototypes and issues
- Initial experiments using StackHPC examples
- Wiki page report describing the costs, benefits and issues

### Scaleable Magnum K8s deployment 
- Evaluate StackHPC deployment
- Do we clone and edit StackHPC code or do we use it as a template

### K8s deployment for a local Docker registry


### Secret stores and access control
* Evaluate options for handling secrets between infrastructure layers
  * Openstack
  * Ansible
  * Terraform
  * Kubernetes
  * Docker
  * Webapps


