
**Available Tools for IaC:**

|**Cloud Agnostic**| **Cloud Native**|
| ---        | ---      | 
| Terraform    | AWS CloudFormation |
| Chef         | Microsoft Azure Resource Manager (ARM) |
| Puppet       | Google Cloud Deployment Manager |


# Terraform

1. Define and provision infrastructure using Hashicorp Configuration Language (HCF) or JSON

1. Written in Go programming language

1. 1.5 or lower versions are MPL 2.0 (Mozilla Public License v2.0). 1.6 and higher is BSL (Business Source License v1.1). OpenTofu is an option if BSL is a concern.

1. Specifically designed for cloud infra management. To provision/manage compute, network, load balancers, container orchestration etc.

1. Provides support for immutable environments. Example: For every change - a new server is created and traffic is redirected to that server

1. Terraform, CloudFormation, SaltStack, and Puppet encourage a more declarative style where you write code that specifies your desired end state, and the IaC tool itself is responsible for figuring out how to achieve that state. Chef and Ansible encourage a procedural style where you write code that specifies, step-by-step, how to achieve some desired end state

1. Terraform is masteless. Terraform communicates with cloud provides using the cloud provider APIs. Chef, Puppet, and SaltStack require a master server for storing the infrastructure status.

1. Terraform follows a stateful management approach. It tracks the resources it is managing in the Cloud. The state of the infrastructure contains thorough information about the provision infrastructure and its various configurations. Terraform saves the configuration in a state file called **"terraform.tstate"** locally or can be stored remotely for team environment.

1. Storing the state file remotely has some merits.
    * The  Remote State allows you to delegate the outputs to other teams
    * The infrastructure can be easily broken down into components that multiple teams can access
    * It also allows teams to share infrastructure resources, in a read-only way, without relying on any additional configuration store.
    * Storing this state file remotely helps prevent sensitive information
    * When using Remote State, the state is only held in memory for the period when used by Terraform


**Provisioning Tools Vs Config Management tools**

Provisioning tools are used to provision the infrastructure. Where as  config management tools are used to config `running` systems after provisioning.




