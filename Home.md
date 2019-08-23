## RLS-PROD-RDS Template
# AWS and Backend configuration


    terraform {
      required_version = "0.11.13"
      backend "remote" {
        hostname = "app.terraform.io"
        organization = "rioseo"
        workspaces {
           name = "rls-rds-prod"
           }
        }
    }
    provider "aws" {
    region = "us-west-2"
    profile = "rs-dev"
    }

* Change the AWS profile accordingly 

### Passing MySQL master password securely
* Password variable is just declared in template and it is not initialized. 
* Create tfvars file and assign password variable with required password string
eg : password.tfvars    
`password = "***********" `
* Execute terraform plan and apply with above file    
`terraform plan -var-file="password.tfvars" `    
`terraform apply -var-file="password.tfvars" `    


