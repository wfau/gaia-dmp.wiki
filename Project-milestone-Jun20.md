This plan refers to the proposed architecture described in this [GoogleDoc](https://docs.google.com/document/d/1D6ntim-iOWe6OvPwWSQhFqiwF7vnAdIO30pxG4BfZZ4/)

Unless otherwise stated completing each step requires a machine readable pass/fail test to verify it works. Unit tests are developed alongside the code, using an appropriate code coverage tool (at the moment this is moot until we have the infrastructure to implement it).

## Milestone Jun20 - target end of June 2020

### Architecture design document
Key service definitions
### Project milestones document
- Describe 6 milestones, one for each month
- Develop targets and steps for Authentication
- Develop targets and steps for Authorisation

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

### Scaleable Magnum K8s deployment 
- Evaluate StackHPC deployment
- Do we clone and edit StackHPC code or do we use it as a template

### K8s deployment for a local Docker registry

### Python package to access Spark REST API
- Evaluate Apache Livy

### Science examples
- todo

Technical examples
- todo

### Continuous Integration
- Prototype Cambridge internal component
- Prototype gateway from GitHub to internal system

### Secret stores and access control
- Evaluate scalable options for handling secrets across platforms
-- Openstack
-- Ansible
-- Terraform
-- Kubernetes
-- Docker


## Questions to solve

- Shared vs individual clusters - proposed design has both 
- Reservation vs queue - need to describe how the queue would work
- Roles & groups - what roles and groups do we need
- Single Zeppelin vs per user - is this different to #1 
- Separate Github project per service

