
**Available Tools for IaC:**

|**Cloud Agnostic**| **Cloud Native**|
| ---        | ---      | 
| Terraform    | AWS CloudFormation |
| Chef         | Microsoft Azure Resource Manager (ARM) |
| Puppet       | Google Cloud Deployment Manager |


# Terraform Intro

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


# Terraform Architecture

Terraform has Terraform Core and Terraform plugins for providers/Provisioners (such as AWS, Azure, GCP, bash etc). Terraform talks to Plugins using RPCs. Plugins talk to Cloud providers using respective SDKs.

**Terraform core primary responsibilities are:**
 * Infrastructure as code, which is basically reading an interpolating configuration files and modules
 * Resource state management
 * Construction of the Resource Graph. Terraform's core is responsible for reading configuration and building the dependency graph. It relies heavily on modern graph theory for managing the dependencies. Terraform builds a dependency graph from the Terraform configuration and walks this graph to generate plans, refresh these states and more. Terraform builds a graph to model the relationships between resources so operators can safely manage and change infrastructure resources across bare metal infrastructure as service providers, platform as service providers and also with software service providers
 * Finally, communication with the plugins over RPC.

**Terraform plugins:**
 * Plugins are external single static binaries
 * During the planning and applying phases, Terraform's core communicates with these plugins via an RPC interface.
 * Terraform plugins are written in Go and are executable binaries invoked by Terraform core over RPC
 * Each plugin exposes an implementation for a specific service provider, such as AWS or provisioners such as Bash.
 * All providers and provisional using Terraform configurations are plugins. They are executed as a separate process and they communicate with the main Terraform binary over an RPC interface


Terraform has several provisioners which are built-in while providers are discovered dynamically as needed. The Terraform core provides a high level framework that abstracts away the details of plugin discovery and RPC communication so developers do not need to manage either of them. Terraform plugins are responsible for the domain-specific implementation of their type.

**The primary responsibilities of provider plugins are**:
 * Initialization of any included libraries used to make the API calls
 * Authentication with the infrastructure provider
 * Define resources that map to specific service

**The primary responsibilities of provisional plugins:**
 * Executing commands or scripts on the designated resources after creation or upon destruction.

![TF Arch](https://github.com/rajeshamdev/terraform/blob/main/images/TerraformHighLevelArch.png)


# terraform init

 * This is the first step we should use while working with Terraform. And, this is the first command that should be run after writing a Terraform configuration
 * Each time a new provider is configured, Terraform must initialize the provider before it can be used.
 * Initialization downloads and installs the provider's plugin so that it can later be used.
 * When Terraform init is run, Terraform reads configuration files in the working directory to determine which plugins are necessary
 * It searches for installed plugins in several locations and sometimes downloads additional plugin
 * Decides plug-in versions to use and also writes a lock file to ensure Terraform will use the same plug-in versions in this directory until Terraform init is run again.
 * For purposes of discovery, Terraform plugins behave in one of the three ways:
      * Built-in provisioners, they are always available and are included in Terraform binary.
      * Providers distributed by Hashicorp. They are automatically downloaded if not already installed
      * Third party providers and provisioners must be manually installed.


# Configulation Language (aka HashiCorp Configuration Language or HCL)

## Providers

     provider "aws" {

     }

     resource "resource_type" "name" {

     }

### Static Credentials, env variables, and Shared credential file

    By default $HOME/.aws/credentials

    provider "aws" {
        region = "us-east-2"
        access_key = "ALPHA"
        secret_key = "BETA"
    }

    $ export AWS_ACCESS_KEY_ID="ALPHA"
    $ export AWS_SECRET_ACCESS_KEY="BETA"


    provider "was {
        region = "us-east-2"
        shared_credentials_file = "/terraform/aws/creds"
    }
    $ export AWS_SHARED_CREDENTIALs_FILE="/terraform/aws/creds"


### Provider Meta - Arguments

    provider "aws" {
        region  = "us-east-1"
        version = "~> 3.0"  # Example constraint: Any version in the 3.x range
    }


    terraform {
        required_providers {
            aws = {
                source  = "hashicorp/aws"
                version = "~> 3.0"  # Example constraint: Any version in the 3.x range
            }
     }
}

Refer : [AWS list of arguments](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)


## Resources

Resouce block describes one or more infrastructure objects such as VPC, EC2 instance, s3 etc. Resources work in conjunction with providers.
Resource type and name together serve as an identifier for a given resource and must be unique within scope.

### Resource Meta Arguments

`count, depends_on and for_each` are example of meta argument.


    resouce "resource_type" "name" {
        count = 4
        ami = "ami"

        tags = {
            Name = "Server ${count.index}"
        }
    }

## Variable

1. Declare all variables in a file
1. Define them in another file and use them.

For example: declare variables in `variables.tf` file, define them in `terraform.tfvars or any of *.auto.tfvars file.

Variables are defined in a file OR assigned through the command line as `terraform apply/plan/refresh -var var=value`. Terraform automatically loads all the files in the current working dir `terraform.tfvars or any of *.auto.tfvars`.

Variables definition files can be supplied as `terraform apply -var-file="testing.tfvars"`


**Variable Definition Precedence**

If the same variable is assigned multiple values, Terraform uses the last value it finds, overriding any previous values. Note that the same variable cannot be assigned multiple values within a single source.

Terraform loads variables in the following order, with later sources taking precedence over earlier ones:
 * Environment variables
 * The terraform.tfvars file, if present.
 * The terraform.tfvars.json file, if present.
 * Any *.auto.tfvars or *.auto.tfvars.json files, processed in lexical order of their filenames.
 * Any -var and -var-file options on the command line, in the order they are provided. (This includes variables set by an HCP Terraform workspace.)

### Using variables

Variables can be access fro within expressions as `var.<NAME>`. Eexample:

    provider "was" {
      region = var.region
    }


## Output Values

Output values make information about your infrastructure available on the command line, and can expose information for other Terraform configurations to use. Output values are similar to return values in programming languages.

Output values have several uses:
 * A child module can use outputs to expose a subset of its resource attributes to a parent module.
 * A root module can use outputs to print certain values in the CLI output after running terraform apply.
 * When using [remote state](https://developer.hashicorp.com/terraform/language/state/remote), root module outputs can be accessed by other configurations via a [terraform_remote_state data source](https://developer.hashicorp.com/terraform/language/state/remote-state-data).


### Declaring an Output Value

Each output value exported by a module must be declared using an output block:

    output "instance_ip_addr" {
      value = aws_instance.server.private_ip
    }

More details: [Outputs](https://developer.hashicorp.com/terraform/language/values/outputs)