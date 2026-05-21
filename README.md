

https://github.com/user-attachments/assets/f2588f14-f916-44ca-bed7-fc33f4e7b6fe

# Azure VM Management using Cloud Shell

## Overview
In this lab, I managed an Azure Virtual Machine using Azure Cloud Shell and PowerShell.

The goal of the exercise was to:
- Connect to an Azure VM remotely
- Install a Windows Web Server (IIS)
- Configure Network Security Group (NSG) rules
- Test web connectivity

---

## Technologies Used
- Microsoft Azure
- Azure Cloud Shell
- PowerShell
- Azure Virtual Machine (VM)
- Network Security Group (NSG)
- IIS Web Server

---
## PowerShell Commands Used

Invoke-AzVMRunCommand -ResourceGroupName (name)  -VMName (name) -CommandID RunPowerShellScript -ScriptString {Install-WindowsFeature web-server}

Invoke-AzVMRunCommand -ResourceGroupName (name) -VMName (name) -CommandID RunPowerShellScript -ScriptString {Get-Website}

Get-AzNetworkSecurityGroup -Name (name) -ResourceGroupName (name) | Add-AzNetworkSecurityRuleConfig -Name http-rule -Description "Allow HTTP" -Access Allow -Protocol Tcp -Direction Inbound -Priority 100 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 80 | Set-AzNetworkSecurityGroup
