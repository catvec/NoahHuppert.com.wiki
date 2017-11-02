# Setup
This page describes how to perform the initial setup to launch the Kuberentes 
cluster which runs applications.

# Tale Of Contents
- [Overview](#overview)
- [Pre Requisites](#pre-requisites)
- [Keys](#keys)
- [Configure](#configure)
- [Provision](#provision)

# Overview
To launch a cluster you must first generate authentication keys. Next you must 
configure the parameters of your cluster. Finally you can invoke Terraform to 
create the cluster.

# Pre Requisites
Before beginning the setup procedure you must have the following software 
installed:

- [Terraform](https://www.terraform.com)
- [cfssl](https://github.com/cloudflare/cfssl)

## For Arch Linux 
Arch Linux has packages for both Terraform and cfssl. Install the `terraform` 
package from the official repository. And the `cfssl` package from the 
community repository.

# Keys
First create a set of SSH keys. These keys will be used to authenticate with our 
Kuberentes cluster.  

This command will generate a new set of SSH keys, and place them in the `keys` 
directory:

```
$ ssh-keygen -t rsa -b 4096 -f keys/k8s_id_rsa
```

Be sure not to set a password on these keys.

Next add this SSH key to DigitalOcean on this [settings page](https://cloud.digitalocean.com/settings/security).  

Finally add this key to your ssh agent:

```
$ ssh-add ./keys/k8s_id_rsa
```

# Configure
To configure Terraform souce the `setup-variables.sh` file.

## DigitalOcean Token
Place your DigitalOcean token in the `./secrets/DO_TOKEN` file.

## Number Of Workers
Set the number of workers with the `number_of_workers` variable in the 
`setup-variables.sh` file.

# Provision
To provision the Kubernetes cluster with the commands:

```
$ terraform init k8s-do
$ terraform plan -out plan.tfplan k8s-do
$ terraform apply plan.tfplan 
```

After the process succeeds copy the `k8s-do/secrets/setup_kubectl.sh` file to 
the `secrets` directory with:

```
$ cp k8s-do/secrets/setup_kubectl.sh secrets
```

This file contains the information needed to authenticate with the new cluster.
