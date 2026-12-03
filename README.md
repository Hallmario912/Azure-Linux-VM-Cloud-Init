# Automate-Azure-Linux-VM-Deployment
# Project 13 · Automated Azure Linux VM Deployment

I deployed an Ubuntu 22.04 LTS VM using Azure Bicep. On first boot, cloud-init ran a Bash script that installed NGINX, wrote a custom homepage, and started the service. I verified the page from inside the VM and removed the lab resources afterward.

## Architecture

```mermaid
flowchart LR
    Template["Bicep template"] --> VM["Ubuntu VM"]
    VM --> Boot["cloud-init"]
    Boot --> Web["NGINX and custom homepage"]
    Verify["Azure Run Command"] --> VM
```

Bicep provisioned the VM, NIC, NSG, VNet with a subnet, and Standard public IP. The public IP gave the VM outbound access to download packages. The NSG kept inbound SSH and HTTP closed to the internet. Azure Run Command tested NGINX over the VM’s loopback interface.

| File | Purpose |
| --- | --- |
| `main.bicep` | Provisions the infrastructure and passes the boot script through `customData`. |
| `cloud-init.sh` | Installs NGINX, writes the homepage, and enables the service. |

## Deployment

Run from PowerShell with Azure CLI and Bicep available. The SSH public key path below is the one I used for the lab. Adjust it for your environment.

```powershell
$rg = 'rg-az104-project13'
$location = 'eastus'
$vmSize = 'Standard_D2as_v4'
$keyPath = Join-Path $env:USERPROFILE '.ssh\az104-project13.pub'
$sshPublicKey = (Get-Content -LiteralPath $keyPath -Raw -ErrorAction Stop).Trim()

az bicep build --file .\main.bicep
az group create --name $rg --location $location --output table

az deployment group what-if --resource-group $rg --template-file .\main.bicep --parameters "adminUsername=azureuser" "sshPublicKey=$sshPublicKey" "location=$location" "vmSize=$vmSize" --result-format ResourceIdOnly
```

After What-If showed five planned resource creations, I applied the deployment.

```powershell
az deployment group create --resource-group $rg --name project13-linux-vm --template-file .\main.bicep --parameters "adminUsername=azureuser" "sshPublicKey=$sshPublicKey" "location=$location" "vmSize=$vmSize" --query "properties.provisioningState" --output tsv
```

## Troubleshooting

| Azure response | Action and result |
| --- | --- |
| `SkuNotAvailable` for `Standard_B1s` | Preflight validation reported capacity restrictions in East US and East US 2. |
| `QuotaExceeded` for `Standard_B2ats_v2` | East US 2 had zero approved vCPUs for the Basv2 family. I used `az vm list-usage` to check regional and family quotas. |
| East US had 10 available DASv4 vCPUs | I selected the two-vCPU `Standard_D2as_v4` through the Bicep `vmSize` parameter. What-If passed, and the deployment returned `Succeeded`. |

## Verification

```powershell
az vm run-command invoke --resource-group $rg --name vm-linux-p13 --command-id RunShellScript --scripts "timeout 180 cloud-init status --wait && systemctl is-active nginx && curl -fsSi http://127.0.0.1/" --query "value[0].message" --output tsv
```

The output showed `status: done`, an `active` NGINX service, `HTTP/1.1 200 OK`, and the custom heading **Project 13 | Linux VM Automation**.

## Cleanup

I deleted the dedicated lab resource group and verified that it no longer existed.

```powershell
az group delete --name rg-az104-project13 --yes
az group exists --name rg-az104-project13
```

The existence check returned `false`.
