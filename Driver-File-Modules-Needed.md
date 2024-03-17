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

## Create a Clone of the Windows template and Input the CSV file that will be used for customization and store the values as variables

```bash
function CreateClone([string] $csv_path) {
    # Check if the file exists
    if (!(Test-Path $csv_path)) {
        Write-Host -ForegroundColor Red "File not found at $csv_path"
        return $null
    }
    else {
        # Read the file as text
        $fileContent = Get-Content -Path $csv_path
    
        # Split the file content by newlines to get rows
        $csv = $fileContent -split '\r?\n' | ForEach-Object {
            # Split each row by the appropriate delimiter 
            $_ -split ',' | ForEach-Object {
                # Trim any whitespace
                $_.Trim()
            }
        }
    
        Write-Host -ForegroundColor Green "CSV file loaded from $csv_path"
            
    }
    try {
        $newName = $csv[0] + '-' + $csv[1]
        New-VM -Name $newname -VM 'Win10Temp' -Datastore 'datastore1' -VMHost "192.168.7.24" -Location 'WorkEnv' -LinkedClone -ReferenceSnapshot '(Base(DJ(Login)))'
        Write-Host -ForegroundColor Green "Full Clone created: $clone_name"
    }
    catch {
        Write-Host -ForegroundColor Red "Error creating clone"
        write-host $_.Exception.Message
    }
}
```


## Change the Hostname

```bash
function ChangeHostname(){
    $vm = Get-VM | Sort-Object -Property Created -Descending | Select-Object -First 1
    $hostname = $vm.Name + "-WorkEnv"
    Invoke-VMScript -ScriptText "Rename-Computer -NewName $hostname -Force -Restart" -VM $vm -GuestCredential (Get-Credential)
    }
```

## Run a customization script based [Linked here when it is created](LINK)

```bash

```

## Create an AD User/Temp Password 

```bash

```

## Create DNS Records for the new machine

```bash
function DNSRecord(){
    $vm = Get-VM -Name 'David-AD'
    $zoneName = "capstone.local"
    $recordName = $vm.guest.Hostname + "WorkEnv"
    $ip = $vm.guest.IPAddress[0]
    Invoke-VMScript -ScriptText "Add-DnsServerResourceRecordA -Name $recordName -ZoneName $zonename -AllowUpdateAny -IPv4Address $ip" -VM $vm -GuestCredential (Get-Credential) 
}
```

## Create a Report based on the form intake 

```bash

```
