
**Available Tools for IaC:**

|**Cloud Agnostic**| **Cloud Native**|
| ---        | ---      | 
| Terraform    | AWS CloudFormation |
| Chef         | Microsoft Azure Resource Manager (ARM) |
| Puppet       | Google Cloud Deployment Manager |




**Terraform:**

1. Define and provision infrastructure using Hashicorp Configuration Language (HCF) or JSON
1. Written in Go programming language
1. 1.5 or lower versions are MPL 2.0 (Mozilla Public License v2.0). 1.6 and higher is BSL (Business Source License v1.1).
1. Specifically designed for cloud infra management. To provision/manage compute, network, load balancers, container orchestration etc.
1. Provides support for immutable environments. Example: For every change - a new server is created and traffic is redirected to that server.


**Provisioning Tools Vs Config Management tools**

Provisioning tools are used to provision the infrastructure. Where as  config management tools are used to config `running` systems after provisioning.



