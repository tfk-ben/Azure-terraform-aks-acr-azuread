# AKS cluster with Terraform and Azure AD

A learning project. It creates:

- a resource group
- an AKS cluster with a system-assigned identity and kubenet networking
- an Azure AD group for the cluster admins, with Azure RBAC turned on

The Terraform state is stored in an Azure Storage container. The container registry (ACR) part is in the code but commented out.

## Use it

You need Terraform, the Azure CLI (`az login`) and an SSH public key. Change the `backend` block in `main.tf` to your own storage account, and set `kubernetes_version` to a version AKS still supports.

    terraform init
    terraform plan
    terraform apply

Remove everything with `terraform destroy`.
