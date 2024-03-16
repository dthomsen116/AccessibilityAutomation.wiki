# Listing necessary functions needed for driver script

## Connection/Disconnection to Host Server

```bash
function Connect-Cap([string] $server){
    #are we already connected?
    if ($global:DefaultVIServer){
        Write-Host -ForegroundColor Cyan "Already connected to $($global:DefaultVIServer.Name)"
        return
    }
    else {
        #connect to the server
        Connect-VIServer -Server $server
        Write-Host -ForegroundColor Green "Connected to $server"
    }
}

function Disconnect-Cap(){
    #are we already connected?
    if ($global:DefaultVIServer){
        Disconnect-VIServer -Server $global:DefaultVIServer -Confirm:$false
        Write-Host -ForegroundColor Green "Disconnected from vcenter.david.local"
    }
    else {
        Write-Host -ForegroundColor Red "Not connected to a server"
    }
}
```

## Create a Clone of the Windows template

```bash

```

## Input the CSV file that will be used for customization and store the values as variables

```bash

```

## Run an Ansible playbook script to change the hostname, domain join, and properly network the workstations

```bash

```

## Run a customization script based [Linked here when it is created](LINK)

```bash

```

## Create an AD User/Temp Password 

```bash

```

## Create DNS Records for the new machine

```bash

```

## Create a Report based on the form intake 

```bash

```
